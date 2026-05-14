# Aurora Serverless Database Migration Design

## Problem

The production Strapi backend currently runs on ECS Fargate and stores data in an always-on Amazon RDS PostgreSQL instance. The application should stay on AWS, preserve the existing ECS deployment model, and move to a database option that can auto-pause compute when idle so costs better match low-traffic periods.

## Goals

- Replace the production RDS PostgreSQL instance with Aurora PostgreSQL Serverless v2.
- Keep Strapi on PostgreSQL without a CMS or schema rewrite.
- Use a maintenance-window cutover instead of a dual-write or replication-heavy migration.
- Keep the existing ECS, ALB, Secrets Manager, and S3 architecture intact.
- Preserve a straightforward rollback path during the cutover window.

## Non-Goals

- Re-architect Strapi away from PostgreSQL.
- Change the frontend deployment shape.
- Remove the existing S3 media setup.
- Introduce cross-region failover or multi-environment database promotion flows as part of this migration.

## Current State

- Frontend: Nuxt on ECS Fargate
- Backend: Strapi on ECS Fargate
- Database: Amazon RDS PostgreSQL
- Runtime config source: AWS Secrets Manager
- Traffic: ALB with `www.adierkens.com` for frontend and `api.adierkens.com` for backend
- Region: `us-east-1`

The backend already consumes a `DATABASE_URL`-driven Postgres configuration, so the migration target can stay behind the same application contract.

## Recommended Approach

Use Aurora PostgreSQL Serverless v2 in the existing AWS region and VPC, migrate the current production data during a short maintenance window, update the production database secret to the Aurora writer endpoint, and redeploy the Strapi ECS service to pick up the new connection string.

This is the best fit because it:

- stays on AWS
- avoids a Strapi rewrite
- keeps the operational model close to the current deployment
- allows compute to auto-pause when idle
- keeps rollback limited to restoring the prior secret value and redeploying ECS

## Alternatives Considered

### 1. Aurora PostgreSQL Serverless v2 with maintenance-window cutover

**Recommendation:** yes

**Pros**

- Minimal app change
- Best fit for AWS-only plus scale-to-zero-ish requirement
- Clear rollback path

**Cons**

- First request after idle may incur resume latency
- Aurora storage and some supporting resources still cost money even when compute is paused

### 2. Smaller provisioned RDS PostgreSQL instance

**Recommendation:** no

**Pros**

- Simplest operationally
- Least migration change

**Cons**

- Does not meet the idle auto-pause goal
- Leaves a permanently running DB instance in place

### 3. Re-architect to a different persistence model

**Recommendation:** no

**Pros**

- Could optimize more aggressively for low idle cost

**Cons**

- High implementation risk
- Requires application-level redesign far beyond the current need

## Target Architecture

The target runtime stays the same except for the database layer:

1. Nuxt frontend remains on ECS Fargate.
2. Strapi backend remains on ECS Fargate.
3. S3 remains the media store.
4. Secrets Manager remains the source of runtime secrets.
5. The production database changes from RDS PostgreSQL to Aurora PostgreSQL Serverless v2.
6. Strapi connects to the Aurora writer endpoint through the existing private networking pattern.

Aurora should be provisioned in the current AWS region and attached to the existing VPC and private database subnets so the surrounding ECS and security-group model does not need to change materially.

## Components and Responsibilities

### Aurora PostgreSQL Serverless v2 cluster

- Hosts the production Strapi data
- Uses serverless capacity with auto-pause enabled
- Exposes a writer endpoint used by Strapi

### AWS Secrets Manager

- Continues to store the production `DATABASE_URL`
- Becomes the cutover control point by switching the connection string from RDS to Aurora

### Strapi ECS service

- Continues to read database configuration from secrets/env
- Requires a forced redeploy after the secret changes so new tasks consume the Aurora endpoint

### Existing RDS PostgreSQL instance

- Remains available during the rollback window
- Is retired only after post-cutover validation is complete

## Data Flow

### Steady state after migration

1. Strapi task starts on ECS.
2. ECS injects the production database secret into the task.
3. Strapi reads `DATABASE_URL` and opens a Postgres connection to the Aurora writer endpoint.
4. Frontend traffic continues to hit Strapi through the ALB with no frontend architecture change.

