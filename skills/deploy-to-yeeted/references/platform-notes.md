# Platform behavior worth knowing

- Isolation: every app runs in its own Firecracker microVM, and builds also
  execute inside throwaway microVMs — a Dockerfile RUN step never touches a
  shared daemon. Do not attempt anything that depends on seeing the host.
- Pools: development and production run on separate capacity pools.
  Development deployments stop 15 minutes after each deploy or wake
  (traffic does not extend the timer; Extend in the dashboard resets it) and
  the next request starts them again;
  production is always-on and supervised (auto-relaunch, auto-rollback of a
  crashlooping fresh version). Each workload gets `YEETED_ENVIRONMENT` set
  to its pool, and a secret can hold a different value per environment.
- Free tier: lifetime deploy/build quotas apply, and production entitlement
  is plan-gated. During the beta the Beta plan (free, Pro's scope, chosen by
  the user on the dashboard's Billing page) lifts the quotas; the paid plans,
  including every plan with production, are not on sale. A plan downgrade schedules production DATA for deletion
  after a grace window — `database_list` shows `purge_after` when that is
  pending. Surface it to the user immediately.
- URLs: every deployment gets `https://<project>-<id>.gw.yeeted.ai`, where
  `<id>` is the owner's short host id; production also answers on
  `https://<project>-<id>.prod.yeeted.ai`, which never serves a preview.
  Custom domains attach via the dashboard, or from yeeted.yaml: `domain:` is
  the PRODUCTION domain, and `domains: {development: ..., production: ...}`
  names one per environment. They are independent, so a development deploy
  never moves the production domain. The deploy reply states the exact DNS
  record to create per domain (a CNAME to the owner's target or to the
  project's own `.gw` hostname, or a TXT at `_yeeted-challenge.<domain>`) and
  whether it is verified; `project_context` reports the same at any time. Relay
  the record to the user rather than sending them off to find it.
- Build failures return the build log through `status`/`diagnose`; error
  text is sanitized (internal addresses appear as [internal-address]) — that
  marker means a platform-side address, not app misconfiguration.
- Batches: placement fails when a wave of deploys exceeds pool headroom
  (cause_category=platform). Deploy in waves or pass queue_on_capacity.
