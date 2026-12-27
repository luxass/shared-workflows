# Changelog

## [0.19.0](https://github.com/luxass/shared-workflows/compare/v0.18.0...v0.19.0) (2026-12-27)


### Features

* **test:** run runner and Node.js matrices with one result check ([#98](https://github.com/luxass/shared-workflows/issues/98)) ([720432c](https://github.com/luxass/shared-workflows/commit/720432c53597a04da22ec29164576ab9d79b86b5))

## [0.18.0](https://github.com/luxass/shared-workflows/compare/v0.17.1...v0.18.0) (2026-12-20)


### Features

* **test-build-tools:** add build, test, and typecheck toggles ([#99](https://github.com/luxass/shared-workflows/issues/99)) ([aac9215](https://github.com/luxass/shared-workflows/commit/aac92157ee3674bda5be2896295b421e9488aae6))


### Miscellaneous Chores

* **deps:** update actions/setup to actions/setup/v0.1.7 ([#102](https://github.com/luxass/shared-workflows/issues/102)) ([0cc0053](https://github.com/luxass/shared-workflows/commit/0cc00539b7d49ac5a396021e6bac7cd71087bb86))
* **deps:** update github actions ([#97](https://github.com/luxass/shared-workflows/issues/97)) ([f23578a](https://github.com/luxass/shared-workflows/commit/f23578a71fee9c3c47610f236810782fdc4264af))
* **main:** release actions/setup 0.1.7 ([#101](https://github.com/luxass/shared-workflows/issues/101)) ([3dbad4e](https://github.com/luxass/shared-workflows/commit/3dbad4e66fe17f858e60d4b8d75b1c5404248af1))

## [0.17.1](https://github.com/luxass/shared-workflows/compare/v0.17.0...v0.17.1) (2026-11-24)


### Bug Fixes

* **release:** create GitHub releases through the REST API ([#95](https://github.com/luxass/shared-workflows/issues/95)) ([6a15b72](https://github.com/luxass/shared-workflows/commit/6a15b72a49328f3d0acb5be8d17b17869b55fc0e))

## [0.17.0](https://github.com/luxass/shared-workflows/compare/v0.16.0...v0.17.0) (2026-11-24)


### Features

* **release:** add stage, verify, and release actions for staged npm releases ([#92](https://github.com/luxass/shared-workflows/issues/92)) ([79f5280](https://github.com/luxass/shared-workflows/commit/79f52801c11a2134a9efc8257e42ce4b96498fa7))
* **release:** add staged npm publishing for pnpm workspaces ([#91](https://github.com/luxass/shared-workflows/issues/91)) ([c2021ef](https://github.com/luxass/shared-workflows/commit/c2021ef8c5d485b7106670010b8897cf83f3cc1d))


### Miscellaneous Chores

* **deps:** update github/codeql-action action to v4.39.4 ([#86](https://github.com/luxass/shared-workflows/issues/86)) ([757445f](https://github.com/luxass/shared-workflows/commit/757445fcfe8f6e98224a9bc6d9ec05617f3bbf86))

## [0.16.0](https://github.com/luxass/shared-workflows/compare/v0.15.0...v0.16.0) (2026-11-21)


### Features

* **release:** add staged npm publishing workflow ([#85](https://github.com/luxass/shared-workflows/issues/85)) ([37837c4](https://github.com/luxass/shared-workflows/commit/37837c4f2d14ce69a0ffac1198d7e06a8216db27))
* **release:** generate staged release notes with a local action ([#87](https://github.com/luxass/shared-workflows/issues/87)) ([55edc70](https://github.com/luxass/shared-workflows/commit/55edc7066608909da714b21bb0d62f6e73f2b0ef))


### Bug Fixes

* **release:** log npm verification progress ([#90](https://github.com/luxass/shared-workflows/issues/90)) ([9378652](https://github.com/luxass/shared-workflows/commit/9378652d76deed6101947698874c8739949859a1))

## [0.15.0](https://github.com/luxass/shared-workflows/compare/v0.14.0...v0.15.0) (2026-11-19)


### Features

* **security:** install zizmor from verified release binaries ([#80](https://github.com/luxass/shared-workflows/issues/80)) ([45770c2](https://github.com/luxass/shared-workflows/commit/45770c24f5c67369ff1a41f326dac64deb44affd))


### Miscellaneous Chores

* **deps:** update actions/setup to actions/setup/v0.1.6 ([#84](https://github.com/luxass/shared-workflows/issues/84)) ([a23267d](https://github.com/luxass/shared-workflows/commit/a23267d675c90dec5f13525842377964bc87bfce))
* **deps:** update github actions ([#82](https://github.com/luxass/shared-workflows/issues/82)) ([85e7167](https://github.com/luxass/shared-workflows/commit/85e71672a6495f991438ae808832dccffc47f27f))
* **main:** release actions/setup 0.1.6 ([#83](https://github.com/luxass/shared-workflows/issues/83)) ([8e84402](https://github.com/luxass/shared-workflows/commit/8e84402c426badbcb2e7db5a88fd69eb41b5313f))

## [0.14.0](https://github.com/luxass/shared-workflows/compare/v0.13.0...v0.14.0) (2026-09-27)


### Features

* add tailscale workflow ([#78](https://github.com/luxass/shared-workflows/issues/78)) ([657f5c4](https://github.com/luxass/shared-workflows/commit/657f5c49882f9aca0479d3ac7a9decb76daab84d))


### Miscellaneous Chores

* **workflows:** use self-repository syntax for in-repo workflow calls ([#76](https://github.com/luxass/shared-workflows/issues/76)) ([34e3ba9](https://github.com/luxass/shared-workflows/commit/34e3ba96c028e4a155b7ffccc1bf52a9857163df))

## [0.13.0](https://github.com/luxass/shared-workflows/compare/v0.12.0...v0.13.0) (2026-09-20)


### Features

* **homebrew:** support optional formula and cask updates ([#74](https://github.com/luxass/shared-workflows/issues/74)) ([5b6f9c8](https://github.com/luxass/shared-workflows/commit/5b6f9c8b1ffcd9074d3cc6480dec2ab6c85372fa))

## [0.12.0](https://github.com/luxass/shared-workflows/compare/v0.11.2...v0.12.0) (2026-09-16)


### Features

* add support for custom runners in reusable workflows ([#72](https://github.com/luxass/shared-workflows/issues/72)) ([95e3884](https://github.com/luxass/shared-workflows/commit/95e3884b9f2ccf1ed35512fbe3607fb1252f477f))

## [0.11.2](https://github.com/luxass/shared-workflows/compare/v0.11.1...v0.11.2) (2026-09-12)


### Miscellaneous Chores

* **release:** remove npm update step ([#69](https://github.com/luxass/shared-workflows/issues/69)) ([cb34f2b](https://github.com/luxass/shared-workflows/commit/cb34f2bc43adafb65736235780bf8cbe44450848))
* **security:** suppress by-design zizmor findings, refresh workflow skill ([#71](https://github.com/luxass/shared-workflows/issues/71)) ([741a895](https://github.com/luxass/shared-workflows/commit/741a895e47cb3f9006234a7444f72354c31f8dd6))

## [0.11.1](https://github.com/luxass/shared-workflows/compare/v0.11.0...v0.11.1) (2026-09-12)


### Miscellaneous Chores

* **deps:** update actions/setup to actions/setup/v0.1.5 ([#67](https://github.com/luxass/shared-workflows/issues/67)) ([c62bb11](https://github.com/luxass/shared-workflows/commit/c62bb11502877fd4088ed77c6b6fe32bf7d56f41))
* **deps:** update third-party actions to latest majors ([#63](https://github.com/luxass/shared-workflows/issues/63)) ([2548502](https://github.com/luxass/shared-workflows/commit/2548502784ee73561962c135b996d9e64a70dff8))
* **main:** release actions/setup 0.1.5 ([#64](https://github.com/luxass/shared-workflows/issues/64)) ([3a2dc4e](https://github.com/luxass/shared-workflows/commit/3a2dc4e52b786682a0f0fba65eca46b49b7b5c8b))
* update pnpm ([#66](https://github.com/luxass/shared-workflows/issues/66)) ([2d7c308](https://github.com/luxass/shared-workflows/commit/2d7c308e80379f4a4b87f5c1c47abaf7abaa9613))

## [0.11.0](https://github.com/luxass/shared-workflows/compare/v0.10.0...v0.11.0) (2026-06-14)


### Features

* **test:** add pre and post test scripts ([#60](https://github.com/luxass/shared-workflows/issues/60)) ([aa0cc75](https://github.com/luxass/shared-workflows/commit/aa0cc752ed69ffb5b8bbe4085e5cede0f15259d5))

## [0.10.0](https://github.com/luxass/shared-workflows/compare/v0.9.0...v0.10.0) (2026-06-13)


### Features

* add run pnpm action ([#48](https://github.com/luxass/shared-workflows/issues/48)) ([b735646](https://github.com/luxass/shared-workflows/commit/b735646b0a4a26710ba55662e060fc6c45560ed8))
* add test build tools workflow ([#46](https://github.com/luxass/shared-workflows/issues/46)) ([74f8ae0](https://github.com/luxass/shared-workflows/commit/74f8ae035a509aba14e508d40e0dd080ca0809f6))


### Bug Fixes

* clarify action pnpm argument handling ([#53](https://github.com/luxass/shared-workflows/issues/53)) ([f836e24](https://github.com/luxass/shared-workflows/commit/f836e24e26001e79ba6faa8200421c0f9b2c10bb))
* run pnpm arguments through action ([#50](https://github.com/luxass/shared-workflows/issues/50)) ([34943c7](https://github.com/luxass/shared-workflows/commit/34943c7ab1e7e76cd45782948abde4fa0f9c4745))


### Miscellaneous Chores

* **deps:** update actions/run-pnpm to actions/run-pnpm/v0.2.1 ([#57](https://github.com/luxass/shared-workflows/issues/57)) ([ab4cd55](https://github.com/luxass/shared-workflows/commit/ab4cd55c3c0cc5b031ec2601666f3d913284696e))
* **deps:** update actions/setup to actions/setup/v0.1.3 ([#56](https://github.com/luxass/shared-workflows/issues/56)) ([fd6478d](https://github.com/luxass/shared-workflows/commit/fd6478d67878f62b5a2a0da6122c10a42dbbb59a))
* **deps:** update actions/setup to actions/setup/v0.1.4 ([#59](https://github.com/luxass/shared-workflows/issues/59)) ([b32583c](https://github.com/luxass/shared-workflows/commit/b32583c39391b9aa2da30fcb4ecd82fb7331e2da))
* **main:** release actions/run-pnpm 0.2.0 ([#49](https://github.com/luxass/shared-workflows/issues/49)) ([1cc2542](https://github.com/luxass/shared-workflows/commit/1cc25427eeee2175bec68b20e327484274db6cca))
* **main:** release actions/run-pnpm 0.2.1 ([#54](https://github.com/luxass/shared-workflows/issues/54)) ([82c9e36](https://github.com/luxass/shared-workflows/commit/82c9e3625f7959ea6b3ddd2014a8a095a269e8f7))
* **main:** release actions/setup 0.1.2 ([#51](https://github.com/luxass/shared-workflows/issues/51)) ([3c589ec](https://github.com/luxass/shared-workflows/commit/3c589ec3ec8885781f89c8be98927640fab2d72f))
* **main:** release actions/setup 0.1.3 ([#55](https://github.com/luxass/shared-workflows/issues/55)) ([22f7911](https://github.com/luxass/shared-workflows/commit/22f7911933909a88a0b65c1b4811b5c4fbf83ecd))
* **main:** release actions/setup 0.1.4 ([#58](https://github.com/luxass/shared-workflows/issues/58)) ([2520d02](https://github.com/luxass/shared-workflows/commit/2520d029851a66658648ad5649ba3d328e8b2763))
* **update-action-refs:** add write permission for workflows ([#52](https://github.com/luxass/shared-workflows/issues/52)) ([261f83c](https://github.com/luxass/shared-workflows/commit/261f83cef5ff89a077c256bffac777995faffc84))

## [0.9.0](https://github.com/luxass/shared-workflows/compare/v0.8.3...v0.9.0) (2026-06-02)


### Features

* **npm:** add support for staged publishing with pnpm ([#44](https://github.com/luxass/shared-workflows/issues/44)) ([f070798](https://github.com/luxass/shared-workflows/commit/f070798a83cd6110b40bde90d41086c0170db453))

## [0.8.3](https://github.com/luxass/shared-workflows/compare/v0.8.2...v0.8.3) (2026-05-25)


### Miscellaneous Chores

* update docs & and fix homebrew-tap workflow ([#42](https://github.com/luxass/shared-workflows/issues/42)) ([70f18b4](https://github.com/luxass/shared-workflows/commit/70f18b48992699fdb4ff9b29e0f7578ca2369398))

## [0.8.2](https://github.com/luxass/shared-workflows/compare/v0.8.1...v0.8.2) (2026-05-24)


### Bug Fixes

* add --repo flag and configurable git identity for homebrew-tap ([#40](https://github.com/luxass/shared-workflows/issues/40)) ([c73809a](https://github.com/luxass/shared-workflows/commit/c73809a90c0486cec1af0afc1ec0a97c2d30b906))

## [0.8.1](https://github.com/luxass/shared-workflows/compare/v0.8.0...v0.8.1) (2026-05-24)


### Bug Fixes

* add --repo flag to gh release download ([#38](https://github.com/luxass/shared-workflows/issues/38)) ([83983ab](https://github.com/luxass/shared-workflows/commit/83983ab8d7faa882daad37476dfea9f8e90fa332))

## [0.8.0](https://github.com/luxass/shared-workflows/compare/v0.7.4...v0.8.0) (2026-05-24)


### Features

* improve homebrew-tap PR body and remove git config ([#36](https://github.com/luxass/shared-workflows/issues/36)) ([41d22d1](https://github.com/luxass/shared-workflows/commit/41d22d1c69bee61672c159075fc0f0e94fd3899b))

## [0.7.4](https://github.com/luxass/shared-workflows/compare/v0.7.3...v0.7.4) (2026-05-21)


### Bug Fixes

* require explicit targets input for homebrew tap workflow ([#35](https://github.com/luxass/shared-workflows/issues/35)) ([a38ecfc](https://github.com/luxass/shared-workflows/commit/a38ecfc3a03087a1b260f6cc5ac26261d33990f1))
* use formula-name for release asset lookup ([#33](https://github.com/luxass/shared-workflows/issues/33)) ([bdbe8f5](https://github.com/luxass/shared-workflows/commit/bdbe8f5902ce86dd85c0d3e68f8788c15cf6db5c))

## [0.7.3](https://github.com/luxass/shared-workflows/compare/v0.7.2...v0.7.3) (2026-05-20)


### Bug Fixes

* grant contents:write and pull-requests:write for tap repo ([#32](https://github.com/luxass/shared-workflows/issues/32)) ([b151895](https://github.com/luxass/shared-workflows/commit/b151895db9f99accdf64bd613208bd9ecfd11229))
* remove persist-credentials:false to allow git push in tap repo ([#30](https://github.com/luxass/shared-workflows/issues/30)) ([a8c7a9c](https://github.com/luxass/shared-workflows/commit/a8c7a9cba106c0d3c5c3267a17e7865a380c9779))

## [0.7.2](https://github.com/luxass/shared-workflows/compare/v0.7.1...v0.7.2) (2026-05-20)


### Bug Fixes

* add checkout step before downloading release assets ([#28](https://github.com/luxass/shared-workflows/issues/28)) ([d590985](https://github.com/luxass/shared-workflows/commit/d5909854b9cea593f64f8b5adc58e5b4cd81ef08))

## [0.7.1](https://github.com/luxass/shared-workflows/compare/v0.7.0...v0.7.1) (2026-05-20)


### Bug Fixes

* harden reusable homebrew tap auth and docs ([eeec003](https://github.com/luxass/shared-workflows/commit/eeec003984e8f397f5ab23e66a7859a4e2f982cd))
* move homebrew tap app-id to workflow secret ([7a09495](https://github.com/luxass/shared-workflows/commit/7a09495ec70b6b33fbe53e3266808691c21a5e27))


### Documentation

* switch homebrew tap app-id examples back to secrets ([a5e30da](https://github.com/luxass/shared-workflows/commit/a5e30da049a1d1398c297a8a7b141141f5a18a18))


### Miscellaneous Chores

* **release-please:** remove unnecessary permissions and files ([610ced5](https://github.com/luxass/shared-workflows/commit/610ced565494330526e02819d548ab63a243b74a))
* try fix ([506974b](https://github.com/luxass/shared-workflows/commit/506974ba15ec254363306f303951e08cbb7d1cbe))

## [0.7.0](https://github.com/luxass/shared-workflows/compare/v0.6.0...v0.7.0) (2026-05-19)


### Features

* add new-reusable-workflow skill and reusable-homebrew-tap workflow ([f19d8a3](https://github.com/luxass/shared-workflows/commit/f19d8a398f59ab5faf72fcbc8f7b293fb067d906))
* add reusable homebrew tap workflow and update release ci ([f87607f](https://github.com/luxass/shared-workflows/commit/f87607ffc6db7547bcd906aeb22ef9554c19677b))


### Bug Fixes

* simplify token resolution in homebrew tap workflow ([#24](https://github.com/luxass/shared-workflows/issues/24)) ([495fde4](https://github.com/luxass/shared-workflows/commit/495fde43965523341023e6a5bb21fd4e5e3d29ab))

## [0.6.0](https://github.com/luxass/shared-workflows/compare/v0.5.0...v0.6.0) (2026-04-26)


### Features

* add reusable ci post-build hook ([e76a171](https://github.com/luxass/shared-workflows/commit/e76a171313d6e89bb75ff678e5d0ce6ea6b91ec3))

## [0.5.0](https://github.com/luxass/shared-workflows/compare/v0.4.4...v0.5.0) (2026-04-26)


### Features

* fail ci security on findings by default ([6633a60](https://github.com/luxass/shared-workflows/commit/6633a60d04afc6245a63a2de303124ea0fed24a2))


### Documentation

* add reusable workflow guidance ([1cc9a4a](https://github.com/luxass/shared-workflows/commit/1cc9a4a0ed74b20fe5d883916d74916b0ab766af))
* consolidate agent workflow guidance ([cabcce9](https://github.com/luxass/shared-workflows/commit/cabcce94a80b945e7a51d3762765730faea4b6ab))


### Miscellaneous Chores

* update app-id to client-id in token generation ([0fabd97](https://github.com/luxass/shared-workflows/commit/0fabd979928c44320626b1129091efc613f1fce0))
* update workflow action references ([88900e4](https://github.com/luxass/shared-workflows/commit/88900e41b0beb827faea7cc9b87259d7782d4ca9))

## [0.4.4](https://github.com/luxass/shared-workflows/compare/v0.4.3...v0.4.4) (2026-04-20)


### Miscellaneous Chores

* **deps:** update actions/setup to actions/setup/v0.1.1 ([#19](https://github.com/luxass/shared-workflows/issues/19)) ([5c1953e](https://github.com/luxass/shared-workflows/commit/5c1953e84aafcb720be8b49d7d28b0d2d221ae44))

## [0.4.3](https://github.com/luxass/shared-workflows/compare/v0.4.2...v0.4.3) (2026-04-20)


### Miscellaneous Chores

* **deps:** update pnpm to v10.28.2 [security] ([#16](https://github.com/luxass/shared-workflows/issues/16)) ([1691671](https://github.com/luxass/shared-workflows/commit/169167140807f82c9419e5bfb1a10dfa37241683))
* **main:** release actions/setup 0.1.1 ([#18](https://github.com/luxass/shared-workflows/issues/18)) ([4e838e7](https://github.com/luxass/shared-workflows/commit/4e838e75ef8e2f2f71872efb5a84715866a14254))
* update actions ([547d064](https://github.com/luxass/shared-workflows/commit/547d064920f39983a29605158436c0a231551b7f))

## [0.4.2](https://github.com/luxass/shared-workflows/compare/v0.4.1...v0.4.2) (2026-04-03)


### Miscellaneous Chores

* **release-npm:** update default publish arguments to include --no-git-checks ([92b25a5](https://github.com/luxass/shared-workflows/commit/92b25a55ac03504c3e6fd013b4091a02f7298bd3))

## [0.4.1](https://github.com/luxass/shared-workflows/compare/v0.4.0...v0.4.1) (2026-04-03)


### Bug Fixes

* **release-npm:** correct recursive publish condition in workflow ([945f98f](https://github.com/luxass/shared-workflows/commit/945f98fefd79afc94588305d03ac94a11232cc90))

## [0.4.0](https://github.com/luxass/shared-workflows/compare/v0.3.4...v0.4.0) (2026-04-03)


### Features

* **release-npm:** add npm release workflow and update README ([a4c1c3f](https://github.com/luxass/shared-workflows/commit/a4c1c3f30fa4636a9a1ba1b3a42e08c946399161))

## [0.3.4](https://github.com/luxass/shared-workflows/compare/v0.3.3...v0.3.4) (2026-04-03)


### Miscellaneous Chores

* **ci-security:** update actions/cache to v5.0.4 ([0f774bf](https://github.com/luxass/shared-workflows/commit/0f774bf61614d8aaea51bc17f537fecffa0a7c4c))

## [0.3.3](https://github.com/luxass/shared-workflows/compare/v0.3.2...v0.3.3) (2026-04-03)


### Bug Fixes

* **ci-security:** improve JWT payload decoding in OIDC token ([5b2c23d](https://github.com/luxass/shared-workflows/commit/5b2c23d0cc79bf87055bee4c5b97ff5cc6d1a9dd))

## [0.3.2](https://github.com/luxass/shared-workflows/compare/v0.3.1...v0.3.2) (2026-04-02)


### Bug Fixes

* **ci-security:** update ci-security workflow and add default config ([7c64c54](https://github.com/luxass/shared-workflows/commit/7c64c543d5ff2f921205aa4e4b55f2de27362d58))

## [0.3.1](https://github.com/luxass/shared-workflows/compare/v0.3.0...v0.3.1) (2026-04-02)


### Bug Fixes

* disable uv cache in ci-security to prevent dependency glob warning ([5af66f3](https://github.com/luxass/shared-workflows/commit/5af66f3dbca886165d8ff58b539862358a1a5d34))

## [0.3.0](https://github.com/luxass/shared-workflows/compare/v0.2.0...v0.3.0) (2026-04-02)


### Features

* update action references and add contributing guide ([a2b2571](https://github.com/luxass/shared-workflows/commit/a2b2571a1cf79f3c8fd7d2c246773568b1285c21))


### Miscellaneous Chores

* **deps:** update actions/setup to actions/setup/v0.1.0 ([6466b6b](https://github.com/luxass/shared-workflows/commit/6466b6b77913c89bee17853431c1d1b30d256ec8))
* downgrade version to 0.0.0 and update config ([23da791](https://github.com/luxass/shared-workflows/commit/23da7910b245aa780e79649ab8cfe3a4b9a85587))
* **main:** release actions/setup 0.1.0 ([9c52a14](https://github.com/luxass/shared-workflows/commit/9c52a1434b194a9928e9f72b3e0642c941bc0a71))
* **main:** release shared-workflows-setup 0.1.0 ([d4a0ea0](https://github.com/luxass/shared-workflows/commit/d4a0ea00e5cfbdc30e2c2b08fc74632b2ab34f6f))
* **main:** release shared-workflows-setup 0.2.0 ([12a38d0](https://github.com/luxass/shared-workflows/commit/12a38d02228ef4661cbc9f851da7893d40a5f397))

## [0.2.0](https://github.com/luxass/shared-workflows/compare/v0.1.0...v0.2.0) (2026-04-02)


### Features

* add customizable test script to test workflow ([588da1f](https://github.com/luxass/shared-workflows/commit/588da1f262c1b90926de98ac3b660787d2182896))


### Miscellaneous Chores

* update installation method for zizmor ([6c6046a](https://github.com/luxass/shared-workflows/commit/6c6046a2a0472128762422fe42d33b25fad71279))

## 0.1.0 (2026-04-02)


### Features

* add action for Node.js setup and dependency installation ([81f6031](https://github.com/luxass/shared-workflows/commit/81f60310ab34a7522b2572a8637084ef24da4b93))
* add initial GitHub Actions workflows and configuration ([95cca55](https://github.com/luxass/shared-workflows/commit/95cca557595373b168571b7e34476dda902844e0))
* **ci:** add customizable scripts for build, lint, fmt, and typecheck steps ([14cd9e8](https://github.com/luxass/shared-workflows/commit/14cd9e8335cd661a7f0aaab688d7b36c91801553))


### Miscellaneous Chores

* add CODEOWNERS, FUNDING, and LICENSE files ([d150c9d](https://github.com/luxass/shared-workflows/commit/d150c9dbc1bee5c92f4a67717e9b3298cf0f9c19))
* fix release-please ([fcbcaa3](https://github.com/luxass/shared-workflows/commit/fcbcaa3333b4b3b5f7e0c57493829af35f131c4b))
* fix release-please ([a8a7c42](https://github.com/luxass/shared-workflows/commit/a8a7c42b72d750cdc0c510eb5020761ff46e008a))
* fix release-please ([09f2a8e](https://github.com/luxass/shared-workflows/commit/09f2a8eae7023d603595bd99e6b0e6f7c45bd7ca))
* **main:** release shared-workflows 0.1.0 ([1af0856](https://github.com/luxass/shared-workflows/commit/1af08568098ed0d1a82d7f68fd1c63bf1bcd93cf))

## 0.1.0 (2026-04-02)


### Features

* add action for Node.js setup and dependency installation ([81f6031](https://github.com/luxass/shared-workflows/commit/81f60310ab34a7522b2572a8637084ef24da4b93))
* add initial GitHub Actions workflows and configuration ([95cca55](https://github.com/luxass/shared-workflows/commit/95cca557595373b168571b7e34476dda902844e0))
* **ci:** add customizable scripts for build, lint, fmt, and typecheck steps ([14cd9e8](https://github.com/luxass/shared-workflows/commit/14cd9e8335cd661a7f0aaab688d7b36c91801553))


### Miscellaneous Chores

* add CODEOWNERS, FUNDING, and LICENSE files ([d150c9d](https://github.com/luxass/shared-workflows/commit/d150c9dbc1bee5c92f4a67717e9b3298cf0f9c19))
* fix release-please ([a8a7c42](https://github.com/luxass/shared-workflows/commit/a8a7c42b72d750cdc0c510eb5020761ff46e008a))
* fix release-please ([09f2a8e](https://github.com/luxass/shared-workflows/commit/09f2a8eae7023d603595bd99e6b0e6f7c45bd7ca))
