# [0.52.0](https://github.com/IBM/networking-java-sdk/compare/0.51.2...0.52.0) (2026-12-16)


### Features

* **dns-svcs:** add clear custom resolver cache feature ([#237](https://github.com/IBM/networking-java-sdk/issues/237)) ([7e7be41](https://github.com/IBM/networking-java-sdk/commit/7e7be41fca1ff4ed089308cd27a903fbc85ac711))

## [0.51.2](https://github.com/IBM/networking-java-sdk/compare/0.51.1...0.51.2) (2026-10-28)


### Bug Fixes

* **scripts:** add latest symlink update, remove force push, and delete one-time backfill utility ([7e5b42c](https://github.com/IBM/networking-java-sdk/commit/7e5b42cf5294568cf5f235f081d81a5e70dfd4c2))

## [0.51.1](https://github.com/IBM/networking-java-sdk/compare/0.51.0...0.51.1) (2026-10-28)


### Bug Fixes

* **deps:** update deps org.apache.maven.plugins:maven-failsafe-plugin, org.apache.maven.plugins:maven-surefire-plugin, org.jacoco:jacoco-maven-plugin, okhttp3-version to latest ([5b6829e](https://github.com/IBM/networking-java-sdk/commit/5b6829e6fa18b413b69e83b682cc243444664a38))
* **scripts:** correct javadoc output path from target/site/apidocs to target/reports/apidocs for maven-javadoc-plugin 3.x ([f3933fd](https://github.com/IBM/networking-java-sdk/commit/f3933fddae592509f75042e8627a6d60feb8bdbd))

# [0.51.0](https://github.com/IBM/networking-java-sdk/compare/0.50.1...0.51.0) (2026-10-27)


### Features

* **transit-gateway:** add dynamic_route_server (DRS) connection type support ([edf68ee](https://github.com/IBM/networking-java-sdk/commit/edf68ee3af69a230d6a87b0f5c4553da58d85759))

## [0.50.1](https://github.com/IBM/networking-java-sdk/compare/0.50.0...0.50.1) (2026-10-27)


### Bug Fixes

* **build:** update workflow build env, release commit message ([cbcac8a](https://github.com/IBM/networking-java-sdk/commit/cbcac8a2b508d658cc31e6df0871acc5757f91c8))
* **package:** npm audit fixes and upgrade ([b05f31b](https://github.com/IBM/networking-java-sdk/commit/b05f31b28fedca71478bf1304e923fee6f9ec21b))

# [0.50.0](https://github.com/IBM/networking-java-sdk/compare/0.49.3...0.50.0) (2026-10-19)


### Bug Fixes

* **CIS:** added gateway operation scenarios and fixed label response model ([828fa79](https://github.com/IBM/networking-java-sdk/commit/828fa79a403cdd4d123e06486ba53596575467a5))
* **cis:** update ai security to latest specs ([d5ce6e0](https://github.com/IBM/networking-java-sdk/commit/d5ce6e004036b6183349dd88c0f24c7d6c977566))
* **CIS:** update AI Security with latest specs ([b940130](https://github.com/IBM/networking-java-sdk/commit/b9401305301fa47d3f2f81609a555b31ccc66a83))
* update ai security for apps to latest specs ([5a05b9c](https://github.com/IBM/networking-java-sdk/commit/5a05b9c6c8f6727f31a2e55c74aa8f208417ae9a))


### Features

* **CIS:** Add Support for AI Security for Apps ([0b04815](https://github.com/IBM/networking-java-sdk/commit/0b04815d2e4e7f3e43433f011ec2f45263606a48))

## [0.49.3](https://github.com/IBM/networking-java-sdk/compare/0.49.2...0.49.3) (2026-10-18)


### Bug Fixes

* **release:** fix javadoc build and copy in publish script ([af124fb](https://github.com/IBM/networking-java-sdk/commit/af124fb4ec88482ab3553fe3f99939ec665c6a67))

## [0.49.2](https://github.com/IBM/networking-java-sdk/compare/0.49.1...0.49.2) (2026-10-18)


### Bug Fixes

* **ci:** version changes and audit fixes ([c2fdf60](https://github.com/IBM/networking-java-sdk/commit/c2fdf602ca431f7fa6ee0bd4277ce61d30594667))
* **release:** replace bump2version with scripted version bump, improve Slack notifications, and migrate build scripts to scripts/ ([19cfc6f](https://github.com/IBM/networking-java-sdk/commit/19cfc6fefc98b7eb8caceac27a5ff09f4d93ca91))
* **release:** use SLACK_RELEASE_WEBHOOK_URL for maven publish notification ([fe223ed](https://github.com/IBM/networking-java-sdk/commit/fe223ed7592ee60dd069376c76ab42792bef5f39))

## [0.49.1](https://github.com/IBM/networking-java-sdk/compare/0.49.0...0.49.1) (2026-10-16)


### Bug Fixes

* **deps:** fix npm vulnerabilities using verison upgrade and npm audit fix ([d648fa7](https://github.com/IBM/networking-java-sdk/commit/d648fa74863d7d12c3e1567e2e6c66afd72a8bd8))
* **deps:** GH Actions build step use upgrade ([24edd38](https://github.com/IBM/networking-java-sdk/commit/24edd38c91f94b407845bd16ea9ac01cab500ad8))
* **deps:** upgrade possible version of packages in pom ([5e58ac8](https://github.com/IBM/networking-java-sdk/commit/5e58ac8c88cb8cb5199a5ae716d12f1aa0c93ed4))
* **revert-python:** revert to python 3.14 to fix bump2version release ([813a992](https://github.com/IBM/networking-java-sdk/commit/813a99298150892d5041142400a87e5eb5cc4b2b))
* **revert:** python version revert in build ([5744606](https://github.com/IBM/networking-java-sdk/commit/5744606da0a4069d0697aec54b3401117b314127))

# [0.49.0](https://github.com/IBM/networking-java-sdk/compare/0.48.1...0.49.0) (2026-09-16)


### Features

* Added Redundant Global TGW related changes ([a7f862a](https://github.com/IBM/networking-java-sdk/commit/a7f862a0aacf3b2c1a91bdbdc2d13cb9624b0a6b))
* Added Redundant Global TGW related changes ([4a1c978](https://github.com/IBM/networking-java-sdk/commit/4a1c978472bd16f6127c30d82c4831ff80394319))
* Added Redundant Global TGW related changes ([da5facd](https://github.com/IBM/networking-java-sdk/commit/da5facd9fc80ec2b5c2ec7f5714cf3b951c47101))
* Added Redundant Global TGW related changes ([55f57bf](https://github.com/IBM/networking-java-sdk/commit/55f57bfc3353408ea8e5d7fbae942fb5c7e0440d))
* Added RG ID changes ([f14b3fa](https://github.com/IBM/networking-java-sdk/commit/f14b3facb81c4244a70544f09e4b20769b05764d))
* Added RG ID changes ([919395e](https://github.com/IBM/networking-java-sdk/commit/919395e9cfa9fa7511f49326c613c62c58c708eb))
* Added RG ID changes ([07331ce](https://github.com/IBM/networking-java-sdk/commit/07331ce18fbbf4a1f4b711e39c7bbf4847943d66))

## [0.48.1](https://github.com/IBM/networking-java-sdk/compare/0.48.0...0.48.1) (2026-09-15)


### Bug Fixes

* **npm-deps:** na artifactory to npm registry fixes ([275fdc7](https://github.com/IBM/networking-java-sdk/commit/275fdc7cc90db90021546e259764e7f7e3de1e59))
* **npm-deps:** npm audit fixes ([41563b9](https://github.com/IBM/networking-java-sdk/commit/41563b9e79d3f61935ab3f2c21f14e6405db0408))

# [0.48.0](https://github.com/IBM/networking-java-sdk/compare/0.47.0...0.48.0) (2026-06-09)


### Features

* Add logpush-jobs-api module for CIS Logpush Jobs ([a51990b](https://github.com/IBM/networking-java-sdk/commit/a51990b0821dbf1eedb0e5cb438c1ec8b18a8955))

# [0.47.0](https://github.com/IBM/networking-java-sdk/compare/0.46.0...0.47.0) (2026-05-05)


### Features

* Update CIS SDK — CIS_Frontend_API_Spec-Lists ([#189](https://github.com/IBM/networking-java-sdk/issues/189)) ([2350bd0](https://github.com/IBM/networking-java-sdk/commit/2350bd037a0e3d99ea537198e8347a0554a1bdf6))

# [0.46.0](https://github.com/IBM/networking-java-sdk/compare/0.45.0...0.46.0) (2026-05-05)


### Features

* Add security level setting operations ([#188](https://github.com/IBM/networking-java-sdk/issues/188)) ([83f5610](https://github.com/IBM/networking-java-sdk/commit/83f5610ac87c8ac21e61e63885028df5b1993774))

# [0.45.0](https://github.com/IBM/networking-java-sdk/compare/0.44.0...0.45.0) (2026-04-20)


### Features

* Add batch DNS records ([#186](https://github.com/IBM/networking-java-sdk/issues/186)) ([491d42a](https://github.com/IBM/networking-java-sdk/commit/491d42a33ba2f5aa33cada286cc8212e75132559))

# [0.44.0](https://github.com/IBM/networking-java-sdk/compare/0.43.0...0.44.0) (2026-03-17)


### Features

* **directlink:** add Secrets Manager support for authentication_key ([#183](https://github.com/IBM/networking-java-sdk/issues/183)) ([8a113d0](https://github.com/IBM/networking-java-sdk/commit/8a113d0fc9091e89ef5db2571cbe8e929d73f5eb))

# [0.43.0](https://github.com/IBM/networking-java-sdk/compare/0.42.4...0.43.0) (2026-03-07)


### Features

* **cis/zone-settings:** updated zone settings with latest specs ([#185](https://github.com/IBM/networking-java-sdk/issues/185)) ([2fcc180](https://github.com/IBM/networking-java-sdk/commit/2fcc180a333985a2d9bc4dc0b8051f5ebb2738be))

## [0.42.4](https://github.com/IBM/networking-java-sdk/compare/0.42.3...0.42.4) (2026-02-28)


### Bug Fixes

* **CI:** java docs update changes ([e23f45c](https://github.com/IBM/networking-java-sdk/commit/e23f45c481c17ae14c32d12c3ae78459b35d34a7))

## [0.42.3](https://github.com/IBM/networking-java-sdk/compare/0.42.2...0.42.3) (2026-02-27)


### Bug Fixes

* **CI:** added github actions ([3e108e4](https://github.com/IBM/networking-java-sdk/commit/3e108e404bab3e737da4d1510336dc70c09f257e))
* **CI:** fixed everything from publishing perspective ([6ef7e9b](https://github.com/IBM/networking-java-sdk/commit/6ef7e9b7f28bc6a628068fc453c78b77a322589f))
* **CI:** removed code coverage doc ([f8fa85a](https://github.com/IBM/networking-java-sdk/commit/f8fa85ad60812b6bb29ccd3bf2bd7ed99d343ab8))
* **CI:** update secrets manager baseline ([d6e079f](https://github.com/IBM/networking-java-sdk/commit/d6e079ff1ce3336e6e628d006fb24c467ecd64f8))
* **CI:** updated the publish workflow for maven central upload ([e61d837](https://github.com/IBM/networking-java-sdk/commit/e61d837af9a5e930f151743d05a740276628b28a))
* **CI:** updated to released version and fixed workflow for slack notification ([#179](https://github.com/IBM/networking-java-sdk/issues/179)) ([bfdef9f](https://github.com/IBM/networking-java-sdk/commit/bfdef9f4e8a61523f5f354e16fb6477ed5ca6439))
* **CI:** updating the maven central url properly ([fc881e7](https://github.com/IBM/networking-java-sdk/commit/fc881e79ed614e9b0b3ba0ba708cd91e70abc38a))
* **CI:** use PAT instead of GH Action Drive ([f42b071](https://github.com/IBM/networking-java-sdk/commit/f42b071fa2d5cbd248138b54da7cc4b4020c890a))

## [0.42.1](https://github.com/IBM/networking-java-sdk/compare/0.42.0...0.42.1) (2025-10-16)


### Reverts

* Revert "feat: Introduced prefix-filters for RGRE connections ([#156](https://github.com/IBM/networking-java-sdk/issues/156))" ([#160](https://github.com/IBM/networking-java-sdk/issues/160)) ([b84a805](https://github.com/IBM/networking-java-sdk/commit/b84a805ffca076de057372ac4af2bcac0eada89a))

# [0.42.0](https://github.com/IBM/networking-java-sdk/compare/0.41.0...0.42.0) (2025-10-13)


### Features

* Introduced prefix-filters for RGRE connections ([#156](https://github.com/IBM/networking-java-sdk/issues/156)) ([733ccd6](https://github.com/IBM/networking-java-sdk/commit/733ccd629f7138801141b1fe7284b9421f8b4bb6))

# [0.41.0](https://github.com/IBM/networking-java-sdk/compare/0.40.0...0.41.0) (2025-09-04)


### Features

* **CIS:** add ruleset to modules ([#150](https://github.com/IBM/networking-java-sdk/issues/150)) ([d748792](https://github.com/IBM/networking-java-sdk/commit/d74879274b10815b655fe0b83677fb91c16e3b82))

# [0.40.0](https://github.com/IBM/networking-java-sdk/compare/0.39.2...0.40.0) (2025-08-27)


### Features

* rename allow_gre_traffic_across_zones ([#129](https://github.com/IBM/networking-java-sdk/issues/129)) ([beb14a7](https://github.com/IBM/networking-java-sdk/commit/beb14a76c268962213b611d35a886af86a057cd5))

## [0.39.2](https://github.com/IBM/networking-java-sdk/compare/0.39.1...0.39.2) (2025-07-28)


### Bug Fixes

* **deps:** update dependency com.ibm.cloud:sdk-core to v9.24.3 ([#146](https://github.com/IBM/networking-java-sdk/issues/146)) ([1627c67](https://github.com/IBM/networking-java-sdk/commit/1627c67278f7905a3e10cfc2d825400a4874e3c6))

## [0.39.1](https://github.com/IBM/networking-java-sdk/compare/0.39.0...0.39.1) (2025-06-19)


### Bug Fixes

* Addressed security vulnerability by updating brace-expansion([#140](https://github.com/IBM/networking-java-sdk/issues/140)) ([e09770c](https://github.com/IBM/networking-java-sdk/commit/e09770c0275fbff09361d82bae59a8eff4933f3b))

# [0.39.0](https://github.com/IBM/networking-java-sdk/compare/0.38.3...0.39.0) (2025-06-16)


### Features

* direct link macsec changes ([#135](https://github.com/IBM/networking-java-sdk/issues/135)) ([5f46759](https://github.com/IBM/networking-java-sdk/commit/5f4675977fbb5aef692e8efb8c108d012587783c))

## [0.38.3](https://github.com/IBM/networking-java-sdk/compare/0.38.2...0.38.3) (2025-05-30)


### Bug Fixes

* **deps:** update dependency com.ibm.cloud:sdk-core to v9.24.1 ([#139](https://github.com/IBM/networking-java-sdk/issues/139)) ([5c3dca3](https://github.com/IBM/networking-java-sdk/commit/5c3dca3427c5778c341478227e3eaa52e7d636c2))
* **deps:** update semantic-release monorepo ([#138](https://github.com/IBM/networking-java-sdk/issues/138)) ([d62a27a](https://github.com/IBM/networking-java-sdk/commit/d62a27a1fcb6465e48bdc109ebf5dc4aa062836a))

## [0.38.2](https://github.com/IBM/networking-java-sdk/compare/0.38.1...0.38.2) (2025-05-01)


### Bug Fixes

* **deps:** update dependency @semantic-release/github to v11.0.2 ([#134](https://github.com/IBM/networking-java-sdk/issues/134)) ([b552deb](https://github.com/IBM/networking-java-sdk/commit/b552debcdceb5b998e73acb7e2b20dd8fb7d0fbb))

## [0.38.1](https://github.com/IBM/networking-java-sdk/compare/0.38.0...0.38.1) (2025-04-23)


### Bug Fixes

* **deps:** update dependency com.ibm.cloud:sdk-core to v9.23.1 ([#133](https://github.com/IBM/networking-java-sdk/issues/133)) ([c1da0e4](https://github.com/IBM/networking-java-sdk/commit/c1da0e46ed54e53a1dedb09822a1c4a21014efc4))

# [0.38.0](https://github.com/IBM/networking-java-sdk/compare/0.37.3...0.38.0) (2025-03-27)


### Features

* rename allow_gre_traffic_across_zones ([deb3489](https://github.com/IBM/networking-java-sdk/commit/deb3489ec286be63cbeeab38a3fa5d7622aad810))

## [0.37.3](https://github.com/IBM/networking-java-sdk/compare/0.37.2...0.37.3) (2025-03-12)


### Bug Fixes

* **deps:** update dependency com.ibm.cloud:sdk-core to v9.23.0 ([#124](https://github.com/IBM/networking-java-sdk/issues/124)) ([4c61012](https://github.com/IBM/networking-java-sdk/commit/4c6101250dce580bde491f731cf793e162593a62))

## [0.37.2](https://github.com/IBM/networking-java-sdk/compare/0.37.1...0.37.2) (2025-03-12)


### Bug Fixes

* **deps:** update okhttp monorepo to v4.12.0 ([#125](https://github.com/IBM/networking-java-sdk/issues/125)) ([bfe89bf](https://github.com/IBM/networking-java-sdk/commit/bfe89bfbcf2335e3bdec0413c5f92ee5423c1e04))
* **deps:** update slf4j monorepo to v2.0.17 ([#104](https://github.com/IBM/networking-java-sdk/issues/104)) ([d52a1aa](https://github.com/IBM/networking-java-sdk/commit/d52a1aab0fe1423e6b6bd4a8adbe5b7b2722e90b))

## [0.37.1](https://github.com/IBM/networking-java-sdk/compare/0.37.0...0.37.1) (2024-12-10)


### Bug Fixes

* updating a vulnerable pakcage to the latest version number ([#100](https://github.com/IBM/networking-java-sdk/issues/100)) ([29f7627](https://github.com/IBM/networking-java-sdk/commit/29f7627bc1674ce5d126a5b1eec7f689765e5f70))

# [0.37.0](https://github.com/IBM/networking-java-sdk/compare/0.36.0...0.37.0) (2024-06-13)


### Bug Fixes

* fixing semantic-release failure ([#93](https://github.com/IBM/networking-java-sdk/issues/93)) ([4ce99e0](https://github.com/IBM/networking-java-sdk/commit/4ce99e07ed1b0d20a861be56cc8627ff28ed0589))
* fixing semantic-release failure ([#95](https://github.com/IBM/networking-java-sdk/issues/95)) ([0c95530](https://github.com/IBM/networking-java-sdk/commit/0c9553064f5300b4df3d38e8528120a9567f39c0)), closes [#92](https://github.com/IBM/networking-java-sdk/issues/92)


### Features

* including RGRE changes ([#92](https://github.com/IBM/networking-java-sdk/issues/92)) ([71bcddf](https://github.com/IBM/networking-java-sdk/commit/71bcddff284632836ed7748419afc2631be33c9d))

# [0.36.0](https://github.com/IBM/networking-java-sdk/compare/0.35.1...0.36.0) (2024-03-14)


### Features

* directlink - dedicated vlan mapping ([226551e](https://github.com/IBM/networking-java-sdk/commit/226551e7ed012aaa872758777b5094d24ecd773b))
* directlink provider updated to latest specs ([7574f00](https://github.com/IBM/networking-java-sdk/commit/7574f005c8df4bd01c03f826dc2a5c02363ee874))

## [0.35.1](https://github.com/IBM/networking-java-sdk/compare/0.35.0...0.35.1) (2024-03-08)


### Bug Fixes

* updating dependency versions ([#85](https://github.com/IBM/networking-java-sdk/issues/85)) ([71ef2fe](https://github.com/IBM/networking-java-sdk/commit/71ef2fec3ffdee9f8f04b4a863ccf32dc2e2df06))

# [0.35.0](https://github.com/IBM/networking-java-sdk/compare/0.34.0...0.35.0) (2023-11-03)


### Features

* Updating the list of reserved ASN numbers ([#84](https://github.com/IBM/networking-java-sdk/issues/84)) ([3fa1ae5](https://github.com/IBM/networking-java-sdk/commit/3fa1ae511a76992fe3b4f56671e4bd0ae8647096))

# [0.34.0](https://github.com/IBM/networking-java-sdk/compare/0.33.0...0.34.0) (2023-09-12)


### Features

* updating .secrets.baseline to suppress [secure] positives ([#83](https://github.com/IBM/networking-java-sdk/issues/83)) ([9dc9b5e](https://github.com/IBM/networking-java-sdk/commit/9dc9b5e680664a8580d010ebc1613931403c940b))

# [0.33.0](https://github.com/IBM/networking-java-sdk/compare/0.32.1...0.33.0) (2023-07-06)


### Features

* direct link route report updates ([#76](https://github.com/IBM/networking-java-sdk/issues/76)) ([4631f20](https://github.com/IBM/networking-java-sdk/commit/4631f20bfe962d6f2a03a8996132de2963b2499f))

## [0.32.1](https://github.com/IBM/networking-java-sdk/compare/0.32.0...0.32.1) (2023-05-24)


### Bug Fixes

* fixing dependnecies and addressing vulnerabilities ([#77](https://github.com/IBM/networking-java-sdk/issues/77)) ([e6e32ad](https://github.com/IBM/networking-java-sdk/commit/e6e32ad5219eaa19813aad99d6d40b364246f7c9))

# [0.32.0](https://github.com/IBM/networking-java-sdk/compare/0.31.1...0.32.0) (2023-03-28)


### Features

* added BGP Route Filtering ([431a780](https://github.com/IBM/networking-java-sdk/commit/431a7809d94c48039f6f404558b37e861c4be961))
* added BGP Route Filtering ([3f407e3](https://github.com/IBM/networking-java-sdk/commit/3f407e3be9a79b8a35ad223548e1c064da43d2af))
* added BGP Route Filtering ([c033c90](https://github.com/IBM/networking-java-sdk/commit/c033c903a70b66e1deba5f7e0b04ac8665787f3e))
* added BGP Route Filtering ([fed5965](https://github.com/IBM/networking-java-sdk/commit/fed5965113ffe0dab5b9ed367ad0589af4e6ba3e))
* added BGP Route Filtering ([0bd8c79](https://github.com/IBM/networking-java-sdk/commit/0bd8c7957e10a2ea3e7f29b476fa0fc2da1c0af0))
* added BGP Route Filtering ([f458aa8](https://github.com/IBM/networking-java-sdk/commit/f458aa88296d82ed387d8971d4dfd692d1a95f0c))

## [0.31.1](https://github.com/IBM/networking-java-sdk/compare/0.31.0...0.31.1) (2022-12-13)


### Bug Fixes

* updating a dependency version number ([#66](https://github.com/IBM/networking-java-sdk/issues/66)) ([8ef6df3](https://github.com/IBM/networking-java-sdk/commit/8ef6df3e0815bb264d4dbe88468a24189a8e21c4))

# [0.31.0](https://github.com/IBM/networking-java-sdk/compare/0.30.0...0.31.0) (2022-11-30)


### Features

* adding unbound GRE related changes ([#60](https://github.com/IBM/networking-java-sdk/issues/60)) ([f4f82fb](https://github.com/IBM/networking-java-sdk/commit/f4f82fbc1ed34dd798a2a515d1dad6b5f317c7b8))

# [0.30.0](https://github.com/IBM/networking-java-sdk/compare/0.29.0...0.30.0) (2022-11-18)


### Features

* added AS-Prepends ([19779f4](https://github.com/IBM/networking-java-sdk/commit/19779f4ed9820ec9e9cc97e9a32d283e550d0c93))
* **AS-Prepends:** added AS-Prepends ([3e6dd38](https://github.com/IBM/networking-java-sdk/commit/3e6dd388e61c60486a7cc2ac4ce9c642af489125))
* **AS-Prepends:** added AS-Prepends latest ([a68c75d](https://github.com/IBM/networking-java-sdk/commit/a68c75d34e5e0a0a1fe7890c28ec68ccc1b8bd44))

# [0.29.0](https://github.com/IBM/networking-java-sdk/compare/0.28.0...0.29.0) (2022-09-23)


### Features

* AS Prepend and Route Report support for Direct Link ([#59](https://github.com/IBM/networking-java-sdk/issues/59)) ([d9febc8](https://github.com/IBM/networking-java-sdk/commit/d9febc8d635f67c193bb6d18c5cf297c31f3f935))

# [0.28.0](https://github.com/IBM/networking-java-sdk/compare/0.27.0...0.28.0) (2022-03-26)


### Features

* Added Prefix-Filters API functionality with Integration Tests to Transit JAVA-SDK. ([#57](https://github.com/IBM/networking-java-sdk/issues/57)) ([edcd68e](https://github.com/IBM/networking-java-sdk/commit/edcd68e2610088c641153e8e5c03dc72261ed7a2))

# [0.27.0](https://github.com/IBM/networking-java-sdk/compare/0.26.0...0.27.0) (2022-02-04)


### Features

* allow the DirectLink provider to provide/edit the VLAN while creating/updating the Provider GWs ([#56](https://github.com/IBM/networking-java-sdk/issues/56)) ([bd9fd9f](https://github.com/IBM/networking-java-sdk/commit/bd9fd9f95d05935acf23f6a4f93d65fb86a2159c))

# [0.26.0](https://github.com/IBM/networking-java-sdk/compare/0.25.0...0.26.0) (2022-01-13)


### Features

* **Alert-policies:** added alert-policies ([bb15391](https://github.com/IBM/networking-java-sdk/commit/bb15391ea4471a225375865a05be226cce3bfbda))

# [0.25.0](https://github.com/IBM/networking-java-sdk/compare/0.24.1...0.25.0) (2022-01-11)


### Features

* **Webhooks:** Added Webhooks ([24ac713](https://github.com/IBM/networking-java-sdk/commit/24ac713bf94bdb6c7facbd0ee8546514b54ab354))

## [0.24.1](https://github.com/IBM/networking-java-sdk/compare/0.24.0...0.24.1) (2021-11-22)


### Bug Fixes

* Updated Java SDK per latest updates in sdk-core templates. ([8581feb](https://github.com/IBM/networking-java-sdk/commit/8581feb4d581a146ff4db3f5ef119ce94dfbffea))

# [0.24.0](https://github.com/IBM/networking-java-sdk/compare/0.23.0...0.24.0) (2021-11-18)


### Features

* **firewallrules:** Added firewallrules ([d1752e3](https://github.com/IBM/networking-java-sdk/commit/d1752e341a2b0cca3a51c84320459eedf9c26bee))

# [0.23.0](https://github.com/IBM/networking-java-sdk/compare/0.22.3...0.23.0) (2021-11-15)


### Features

* Added Gateway Route Reports Integration tests for JAVA-SDK. ([f2706bd](https://github.com/IBM/networking-java-sdk/commit/f2706bd5461418d233f4dadfae1b94fedd67db45))

## [0.22.3](https://github.com/IBM/networking-java-sdk/compare/0.22.2...0.22.3) (2021-10-13)


### Bug Fixes

* add --batch flag to signing key import ([#43](https://github.com/IBM/networking-java-sdk/issues/43)) ([4a082b4](https://github.com/IBM/networking-java-sdk/commit/4a082b4ca801747c5655ecd846494af73416b0cb))
* fix the Directlink test cases for connect provider to skip the Equinix provider ([ee231a5](https://github.com/IBM/networking-java-sdk/commit/ee231a5f7d1911034ab10e7955016c2dcf320713))

## [0.22.2](https://github.com/IBM/networking-java-sdk/compare/0.22.1...0.22.2) (2021-10-13)


### Bug Fixes

* add --batch flag to signing key import ([#43](https://github.com/IBM/networking-java-sdk/issues/43)) ([324652d](https://github.com/IBM/networking-java-sdk/commit/324652d7923e60815288339a7f2d65a9f9a2b7b3))

## [0.22.1](https://github.com/IBM/networking-java-sdk/compare/0.22.0...0.22.1) (2021-10-13)


### Bug Fixes

* recreate package signing key ([#42](https://github.com/IBM/networking-java-sdk/issues/42)) ([94a9975](https://github.com/IBM/networking-java-sdk/commit/94a997529a5f22de167a83be2e4eb3b0c3212b2c))

# [0.22.0](https://github.com/IBM/networking-java-sdk/compare/0.21.3...0.22.0) (2021-10-06)


### Features

* **DirectLink:** add the changes to update the BGP parameters - IP and ASN. Also add changes to enable/update BFD ([a9c3e06](https://github.com/IBM/networking-java-sdk/commit/a9c3e065009a5494c422a6456f5b63120a42c735))
* **filters:** added filters ([e0be7a0](https://github.com/IBM/networking-java-sdk/commit/e0be7a01f2dc528c1797d2debb312897a55d721b))
* **http3:** added http3 setting ([4e4bfe9](https://github.com/IBM/networking-java-sdk/commit/4e4bfe9475c8e277afd6a72d4be867fd40896884))

## [0.21.3](https://github.com/IBM/networking-java-sdk/compare/0.21.2...0.21.3) (2021-09-02)


### Bug Fixes

* update package signing key ([#37](https://github.com/IBM/networking-java-sdk/issues/37)) ([0a78b03](https://github.com/IBM/networking-java-sdk/commit/0a78b0308d1014f17f6c9da7578790e77bff4264))

## [0.21.2](https://github.com/IBM/networking-java-sdk/compare/0.21.1...0.21.2) (2021-09-02)


### Bug Fixes

* Increase nexus-staging timeout ([#36](https://github.com/IBM/networking-java-sdk/issues/36)) ([99ec9aa](https://github.com/IBM/networking-java-sdk/commit/99ec9aa6828bfd663e17fa82dd09b38b957fff5a))

## [0.21.1](https://github.com/IBM/networking-java-sdk/compare/0.21.0...0.21.1) (2021-09-01)


### Bug Fixes

* publish coverage reports ([#34](https://github.com/IBM/networking-java-sdk/issues/34)) ([60247ae](https://github.com/IBM/networking-java-sdk/commit/60247ae22582fba746b8425d00bf9c2bd0069cd1))

# [0.21.0](https://github.com/IBM/networking-java-sdk/compare/0.20.0...0.21.0) (2021-08-31)


### Features

* **DirectLink:** implement the DLaaS changes for Direct link gateway ([cae57e1](https://github.com/IBM/networking-java-sdk/commit/cae57e113bd26488b28a2961ee558e0bf6b3f84d))

# [0.20.0](https://github.com/IBM/networking-java-sdk/compare/0.19.0...0.20.0) (2021-08-30)


### Features

* Support for directlink type tgw connections ([#32](https://github.com/IBM/networking-java-sdk/issues/32)) ([aaeef13](https://github.com/IBM/networking-java-sdk/commit/aaeef132f3c87455276e2abdf908d98fc9e6a14e))

# [0.19.0](https://github.com/IBM/networking-java-sdk/compare/0.18.0...0.19.0) (2021-08-06)


### Features

* **customresolver:** resolver, location, fw rules ([b235047](https://github.com/IBM/networking-java-sdk/commit/b23504774fe2982b340e01b277fe8b4725910ef4))

# [0.18.0](https://github.com/IBM/networking-java-sdk/compare/0.17.0...0.18.0) (2021-06-25)


### Features

* **DirectLink:** implement BGP MD5 changes ([244b32c](https://github.com/IBM/networking-java-sdk/commit/244b32c5e1c30de2c3173d42624acfc724688bd0))

# [0.17.0](https://github.com/IBM/networking-java-sdk/compare/0.16.0...0.17.0) (2021-06-17)


### Features

* GRE tunnel support for Transit Gateway ([#28](https://github.com/IBM/networking-java-sdk/issues/28)) ([b8c48b7](https://github.com/IBM/networking-java-sdk/commit/b8c48b7d5965f1a84167388b13ad38c9f24be1c1))

# [0.16.0](https://github.com/IBM/networking-java-sdk/compare/0.15.0...0.16.0) (2021-06-03)


### Features

* **DirectLiink:** add the authentication_key for BGP MD5 authentication ([cfa7cb6](https://github.com/IBM/networking-java-sdk/commit/cfa7cb6b1acc3cd4036fb574365a047bfa1c3b15))

# [0.15.0](https://github.com/IBM/networking-java-sdk/compare/0.14.0...0.15.0) (2021-04-28)


### Features

* added 100g changes for DL SDK ([4a65055](https://github.com/IBM/networking-java-sdk/commit/4a65055dbeb615f29f7808b235799770157135c9))

# [0.14.0](https://github.com/IBM/networking-java-sdk/compare/0.13.0...0.14.0) (2020-12-22)


### Features

* **private dns:** release commit, fix for pom.xml ([237946a](https://github.com/IBM/networking-java-sdk/commit/237946a2a7147c148abe07838ab3036ea3b8fd4c))
* **private dns:** release commit, fix for pom.xml ([8ce6b48](https://github.com/IBM/networking-java-sdk/commit/8ce6b4854c7e1cea579eb87e7f40cf7533096feb))

# [0.13.0](https://github.com/IBM/networking-java-sdk/compare/0.12.1...0.13.0) (2020-12-21)


### Features

* **private dns:** private dns java sdk release commit ([cb786cc](https://github.com/IBM/networking-java-sdk/commit/cb786cc9c844e5158ec49eb5142c547ec69a86b8))

## [0.12.1](https://github.com/IBM/networking-java-sdk/compare/0.12.0...0.12.1) (2020-11-17)


### Bug Fixes

* deprecated bgp_base_cidr in direct link service ([853b2f4](https://github.com/IBM/networking-java-sdk/commit/853b2f40b55475a71badbd052d49a69e0f51a14c))

# [0.12.0](https://github.com/IBM/networking-java-sdk/compare/0.11.0...0.12.0) (2020-11-12)


### Features

* CIS Page rule api ([b99e363](https://github.com/IBM/networking-java-sdk/commit/b99e363a45579a31c728ec7f2a3afe8c9f26bf27))

# [0.11.0](https://github.com/IBM/networking-java-sdk/compare/0.10.1...0.11.0) (2020-10-30)


### Features

* added the support for macsec enabled gateways for direct link ([5687e3f](https://github.com/IBM/networking-java-sdk/commit/5687e3f4691e7d806fb83b99f4ca56d36545437d))

## [0.10.1](https://github.com/IBM/networking-java-sdk/compare/0.10.0...0.10.1) (2020-10-15)


### Bug Fixes

* dummy commit for fixing build issue in merge 0.10.0 ([825345c](https://github.com/IBM/networking-java-sdk/commit/825345cdea678034af80ab7601a70919581c1d4c))

# [0.10.0](https://github.com/IBM/networking-java-sdk/compare/0.9.0...0.10.0) (2020-10-13)


### Features

* **cloud internet services:** add range applications to project ([6f2a174](https://github.com/IBM/networking-java-sdk/commit/6f2a174d74f285bf6672c3c53bef552b45489a17))

# [0.9.0](https://github.com/IBM/networking-java-sdk/compare/0.8.0...0.9.0) (2020-10-07)


### Features

* **cloud internet services:** add cloud internet services first version 24/26 services to project ([880d519](https://github.com/IBM/networking-java-sdk/commit/880d519374c820895641014576e67c34fb336ff1))

# [0.8.0](https://github.com/IBM/networking-java-sdk/compare/0.7.0...0.8.0) (2020-09-19)


### Features

* added support for provider apis for direct link ([aebfcb2](https://github.com/IBM/networking-java-sdk/commit/aebfcb233bd2c5f514481644745fdbad6589029c))

# [0.7.0](https://github.com/IBM/networking-java-sdk/compare/0.6.0...0.7.0) (2020-07-31)


### Features

* **direct-link:** Renamed direct-link-apis to direct-link ([9cfa390](https://github.com/IBM/networking-java-sdk/commit/9cfa39067cf6279aed95e0954209ab301103e21d))

# [0.6.0](https://github.com/IBM/networking-java-sdk/compare/0.5.2...0.6.0) (2020-07-31)


### Features

* Transit cross account ([bf690be](https://github.com/IBM/networking-java-sdk/commit/bf690be96e60040f0b439aad14b7e584ae3a78a4))
* Transit cross account ([5941962](https://github.com/IBM/networking-java-sdk/commit/59419623408dcd41b68eac26be51bce30c43cf63))

## [0.5.2](https://github.com/IBM/networking-java-sdk/compare/0.5.1...0.5.2) (2020-07-16)


### Bug Fixes

* **build:** updated pom.xml ([9a37966](https://github.com/IBM/networking-java-sdk/commit/9a37966d61a5d3e4597c27b8829d7aca573dc089))
* **build:** updated pom.xml ([4cb8330](https://github.com/IBM/networking-java-sdk/commit/4cb83308651f66af99359b28c2412affdc2a4ab0))

## [0.5.1](https://github.com/IBM/networking-java-sdk/compare/0.5.0...0.5.1) (2020-07-16)


### Bug Fixes

* **sync:** updated pom.xml ([061ebf8](https://github.com/IBM/networking-java-sdk/commit/061ebf8814042145842d7fb313e0e027fc84131e))

# [0.5.0](https://github.com/IBM/networking-java-sdk/compare/0.4.0...0.5.0) (2020-07-16)


### Features

* **build:** updated pom.xml for syncing bintray and mvn central ([2cb783e](https://github.com/IBM/networking-java-sdk/commit/2cb783e84ae6cf25d118baeb7c3efc3cd66329de))

# [0.4.0](https://github.com/IBM/networking-java-sdk/compare/0.3.0...0.4.0) (2020-07-16)


### Features

* **build:** updated pom.xml for syncing bintray and mvn central ([bd7e511](https://github.com/IBM/networking-java-sdk/commit/bd7e511b7c6b4e5b09954f41421802aac4b5b972))

# [0.3.0](https://github.com/IBM/networking-java-sdk/compare/0.2.0...0.3.0) (2020-07-16)


### Features

* **build:** added right names for networking package ([2bf2964](https://github.com/IBM/networking-java-sdk/commit/2bf29643eeb785031d001d0f6aebbaf5f438625c))

# [0.2.0](https://github.com/IBM/networking-java-sdk/compare/0.1.0...0.2.0) (2020-07-15)


### Features

* **build:** code to sync bintray and maven central repo ([a9e3e3a](https://github.com/IBM/networking-java-sdk/commit/a9e3e3a7b254741dfa8df048baf0a8fa449d37dd))

# [0.1.0](https://github.com/IBM/networking-java-sdk/compare/v0.0.1...0.1.0) (2020-07-14)


### Features

* **build:** added deployment steps ([a9f6a11](https://github.com/IBM/networking-java-sdk/commit/a9f6a118806a31dc38a14f8730b25794fad88b94))
* **build:** added deployment steps for javadoc and bintray sync ([e291719](https://github.com/IBM/networking-java-sdk/commit/e291719cf11bc01c163a244d71b12878b1841650))
