# Fresh Aurora-Backed Strapi Replacement Design

## Problem

The current Strapi production backend runs on ECS Fargate against an Amazon RDS PostgreSQL 18.3 instance. Aurora PostgreSQL Serverless v2 in `us-east-1` does not currently support PostgreSQL 18, so the earlier direct database migration design is blocked. The user no longer needs to preserve the current deployment or production data, so the safest path is to replace the environment with a fresh Aurora-backed Strapi deployment instead of migrating database state forward.

## Goals

- Replace the current RDS-backed Strapi production service with a fresh Aurora-backed Strapi service.
- Keep the backend on AWS and continue using ECS Fargate.
- Use Aurora PostgreSQL Serverless v2 for scale-to-zero-ish database behavior.
- Avoid database-level migration and PostgreSQL major-version downgrade risk.
- Allow simple traffic cutover and simple rollback during validation.

## Non-Goals

- Preserve existing Strapi content or database records.
- Preserve the existing production admin users, API tokens, or deployment state.
- Change the frontend deployment architecture.
- Re-architect away from Strapi.

## Current State

- Frontend: Nuxt on ECS Fargate
- Backend: Strapi on ECS Fargate
- Database: Amazon RDS PostgreSQL 18.3
- Runtime config source: AWS Secrets Manager
- Traffic: ALB routes `api.adierkens.com` to the current backend ECS service

Because data retention is no longer required, the database compatibility blocker can be removed by treating the new Aurora-backed backend as a fresh production environment.

## Recommended Approach

Create a new Strapi runtime path backed by Aurora PostgreSQL Serverless v2, deploy the existing backend code into it, bootstrap the new admin user and required tokens/settings manually, validate it off the public hostname, then switch the ALB route for `api.adierkens.com` to the new service.

This is the best fit because it:

- reaches the AWS Aurora target immediately
- avoids unsafe PostgreSQL downgrade work
- minimizes operational complexity
- keeps rollback limited to moving traffic back to the old target group if validation fails

## Alternatives Considered

### 1. Fresh Aurora-backed Strapi replacement

**Recommendation:** yes

**Pros**

- No database migration risk
- Fastest route to Aurora Serverless
- Clean operational cutover

**Cons**

- Existing content and admin/security objects are discarded
- Requires manual bootstrap of the new Strapi instance

### 2. Temporary intermediate RDS/PostgreSQL bridge before Aurora

**Recommendation:** no

**Pros**

- More gradual sequence of changes

**Cons**

- Adds unnecessary work now that state preservation is not required
- Still spends effort on migration mechanics that no longer matter

### 3. Wait for Aurora PostgreSQL 18 support

**Recommendation:** no

**Pros**

- Lowest change rate

**Cons**

- Delays the cost goal for no benefit once data preservation is out of scope

## Target Architecture

The target runtime stays close to the current deployment shape:

1. Nuxt frontend remains on ECS Fargate.
2. Strapi remains on ECS Fargate.
3. Strapi data moves to a fresh Aurora PostgreSQL Serverless v2 cluster.
4. Secrets Manager continues to provide runtime secrets.
5. S3 remains the media store if uploads are still needed.
6. ALB host-based routing continues to serve `api.adierkens.com`.

The difference is that the backend will be treated as a new production environment rather than a migrated one.

## Components and Responsibilities

### New Aurora cluster

- Holds the fresh Strapi database
- Provides the writer endpoint used by the replacement service
- Uses serverless capacity with auto-pause behavior

### New backend runtime secret

- Stores the fresh `DATABASE_URL`
- Stores the new Strapi runtime secrets for the replacement service

### New backend ECS service and target group

- Runs the fresh Strapi application instance
- Allows smoke-testing before public traffic is moved

### Existing backend ECS service and RDS instance

- Stay unchanged until cutover validation succeeds
- Act only as rollback infrastructure during the short validation window

## Data Flow

### Before cutover

1. The existing production backend keeps serving traffic.
2. A fresh Aurora-backed backend is deployed separately.
3. The new backend boots against an empty Aurora database.
4. An admin user and required API tokens are created manually in the new environment.
5. Smoke checks are run against the new environment before traffic moves.

### At cutover

1. The ALB route for `api.adierkens.com` is switched to the new target group.
2. The new ECS service becomes the public Strapi backend.
3. The old service is left available only long enough to confirm the cutover.

### After cutover

1. The new Aurora-backed service handles all production traffic.
2. The old ECS service and old RDS instance can be removed once validation is complete.

## Cutover Strategy

This should be treated as a fresh replacement cutover rather than a migration.

### Preparation

1. Provision the Aurora PostgreSQL Serverless v2 cluster.
2. Create a new runtime secret for the replacement backend.
3. Create a new ECS service and target group for the replacement backend.
4. Deploy the current Strapi code to the new ECS service.
5. Confirm Strapi boots cleanly against the fresh Aurora database.

### Bootstrap

1. Create the new Strapi admin user.
2. Create any required API tokens or transfer tokens.
3. Apply any required runtime or application settings manually.
4. Confirm the service behaves correctly in its pre-cutover URL or test path.

### Cutover

1. Update the ALB routing so `api.adierkens.com` points to the new target group.
2. Verify `/health`, admin login, and required API usage.
3. If validation fails, point the ALB back to the old target group immediately.

### Post-cutover

1. Keep the old service and RDS instance only for the brief rollback period.
2. Remove them once the new backend is accepted as the new source of truth.

## Application and Configuration Changes

The backend application code should remain largely the same. Expected changes are operational rather than architectural:

- create a new `DATABASE_URL` for Aurora
- confirm the final SSL setting for Aurora connectivity
- document the fresh bootstrap process for admin users and API tokens
- update backend runbooks so they describe the new Aurora-backed production state

The frontend should not require code changes for this work.

## Error Handling and Failure Modes

### Empty backend assumptions

If the frontend expects existing Strapi content, it may show empty-state behavior after cutover. This should be validated explicitly before production traffic moves.

### Aurora connectivity or TLS issues

The replacement backend may fail to boot if the final Aurora SSL settings are wrong. This should be validated before public routing changes.

### Manual bootstrap omissions

If the new admin user, tokens, or required settings are not recreated before cutover, the backend may appear healthy but still be operationally incomplete. The bootstrap checklist must be treated as part of the cutover.

### ALB routing mistake

If the ALB host rule points to the wrong target group, production traffic will fail even if the new service is healthy. The cutover should include explicit route verification immediately after the change.

## Rollback Plan

If the fresh Aurora-backed backend fails after cutover:

1. Point the ALB route for `api.adierkens.com` back to the old target group.
2. Confirm the old RDS-backed backend is serving traffic again.
3. Leave the new Aurora-backed service in place for debugging, but out of production traffic.

Because existing data is being discarded, rollback is about traffic routing, not data restoration.

## Validation Plan

The replacement is complete only when the following checks pass:

- `https://api.adierkens.com/health` returns healthy after cutover
- Strapi admin loads and accepts login with the newly created admin user
- required API tokens/settings have been recreated successfully
- the frontend still behaves acceptably with the new backend state
- the new ECS service is stable against Aurora

## Success Criteria

- Production traffic for `api.adierkens.com` reaches the fresh Aurora-backed Strapi service
- Aurora PostgreSQL Serverless v2 is the live production database
- The old RDS-backed service is no longer required
- No database downgrade or state migration is needed
