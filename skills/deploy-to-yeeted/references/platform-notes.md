# Platform behavior worth knowing

- Isolation: every app runs in its own Firecracker microVM, and builds also
  execute inside throwaway microVMs — a Dockerfile RUN step never touches a
  shared daemon. Do not attempt anything that depends on seeing the host.
- Pools: development and production run on separate capacity pools.
  Development deployments idle out and wake on traffic; production is
  always-on and supervised (auto-relaunch, auto-rollback of a crashlooping
  fresh version).
- Free tier: lifetime deploy/build quotas apply, and production entitlement
  is plan-gated. A plan downgrade schedules production DATA for deletion
  after a grace window — `database_list` shows `purge_after` when that is
  pending. Surface it to the user immediately.
- URLs: every deployment gets `https://<project>-<hash>.gw.yeeted.ai`.
  Custom domains attach via the dashboard.
- Build failures return the build log through `status`/`diagnose`; error
  text is sanitized (internal addresses appear as [internal-address]) — that
  marker means a platform-side address, not app misconfiguration.
- Batches: placement fails when a wave of deploys exceeds pool headroom
  (cause_category=platform). Deploy in waves or pass queue_on_capacity.