### Cutover flow

1. Prepare Aurora and verify connectivity before any production switch.
2. Announce a maintenance window and stop production writes.
3. Export the final RDS data and import it into Aurora.
4. Update the production `DATABASE_URL` secret to the Aurora connection string.
5. Force a new Strapi ECS deployment.
6. Run smoke checks and application checks against the live backend.
7. Reopen traffic if validation passes.

## Migration Strategy

The migration should use a short maintenance-window cutover rather than live replication. The application footprint is small enough that a controlled pause is the lower-risk option.

### Preparation

1. Create the Aurora PostgreSQL Serverless v2 cluster in `us-east-1`.
2. Attach it to the current VPC and private DB subnets.
3. Apply security-group rules equivalent to the current database access pattern.
4. Create the target database and confirm Strapi-required extensions and settings are available.
5. Validate that the backend task can connect to Aurora from the same network path.

### Cutover

1. Place Strapi into maintenance mode or otherwise stop writes during the window.
2. Take a final export from the live RDS PostgreSQL instance.
3. Import the exported data into Aurora.
4. Update the production database secret with the Aurora connection string.
5. Force a new ECS deployment of the Strapi service.
6. Verify health, admin login, content reads, and expected media behavior.

### Post-cutover

1. Keep the old RDS instance intact for the rollback period.
2. Monitor backend health and database behavior.
3. Decommission RDS only after the rollback window closes and production behavior remains stable.

## Application and Configuration Changes

The intended application contract does not change: Strapi should continue to consume a single `DATABASE_URL` secret and the existing SSL-related settings.

Expected code and config work:

- Confirm `config/database.ts` remains compatible with Aurora PostgreSQL.
- Keep `DATABASE_URL` as the primary database configuration surface.
- Review whether `DATABASE_SSL_REJECT_UNAUTHORIZED=false` is still necessary with the Aurora connection and document the final expected value explicitly.
- Update backend runbooks to describe the new Aurora endpoint and rollback procedure.

The frontend should not require code changes for this migration.

## Error Handling and Failure Modes

### Aurora resume latency

Aurora Serverless v2 may take time to resume after idle. This is acceptable for the stated cost goal, but it means the first request after a long quiet period may be slower.

### Secret switch without redeploy

If the secret changes but ECS tasks are not recycled, Strapi may continue using the old connection string. The cutover procedure must explicitly include a forced service deployment.

### Import or schema mismatch

If the imported schema or data does not match Strapi expectations, the service may fail to boot or expose runtime errors. This is why pre-cutover validation and post-import smoke checks are required before reopening traffic.

### TLS and SSL behavior

The current production backend uses `DATABASE_SSL_REJECT_UNAUTHORIZED=false`. The Aurora migration should treat this as an explicit design decision to verify, not an assumption to copy blindly. The final runtime value should be tested and documented during implementation.

## Rollback Plan

If production validation fails after the Aurora cutover:

1. Put the application back into maintenance mode if needed.
2. Restore the prior RDS connection string in the production database secret.
3. Force a new deployment of the Strapi ECS service.
4. Verify backend health and admin access against RDS.
5. Reopen traffic.

The old RDS instance should remain untouched during the rollback window so rollback is operationally simple.

## Validation Plan

The migration is complete only when the following checks pass after cutover:

- `https://api.adierkens.com/health` returns healthy
- Strapi admin login works
- Public content reads work through the frontend and backend
- Media stored in S3 remains accessible
- ECS task startup is healthy with the Aurora database connection

Operational validation should also confirm:

- the backend is reading the intended secret value
- Aurora connections are succeeding from the ECS network path
- no schema or extension incompatibilities remain

## Success Criteria

- Production Strapi runs against Aurora PostgreSQL Serverless v2
- The backend uses the Aurora writer endpoint through the existing `DATABASE_URL` contract
- The application remains healthy after cutover
- Idle database compute can auto-pause
- Rollback remains possible until RDS is formally retired

## Open Questions to Resolve During Planning

- Exact export/import mechanism for the maintenance-window migration
- Final SSL settings for the Aurora connection
- Desired rollback-window duration before deleting the old RDS instance

These are planning details, not design blockers. The recommended architecture and migration shape remain the same.
