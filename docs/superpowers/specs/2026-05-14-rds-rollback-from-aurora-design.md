# RDS Rollback from Aurora Attempt Design

## Problem

The Aurora migration effort is no longer desired. The production backend should remain on the current RDS-backed Strapi deployment, and all AWS resources and local/repository artifacts created for the abandoned Aurora path should be removed without disrupting the live RDS service.

## Goals

- Keep the current RDS-backed Strapi production path live and unchanged.
- Remove all AWS resources created specifically for the abandoned Aurora path.
- Remove local and repository artifacts created specifically for the abandoned Aurora path.
- Perform the cleanup in a dependency-safe order that does not break production.

## Non-Goals

- Change the current RDS production deployment.
- Rebuild or redeploy the live backend.
- Delete non-Aurora specs, plans, or repository history unrelated to the abandoned Aurora attempt.

## Current State

- Live production backend remains the original RDS-backed Strapi service.
- The abandoned Aurora path created:
  - Aurora cluster `adierkens-strapi-aurora`
  - Aurora instance `adierkens-strapi-aurora-1`
  - Secrets `adierkens/strapi/database-aurora` and `adierkens/strapi/backend-runtime-aurora`
  - Target group `adierkens-backend-aurora-tg`
  - ECS task definition family `adierkens-strapi-backend-aurora`
  - ECS service `adierkens-strapi-backend-aurora`
  - CloudWatch log group `/ecs/adierkens-strapi-backend-aurora`
  - Local/repo planning artifacts and a dedicated backend worktree

The desired end state is the original RDS deployment only, with the Aurora branch of work fully removed.

## Recommended Approach

Execute a full rollback now, in reverse dependency order, while verifying at each step that `api.adierkens.com` still points to the original backend target group and remains healthy.

This is the best fit because it:

- matches the user’s explicit change in direction
- minimizes leftover AWS cost and operational drift
- reduces confusion by removing abandoned local/repo artifacts
- keeps production anchored to the known-good RDS path

## Alternatives Considered

### 1. Full rollback now

**Recommendation:** yes

**Pros**

- Cleanest final state
- Removes unused cost and infrastructure drift immediately
- Aligns with the new desired architecture

**Cons**

- Deletes the abandoned work rather than preserving it for reference

### 2. Staged rollback

**Recommendation:** no

**Pros**

- Keeps more audit surface temporarily

**Cons**

- Leaves drift and costs in place longer
- Requires another cleanup pass later

### 3. Archive/disable only

**Recommendation:** no

**Pros**

- Minimal immediate work

**Cons**

- Leaves unnecessary AWS resources and local clutter behind
- Increases the chance of future confusion

> **Historical document:** this design captures an **intermediate AWS ECS/RDS production state** and
> Aurora rollback path from before the later full AWS decommission of `adierkens-ui` and
> `adierkens-strapi`. It documents a temporary stage in the project's evolution — specifically,
> the decision to abandon Aurora while still on AWS ECS — and does not reflect the current
> deployment state. The architecture described below (AWS ECS, RDS, Aurora attempts) was already
> retired when the entire AWS deployment was subsequently removed.

## Historical Target Architecture

The target state is the original production architecture:

1. Nuxt frontend remains on ECS Fargate.
2. Strapi backend remains on the original ECS service backed by RDS.
3. ALB routing for `api.adierkens.com` continues to point to the original backend target group.
4. All Aurora-specific AWS resources are deleted.
5. All Aurora-specific local/repository artifacts are deleted.

## Components and Responsibilities

### Original RDS-backed backend

- Remains the live production backend
- Must stay untouched during the rollback except for verification

### Aurora-side AWS resources

- Must be deleted in dependency-safe order
- Include the abandoned service, task definitions, target group, log group, secrets, and database resources

### Local/repository Aurora artifacts

- Must be deleted only if they are specific to the abandoned Aurora path
- Include Aurora-specific spec/plan files and the dedicated backend worktree

## Rollback Flow

### Pre-check

1. Verify the ALB rule for `api.adierkens.com` points to the original backend target group.
2. Verify `https://api.adierkens.com/health` is healthy before any deletion starts.

### AWS cleanup

1. Delete the temporary preview listener rule used for the Aurora path.
2. Scale down and delete the replacement ECS service.
3. Deregister the Aurora task definition revisions.
4. Delete the Aurora target group and its log group.
5. Delete the Aurora instance and cluster.
6. Delete the Aurora-specific secrets.

### Local/repository cleanup

1. Delete Aurora-specific plan/spec files.
2. Delete the dedicated backend Aurora worktree.

## Error Handling and Failure Modes

### Live route drift

If `api.adierkens.com` no longer points at the original backend target group, restore that route first and only then continue cleanup.

### Delete dependency failures

If AWS rejects a delete operation because another Aurora-side resource still depends on it, remove the dependency and retry rather than skipping ahead.

### Over-broad local cleanup

If a cleanup step would delete tracked files outside the Aurora-specific artifacts, stop and narrow the scope rather than broad-cleaning the repository.

## Validation Plan

The rollback is complete only when:

- `https://api.adierkens.com/health` is still healthy
- the ALB rule for `api.adierkens.com` still points to the original backend target group
- Aurora cluster and instance no longer exist
- Aurora-specific secrets no longer exist
- Aurora-specific ECS service, task definitions, target group, and log group no longer exist
- the dedicated backend Aurora worktree is gone
- the Aurora-specific spec/plan files are gone

## Success Criteria

- Production remains on the original RDS-backed Strapi deployment
- No Aurora-specific AWS resources remain
- No abandoned Aurora-specific local/repository artifacts remain
- The environment clearly reflects the decision to stay on RDS
