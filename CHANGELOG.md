# Changelog

## [0.10.1](https://github.com/niieani/bb-project/compare/v0.10.0...v0.10.1) (2026-12-12)


### Bug Fixes

* **menubar:** prevent process executor starvation (BB-krezgwel) ([debf8b3](https://github.com/niieani/bb-project/commit/debf8b370b1a1ef7e3f7d43a0bb5c3a2daf27e47))
* **menubar:** repair missing login registration (BB-gcpevkel) ([81731ad](https://github.com/niieani/bb-project/commit/81731ad5c94a007bcd9ada485ce068540b0c229c))
* **release:** expose bounded menubar stages (BB-krezgwel) ([3a8e25b](https://github.com/niieani/bb-project/commit/3a8e25ba5cbc035a6d31f8f38a6c0122432ce483))
* **release:** isolate menubar recovery (BB-krezgwel) ([3ee876a](https://github.com/niieani/bb-project/commit/3ee876a7d785662fcb8fa49202bf2e64d5f7b89e))
* **release:** use symbol macOS minimum in menu bar Homebrew cask ([79b6731](https://github.com/niieani/bb-project/commit/79b6731941b81674646c4b444cd254d48de327d7))

## [0.10.0](https://github.com/niieani/bb-project/compare/v0.9.0...v0.10.0) (2026-07-11)


### Features

* **macos:** add CLI-matched repository status dots (BB-gcpevkel) ([8b9ba35](https://github.com/niieani/bb-project/commit/8b9ba3577cb4641ecff2f19f0c5059f1d2e41561))
* **macos:** add safe project fixes (BB-hnmjxggc) ([f529e04](https://github.com/niieani/bb-project/commit/f529e042f202a36feee62b2f7da64685cbd3ed6b))
* **macos:** add targeted project sync (BB-lmwqykdw) ([fc67f29](https://github.com/niieani/bb-project/commit/fc67f291ef8d5c7c8e387f68554843d8761dc94a))
* **macos:** show global sync progress (BB-tscswtll) ([5d191a8](https://github.com/niieani/bb-project/commit/5d191a8fab852c39f9edcce0aaf13bba2e006c83))


### Bug Fixes

* **macos:** prevent menu details from collapsing (BB-gcpevkel) ([09a5124](https://github.com/niieani/bb-project/commit/09a5124e4bb55c691b64795bf062cf07c0005e52))
* **macos:** scroll long menu bar attention lists (BB-gcpevkel) ([e5cc468](https://github.com/niieani/bb-project/commit/e5cc4680f18dea955b17384c09d9ed791e9a961e))
* **macos:** stabilize overview decoding and menu scrolling (BB-gcpevkel) ([67931d6](https://github.com/niieani/bb-project/commit/67931d6831abee759f40046b1ac75f3bf5062537))
* **release:** bound notarization wait (BB-krezgwel) ([8c2d754](https://github.com/niieani/bb-project/commit/8c2d7540bf517c12f35bdbc1a007be797cc9e380))
* **sync:** track reconciliation progress (BB-tscswtll) ([8affcab](https://github.com/niieani/bb-project/commit/8affcabef6d055badfa9313f130a0bc0a9b08ca1))

## [0.9.0](https://github.com/niieani/bb-project/compare/v0.8.1...v0.9.0) (2026-07-11)


### Features

* **macos:** move attention notifications into menu app (BB-gcpevkel) ([542945c](https://github.com/niieani/bb-project/commit/542945cdd038562d1cd39d205a80401a4f3b413a))


### Bug Fixes

* **macos:** isolate production services from fixture launches (BB-gcpevkel) ([0fe27ee](https://github.com/niieani/bb-project/commit/0fe27eeddc4dd041a489a7a2aecab499af233154))

## [0.8.1](https://github.com/niieani/bb-project/compare/v0.8.0...v0.8.1) (2026-07-11)


### Bug Fixes

* **release:** unblock loaded macOS runners ([81f6c35](https://github.com/niieani/bb-project/commit/81f6c3515b2dba4570f439e48f0bf50e7d52042c))

## [0.8.0](https://github.com/niieani/bb-project/compare/v0.7.0...v0.8.0) (2026-07-11)


### Features

* **journal:** add fleet sync history ([d1715bb](https://github.com/niieani/bb-project/commit/d1715bbdbadd0b05b90854fef7c7ba4a84fb8a56))
* **journal:** record repair and notification events ([921c189](https://github.com/niieani/bb-project/commit/921c18962039d47f212a2e7ac549180e621cebff))
* **menubar:** add fleet dropdown and refresh (BB-oqeftwks) ([abd5c14](https://github.com/niieani/bb-project/commit/abd5c14523df94986108145b5bf756084485fa43))
* **menubar:** add native fleet title app (BB-qdcoxizm) ([57a6d86](https://github.com/niieani/bb-project/commit/57a6d862d3a196e1e00d260d9d4c5d74f252bb3f))
* **overview:** add cross-machine state matrix (BB-bmtjwuyh) ([b97f978](https://github.com/niieani/bb-project/commit/b97f9789965e073ec148c627283670ca5821a0cc))
* **release:** ship signed menubar app (BB-krezgwel) ([7b81564](https://github.com/niieani/bb-project/commit/7b81564cd83b11153cbfa629b6206a7c528d81a9))
* **status:** freeze fleet attention contract (BB-qiqmeetv) ([2de09bb](https://github.com/niieani/bb-project/commit/2de09bb37f169f31772af6917784b14004f60bf2))

## [0.7.0](https://github.com/niieani/bb-project/compare/v0.6.4...v0.7.0) (2026-07-11)


### Features

* **fix:** group repositories by sync tier (BB-omwlbqoh) ([9759ff4](https://github.com/niieani/bb-project/commit/9759ff4fbd0c0c59bf0e782d964fb5726cdd3ce7))
* **notify:** aggregate activity-aware alerts (BB-mncxyvws) ([6438911](https://github.com/niieani/bb-project/commit/6438911ee88ea8ba4ed8212d102535bdbfefd448))
* **sync:** add tiered repo states (BB-tgjdlgzg) ([fab324b](https://github.com/niieani/bb-project/commit/fab324b78350e4de9c5af2f36e1b2fb7eccac744))
* **sync:** verify remote format alignment (BB-ajbvgxuh) ([5d90d11](https://github.com/niieani/bb-project/commit/5d90d11d4c77e2bb45d6f28c41159bad1be4e107))

## [0.6.4](https://github.com/niieani/bb-project/compare/v0.6.3...v0.6.4) (2026-03-17)


### Bug Fixes

* allow legacy pkcs12 cipher in release check ([3dc5920](https://github.com/niieani/bb-project/commit/3dc592074529d9b119e3ea0a0725ba56251b18a3))

## [0.6.3](https://github.com/niieani/bb-project/compare/v0.6.2...v0.6.3) (2026-03-17)


### Bug Fixes

* read 1password attachment content for release signing ([647a65b](https://github.com/niieani/bb-project/commit/647a65bc823ba43f4de0b7c56d06899d8a72bdcf))

## [0.6.2](https://github.com/niieani/bb-project/compare/v0.6.1...v0.6.2) (2026-03-17)


### Bug Fixes

* export Apple signing password to goreleaser env ([26bf10c](https://github.com/niieani/bb-project/commit/26bf10c5ea9a2cdb8e5723ce0124b80900edd1c5))

## [0.6.1](https://github.com/niieani/bb-project/compare/v0.6.0...v0.6.1) (2026-03-17)


### Bug Fixes

* sign and notarize macOS release artifacts ([6605745](https://github.com/niieani/bb-project/commit/6605745399a3eacb11bb93e24a424c76ded736fc))

## [0.6.0](https://github.com/niieani/bb-project/compare/v0.5.0...v0.6.0) (2026-03-17)


### Features

* migrate bubbles v2 component APIs across interactive fix/config flows ([a4b90f9](https://github.com/niieani/bb-project/commit/a4b90f9c7ab249cddebe9b0a10ecefc77f2fd9a3))


### Bug Fixes

* enforce minimum widths for all TUI text inputs ([1bc343d](https://github.com/niieani/bb-project/commit/1bc343d47a81fd69d4d0efbec3f45a0e8ef25c86))
* prevent wizard input overflow from prompt-width miscalculation ([c70f7fd](https://github.com/niieani/bb-project/commit/c70f7fdfe300d39a9523877e6b0c8676a5a41536))
* resolve registered project selectors in bb clone ([c4f2d8a](https://github.com/niieani/bb-project/commit/c4f2d8aa512df3275b6de5cb2c2c8fbef557d3cb))
* **tui:** clarify bb fix summary follow-up actions ([0d96e43](https://github.com/niieani/bb-project/commit/0d96e43898f20eea1f230b8f1ac92f2f7ea37120))
* wait in bb fix while global lock is held ([0708a0c](https://github.com/niieani/bb-project/commit/0708a0cfbecdad9310e441fc506f4fc08e6fe18e))

## [0.5.0](https://github.com/niieani/bb-project/compare/v0.4.0...v0.5.0) (2026-02-17)


### Features

* **fix:** add stash workflow, pre-push commit toggle, and commit visibility in fix summaries ([cfcd328](https://github.com/niieani/bb-project/commit/cfcd328167c3eeef9a0b02d3ef66ef551e3c1c33))
* **github:** detect and guide `gh` install/auth prerequisites across onboarding, doctor, and GitHub operations ([65fa32c](https://github.com/niieani/bb-project/commit/65fa32c3860107a4f8877636f04a72fbf56352e3))
* **repo-move:** add cross-machine catalog move flow with `bb repo move`, `catalog_mismatch`, and `bb fix move-to-catalog` ([b2c8389](https://github.com/niieani/bb-project/commit/b2c8389a9a032670d7d19fe083861315817d042e))


### Bug Fixes

* **fix-tui:** make `i` toggle ignore/unignore in `bb fix` list mode ([529d52e](https://github.com/niieani/bb-project/commit/529d52e74f3c63bb69fb1243448d0dc6898452da))
* **fix:** checkout publish branch before commit flows ([fac42e8](https://github.com/niieani/bb-project/commit/fac42e81f42cc34fb2a6741cc0da720b8732fe89))
* **fix:** scope targeted remediation, surface concrete clone failures, and add GitHub remote format templating ([c718c77](https://github.com/niieani/bb-project/commit/c718c773536ac9ba63e6927b4452e5ced5d0f481))

## [0.4.0](https://github.com/niieani/bb-project/compare/v0.3.0...v0.4.0) (2026-02-16)


### Features

* **fix-tui:** compact `bb fix` list chrome, reclaim table space, and add `not cloned` tier ([04b4e64](https://github.com/niieani/bb-project/commit/04b4e6499bc92e01daf4add5863975efa1e11a6d))
* **fix-tui:** run current fix on `enter` when no fixes are selected ([f34fadb](https://github.com/niieani/bb-project/commit/f34fadb188bd9bdc18d787ec2a0386bca0507cc9))
* **fix-tui:** standardize bordered list header pattern and tighten footer/details rendering ([86f1c1e](https://github.com/niieani/bb-project/commit/86f1c1e5ed866046ebde56ac84064cdf84ede766))
* **fix:** probe GitHub push access via `gh`, refresh unknown access in `bb fix`, and block push fixes when access is unknown ([8db4beb](https://github.com/niieani/bb-project/commit/8db4beb457d4f690660e0c5de941e2077a1b3cc1))


### Bug Fixes

* **fix-tui:** keep list panel top-anchored by removing render-time top padding ([24264d9](https://github.com/niieani/bb-project/commit/24264d9bae5063c7bcfe36f158bad25bb84051aa))
* **fix-tui:** keep responsive summary fallback visually consistent with pill stats ([104e778](https://github.com/niieani/bb-project/commit/104e778d539b6da8ec1aaccdefcf54f99f8d4b36))
* **fix-tui:** keep titled top border color in sync during `r` revalidation ([3fec908](https://github.com/niieani/bb-project/commit/3fec908cc4b8476a22a0d7303466f3160729c330))
* **fix-tui:** make list-mode stats responsive on narrow widths to prevent broken pill layout ([0e47881](https://github.com/niieani/bb-project/commit/0e478819ca80202e3677a1bdd78c2b3620f30bb1))
* **fix-tui:** remove inter-panel blank rows by expanding list viewport to fill available height ([43c67f1](https://github.com/niieani/bb-project/commit/43c67f13a63a9e582c1648111373d6fba23034b5))
* **fix-tui:** restore sticky footer while keeping top anchor stable when details wrap ([97f98d9](https://github.com/niieani/bb-project/commit/97f98d9d1666a5586eb322bfbec73a8890d49396))
* **fix-tui:** stabilize list-mode layout under wrapped details without scroll jumps ([8571691](https://github.com/niieani/bb-project/commit/8571691017c4bd39992f9f47fc4bf440f92a20d7))
* **fix-tui:** stop single-step list jumps when wrapped details change by removing selection-driven viewport re-bucketing ([d8ad90c](https://github.com/niieani/bb-project/commit/d8ad90c2c3c70efb578872d12868271b9211c87e))
* **fix-ui:** normalize interactive `bb fix` startup progress and hide noisy push-probe error dumps ([a3d5fe1](https://github.com/niieani/bb-project/commit/a3d5fe15e220ef3977ff3c005901192e378a0259))
* **push-access:** trust GitHub viewerPermission and skip dry-run when GH already knows access ([32b9ee6](https://github.com/niieani/bb-project/commit/32b9ee66260f07f016fc2e31363ebe5332f4572b))
* **scan:** re-probe unknown push_access during metadata load for scan ([1753817](https://github.com/niieani/bb-project/commit/1753817be3bade4e823d103062c5bab863f7af74))

## [0.3.0](https://github.com/niieani/bb-project/compare/v0.2.0...v0.3.0) (2026-02-16)


### Features

* **sync:** enforce catalog-scoped reconciliation and explicit clone backfill flow ([df35884](https://github.com/niieani/bb-project/commit/df358847605006bc304607a84ce43a3538a03a9c))


### Bug Fixes

* **release:** run goreleaser within release-please and support tag backfills ([3b88837](https://github.com/niieani/bb-project/commit/3b88837df3e4260617f3e98aa305c0d3ff34d083))

## [0.2.0](https://github.com/niieani/bb-project/compare/v0.1.0...v0.2.0) (2026-02-16)


### Features

* **cli:** add `bb clone`/`bb link` with explicit clone presets, GitHub HTTP repo links, and immediate state registration ([2389f5a](https://github.com/niieani/bb-project/commit/2389f5a3a498e4d3886c1ff0a2ab33d021c8f589))
* **config-wizard:** add catalog edit controls for preset/layout/push defaults and improve `bb clone` missing-arg hints ([6b0d355](https://github.com/niieani/bb-project/commit/6b0d3554cc1d0ba6448edf4befd14674d4be2bf5))
* **config:** move Lumen auto-commit default to dedicated Fixes tab and gate by availability ([098b388](https://github.com/niieani/bb-project/commit/098b38844c0d20a5fe21f0221b4007894314e974))
* **fix:** add configurable Lumen auto-commit defaults and switch visual diff shortcut to alt+v ([f5fbdd6](https://github.com/niieani/bb-project/commit/f5fbdd622158cd2e80b5492f60be854e5d81da1f))
* **lumen:** add optional Lumen integration to `bb fix` + new `bb diff`/`bb operate` passthrough commands ([5745415](https://github.com/niieani/bb-project/commit/5745415d0dd92f0752cd3891b2d0d00ce796cf9a))
* **release:** add configurable dev symlink install plus automated release-please + GoReleaser/Homebrew distribution ([7399800](https://github.com/niieani/bb-project/commit/73998002bb89be0955d9d5f407b9c3aaa3171267))


### Bug Fixes

* **fix-tui:** dynamically measure wrapped details and shrink list viewport to keep header/footer visible ([9a86687](https://github.com/niieani/bb-project/commit/9a86687e2a2a054a2a8982dc183a1826d6c893ff))
* **fix-tui:** stabilize list viewport when wrapped details change height ([176b0b8](https://github.com/niieani/bb-project/commit/176b0b82cc114fac10b23ce7cebc870357bb2146))
* **init:** clarify target resolution, skip post-init scan, and stream remote-creation stdio ([80f2acb](https://github.com/niieani/bb-project/commit/80f2acbb84a7587fc4a5de28124ba58d5dfca5d6))
