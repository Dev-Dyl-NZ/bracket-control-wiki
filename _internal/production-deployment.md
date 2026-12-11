# Bracket Control production deployment

Cloudflare Pages serves `app.devdylnz.com`. The existing tunnel connects it to the App on dylys-server. The same host runs the dedicated PostgreSQL 18 instance and serves the Operations Dashboard at `ops.devdylnz.com` behind Cloudflare Access. The dashboard and App use distinct restricted database identities. The former Railway project has been permanently decommissioned.

## Release and monitoring

The owner squash-merges after exact PR CI passes. Post-merge workflows publish the immutable images and App Pages artifact. The dylys-server systemd executor checks CI, image and artifact digests, owner provenance, the migration ledger and backup evidence before deploying. Eligible additive changes use the isolated one-shot migration job after a verified fresh restore. Schedule exceptional changes for owner-approved maintenance.

Verify the protected host release receipt, the App Pages and API revision, the private smoke fixture, Discord and worker readiness. The Ops dashboard reads the protected host receipt and correlates it with GitHub CI, Pages and live application health. The worker delivers a five-minute heartbeat to the external Healthchecks.io check. Check that the five deployment, recovery, consistency and backup timers have a next run.

## Recovery

Use the previous compatible image and App Pages pair for an application-only rollback. When data recovery is required, fence writers, recover the encryption material from Zoho Vault, and verify both the encrypted database archive and Restic snapshot in isolation. Use the encrypted off-site role and ownership baseline to reconstruct restricted access. Reconcile changes since the restore point before the owner authorizes production promotion.

The [production runbook](https://github.com/Dev-Dyl-NZ/Bracket-App/blob/main/docs/SELF-HOSTED-MIGRATION.md) contains exact recovery checks and maintenance steps. Keep production credentials and detailed recovery evidence out of the published Wiki.
