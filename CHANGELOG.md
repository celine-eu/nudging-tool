# CHANGELOG

<!-- version list -->

## v1.8.1 (2026-12-22)

### Bug Fixes

- **deps**: Anyio and certifi to their CVE-fixed releases
  ([`33b46df`](https://github.com/celine-eu/nudging-tool/commit/33b46df5b3c989d84192a8679b5e36701e2d2ad3))


## v1.8.0 (2026-11-06)

### Features

- Fair commitment copy in it/en/es templates
  ([`1ef93f6`](https://github.com/celine-eu/nudging-tool/commit/1ef93f6ff8f7aa2591c93d56e3e1787076188575))

- Normalize CELINE_POICIES* use
  ([`1f07883`](https://github.com/celine-eu/nudging-tool/commit/1f07883c232a73df087f99f572be58d598628e3e))


## v1.7.1 (2026-10-08)

### Bug Fixes

- Serve api docs only in dev unless CELINE_PUBLIC_DOCS is set
  ([`d019588`](https://github.com/celine-eu/nudging-tool/commit/d019588dc657540c565983128f4bc3d05ea3e364))

- Startup seeds the fixture preferences only under CELINE_ENV=dev
  ([`60953a5`](https://github.com/celine-eu/nudging-tool/commit/60953a5fda3f7a4e56748f885896cbef68bc4ea2))

- Validate web-push endpoints, drop VAPID fallback for click tokens
  ([`d297c9c`](https://github.com/celine-eu/nudging-tool/commit/d297c9c03e5b78967ee80dcd9cffc90d01c199df))

### Chores

- Drop the celine-sdk release TODOs now that 2.0.0 ships them
  ([`2b76259`](https://github.com/celine-eu/nudging-tool/commit/2b762599da225f3bcf51c2b04f1bd1e8c7c04ba1))

- Upgrade celine-sdk to 2.0.0
  ([`c72404e`](https://github.com/celine-eu/nudging-tool/commit/c72404ec948c7d7c6c81e493592a0e3b4cd7afbf))


## v1.7.0 (2026-10-02)

### Bug Fixes

- Review cap limits on email, closes #36
  ([`28f5170`](https://github.com/celine-eu/nudging-tool/commit/28f5170cdb1e6fa57232fa13199021544b280655))

### Chores

- Upgrade sdk
  ([`3225f97`](https://github.com/celine-eu/nudging-tool/commit/3225f97b06698fed9144fb68d1b82a9d2f9c7d65))

### Features

- **delivery**: HTML e-mail bodies and grid_risk_report rule; uncatalogued kinds stay suppressed
  ([`207e323`](https://github.com/celine-eu/nudging-tool/commit/207e323c4c1afefa914c9bf83a122ebeae25ab98))


## v1.6.6 (2026-09-09)

### Bug Fixes

- Dedup without provoking the DB; never log the bearer token
  ([`08af4b7`](https://github.com/celine-eu/nudging-tool/commit/08af4b7d20145c3bd66860a7050f37a3800f6a39))


## v1.6.5 (2026-09-08)

### Bug Fixes

- Bump build-and-inspect-python-package to v3.0.1 (twine 7 accepts metadata 2.5)
  ([`141297a`](https://github.com/celine-eu/nudging-tool/commit/141297a35fc9df87fbadbad1861ce13d96d6b042))


## v1.6.4 (2026-09-08)

### Bug Fixes

- Scheduler survives dedup rollback; pass PEM VAPID key as py_vapid.Vapid; ingest errors honour
  IngestErrorDetail
  ([`310926b`](https://github.com/celine-eu/nudging-tool/commit/310926beeaf1cda3a42101f573e4dd83db916977))

### Chores

- Update harness
  ([`42786ff`](https://github.com/celine-eu/nudging-tool/commit/42786ff731270cda80cbbad37765ff3927d50a97))

- Update workfow image version
  ([`11eb9bd`](https://github.com/celine-eu/nudging-tool/commit/11eb9bd3ecba6601e11ea4df65f17ae81fca8d4f))


## v1.6.3 (2026-07-10)

### Bug Fixes

- Notification languages and notification enabling
  ([`998c3be`](https://github.com/celine-eu/nudging-tool/commit/998c3bed2431f5e2c6140f7c8296a9f05740f7ef))


## v1.6.2 (2026-07-02)

### Bug Fixes

- Use sdk group extraction
  ([`27839e4`](https://github.com/celine-eu/nudging-tool/commit/27839e48f074606bcb80f907146bdc2a77225f25))

### Chores

- Upgrade celine-sdk to 1.13.0
  ([`39978fe`](https://github.com/celine-eu/nudging-tool/commit/39978fe2dc0b1deb0a1e8592f6c6a1c890cf953c))


## v1.6.1 (2026-05-08)

### Bug Fixes

- Include seed/ directory in Docker image
  ([`b801af2`](https://github.com/celine-eu/nudging-tool/commit/b801af23c7de346023e27b6cbcd132e779b233cb))


## v1.6.0 (2026-05-04)

### Chores

- Update docs
  ([`6ef1f60`](https://github.com/celine-eu/nudging-tool/commit/6ef1f60bd8168d57f785e84264f57bdc6fb031eb))

- Update docs
  ([`3e2a324`](https://github.com/celine-eu/nudging-tool/commit/3e2a3240d61efbabd124a57799164db9893ae747))

- Upgrade celine-sdk to 1.10.0
  ([`9badfc6`](https://github.com/celine-eu/nudging-tool/commit/9badfc6e1799c8104891d18b746667a827dfd113))

- Upgrade celine-sdk to 1.11.0
  ([`e35aea0`](https://github.com/celine-eu/nudging-tool/commit/e35aea002197d829c09e8c7bedee274281dfb976))

- Upgrade celine-sdk to 1.12.0
  ([`5320a43`](https://github.com/celine-eu/nudging-tool/commit/5320a43041d67c4de99b6ced48e18cbd3fb2cf6d))

- Upgrade celine-sdk to 1.12.1
  ([`a5f98a7`](https://github.com/celine-eu/nudging-tool/commit/a5f98a75d524c8537477577e8696d30737a904f5))

- **deps**: Bump fastapi from 0.129.0 to 0.133.0
  ([`73fb82c`](https://github.com/celine-eu/nudging-tool/commit/73fb82c141b520d6dccf6902b27edc99a8c5e922))

- **deps**: Bump the runtime-dependencies group across 1 directory with 3 updates
  ([`febf750`](https://github.com/celine-eu/nudging-tool/commit/febf75070208255f4698a009b6bff335a8636a47))

- **deps-dev**: Bump the development-dependencies group across 1 directory with 3 updates
  ([`e27bdef`](https://github.com/celine-eu/nudging-tool/commit/e27bdef37aef67ce50401660d312f6413cdcf5b1))

### Continuous Integration

- Bump the actions group across 1 directory with 5 updates
  ([`d845cfc`](https://github.com/celine-eu/nudging-tool/commit/d845cfc3c1576d03e2f47f7db13be3335539c828))

### Features

- Added tracking on notification interaction
  ([`bd020f3`](https://github.com/celine-eu/nudging-tool/commit/bd020f34797ea290372ce9e60071a507c4c52f53))


## v1.5.0 (2026-04-15)

### Chores

- Updarte ref
  ([`c232886`](https://github.com/celine-eu/nudging-tool/commit/c2328869b9a922f56c3cb7739ddc267ad90fb47e))

- Upgrade celine-sdk to 1.7.0
  ([`c7e5b1e`](https://github.com/celine-eu/nudging-tool/commit/c7e5b1e722d4d0279979208aa822a2e93b590368))

- Upgrade celine-sdk to 1.8.0
  ([`7501d62`](https://github.com/celine-eu/nudging-tool/commit/7501d625b2cb7435056333f741f7197063f03bb0))

### Features

- Add the notification via mail
  ([`e7cd10b`](https://github.com/celine-eu/nudging-tool/commit/e7cd10b1cc5b9e7b71b5c7d4013a23ff1efa45ea))

- Added new notifications
  ([`676df3a`](https://github.com/celine-eu/nudging-tool/commit/676df3a02a8fb9a81c85fc3c723b1107157b8c6d))


## v1.4.0 (2026-04-07)

### Chores

- Upgrade celine-sdk to 1.6.0
  ([`d7f5cc2`](https://github.com/celine-eu/nudging-tool/commit/d7f5cc246062dede5c4c55407a4fe18405f75ebb))

### Features

- Review seeds errors, add flexibility reminder
  ([`dfdaf80`](https://github.com/celine-eu/nudging-tool/commit/dfdaf80066dfe4855b0cdf6adb362645c2aa65c4))


## v1.3.0 (2026-04-03)

### Bug Fixes

- New event
  ([`48f6713`](https://github.com/celine-eu/nudging-tool/commit/48f6713637cd1998720b8ef24f079c0413f26f9e))

- Vapidkey
  ([`2d72b7c`](https://github.com/celine-eu/nudging-tool/commit/2d72b7cff7fd631f0dccc43ba67768c13cc7ed26))

### Chores

- Add flexibility_opportunity placeholder rule
  ([`fc24e6d`](https://github.com/celine-eu/nudging-tool/commit/fc24e6d426357d85cce58a084f7613a5cf033b72))

- Upgrade celine-sdk to 1.4.3
  ([`f77ed87`](https://github.com/celine-eu/nudging-tool/commit/f77ed873ee9b8a761275a60223ce4d1504df260a))

- Upgrade celine-sdk to 1.5.0
  ([`5b3c483`](https://github.com/celine-eu/nudging-tool/commit/5b3c483e723c2350880abea6046573fbafe355cd))

### Features

- Add flexibility rules stub
  ([`2e1506e`](https://github.com/celine-eu/nudging-tool/commit/2e1506e8c799dc6a9a20374d502361dae7fab052))


## v1.2.2 (2026-03-06)

### Bug Fixes

- Release
  ([`3282e03`](https://github.com/celine-eu/nudging-tool/commit/3282e0380179f51dae8cebd66410a239ae2d8dcc))


## v1.2.1 (2026-03-03)

### Bug Fixes

- Override env
  ([`78f4e85`](https://github.com/celine-eu/nudging-tool/commit/78f4e859cbad4a19371349d64c799afcc2b17826))


## v1.2.0 (2026-03-02)

### Bug Fixes

- Bypass auth on /health
  ([`0a5afd6`](https://github.com/celine-eu/nudging-tool/commit/0a5afd6fb619a78da3a8bcc3386d72e57476df8c))

- Correct load_yaml import
  ([`ab1dc2e`](https://github.com/celine-eu/nudging-tool/commit/ab1dc2e4f69ab14da3dbb2489aafab77358dcd54))

- Use load_seed_dir
  ([`13e6baa`](https://github.com/celine-eu/nudging-tool/commit/13e6baaff904711a4a4dd41751237695fb9fbc3c))

### Features

- Add /health endpoint
  ([`7f1d591`](https://github.com/celine-eu/nudging-tool/commit/7f1d59139a7892b366204cc9df58373b73e8279c))


## v1.1.0 (2026-02-27)

### Features

- Add skaffold, use hatch build
  ([`9064085`](https://github.com/celine-eu/nudging-tool/commit/9064085e3d61c0908989c65301bd3c2f8e6a92f3))


## v1.0.0 (2026-02-26)

- Initial Release
