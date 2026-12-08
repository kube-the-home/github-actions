# Changelog

## [1.6.8](https://github.com/kube-the-home/github-actions/compare/v1.6.7...v1.6.8) (2026-12-08)


### Bug Fixes

* adding go vet workflow ([b0f8e4d](https://github.com/kube-the-home/github-actions/commit/b0f8e4d6bab41bcc0e8b6a307852e13bd1436db5))
* **deps:** update actions/setup-node action to v7.2.0 ([5bb7180](https://github.com/kube-the-home/github-actions/commit/5bb7180db5b700faf7f8b900ec2db68cd09156df))
* **deps:** update zizmorcore/zizmor-action action to v0.9.2 ([b866f8c](https://github.com/kube-the-home/github-actions/commit/b866f8c168cb2f1dbcd699bea5571131f03ded49))

## [1.6.7](https://github.com/kube-the-home/github-actions/compare/v1.6.6...v1.6.7) (2026-11-24)


### Bug Fixes

* **automerge-approved:** request explicit GitHub App token permissions ([e968a55](https://github.com/kube-the-home/github-actions/commit/e968a55b0982d3af6f95405990fe5a3c7de8a260))
* **automerge-patch-release:** restrict default token permissions ([dae495c](https://github.com/kube-the-home/github-actions/commit/dae495c32c46dc0e9838c89b7e1f384dbff1efab))
* **deps:** update actions/create-github-app-token action to v3.4.0 ([e2acbc2](https://github.com/kube-the-home/github-actions/commit/e2acbc2a4f2543692604f426c61bd368cde10ea8))
* **deps:** update zizmorcore/zizmor-action action to v0.9.0 ([5c9469b](https://github.com/kube-the-home/github-actions/commit/5c9469b076e4778fc9d8c87b44ca17b21d8887be))
* **docker-build:** do not persist checkout credentials ([ac9397b](https://github.com/kube-the-home/github-actions/commit/ac9397ba1b0493edde02269a7b3854b73a2ef3ea))
* **dotnet-build-test:** avoid template injection and credential persistence ([f90221a](https://github.com/kube-the-home/github-actions/commit/f90221ab3ff23828fee9f66fb999f01ba70627e3))
* **dotnet-nuget-release:** do not persist checkout credentials ([92a27d6](https://github.com/kube-the-home/github-actions/commit/92a27d641d934df21b789ac20a458bf6b26cde24))
* **dotnet-nuget-release:** switch to NuGet trusted publishing ([dc448b0](https://github.com/kube-the-home/github-actions/commit/dc448b0e6a3319a1ea81c08841fa95338ad80628))
* **git-conventions:** do not persist checkout credentials ([dfdcabf](https://github.com/kube-the-home/github-actions/commit/dfdcabf371b327e99b80782e2b0bd1f926f8c8c0))
* **gitops-linter:** do not persist checkout credentials ([1f9e1a6](https://github.com/kube-the-home/github-actions/commit/1f9e1a6693e4986d863e416c6ab6dbfb8fea65cd))
* **golang-build:** do not persist checkout credentials ([44c593e](https://github.com/kube-the-home/github-actions/commit/44c593e1c16b3fab6d5767df78786851e37f4876))
* **golang-lint:** do not persist checkout credentials ([511037b](https://github.com/kube-the-home/github-actions/commit/511037b5d9228ee1ec21cca49ee7e88296dd7bf6))
* **golang-test:** do not persist checkout credentials ([f186d0b](https://github.com/kube-the-home/github-actions/commit/f186d0b3fdbcff0ac0867ad79454b660ecb776ac))
* **helm-lint:** avoid template injection and credential persistence ([e383cc1](https://github.com/kube-the-home/github-actions/commit/e383cc1d5b27bdd8ae841b6415ae2a0f987652ec))
* **helm-release:** harden token usage and avoid template injection ([72304e2](https://github.com/kube-the-home/github-actions/commit/72304e2ca2ed03a59b46e5bd1540d10bdbbad592))
* **helm-template:** avoid template injection and credential persistence ([a6e032c](https://github.com/kube-the-home/github-actions/commit/a6e032cb31b889dd8b890dcb6c41590c849975fc))
* **mkdocs:** do not persist checkout credentials ([a78f280](https://github.com/kube-the-home/github-actions/commit/a78f28019095da8dfa86b9cc9710c533ecead3a4))
* **semantic-release:** scope app token and do not persist credentials ([6bffb54](https://github.com/kube-the-home/github-actions/commit/6bffb54fff785f3e3040ce3b892c4a4237e0d07c))
* **yamllint:** do not persist checkout credentials ([66ce9f7](https://github.com/kube-the-home/github-actions/commit/66ce9f722a2705e6ab8afcca7457a77e88baa74a))

## [1.6.6](https://github.com/kube-the-home/github-actions/compare/v1.6.5...v1.6.6) (2026-11-17)


### Bug Fixes

* **deps:** update actions/setup-go action to v7.1.0 ([2cffe2c](https://github.com/kube-the-home/github-actions/commit/2cffe2ceae8ce85ed8b634aeb272054529b3e51f))

## [1.6.5](https://github.com/kube-the-home/github-actions/compare/v1.6.4...v1.6.5) (2026-11-12)


### Bug Fixes

* **deps:** update azure/setup-helm action to v5.1.0 ([b57c04d](https://github.com/kube-the-home/github-actions/commit/b57c04d1d2cfd81d073ecbcd7680cc7ecd57a6cd))
* **deps:** update lukashankeln/glint action to v0.3.3 ([7787ab3](https://github.com/kube-the-home/github-actions/commit/7787ab3c2710c5f59de35f8f826d0c97fd3bef93))

## [1.6.4](https://github.com/kube-the-home/github-actions/compare/v1.6.3...v1.6.4) (2026-11-08)


### Bug Fixes

* cChange default runner to 'ubuntu-latest' for auto-merge ([0f6bf5b](https://github.com/kube-the-home/github-actions/commit/0f6bf5b09d792a61e2f57ee5d9a120d7b56bd062))
* **deps:** update docker/login-action action to v4.8.0 ([da29aa7](https://github.com/kube-the-home/github-actions/commit/da29aa7f4519595d8eb740519985b30cc688fb8d))
* **deps:** update lukashankeln/glint action to v0.3.1 ([60a2e90](https://github.com/kube-the-home/github-actions/commit/60a2e900f6a949e849823d28d9024a4c3410c594))
* **deps:** update lukashankeln/glint action to v0.3.2 ([e395c73](https://github.com/kube-the-home/github-actions/commit/e395c731370758de072ae7c86fbb53d9a43ded7a))
* move github actions to weekly release cycle ([d903a86](https://github.com/kube-the-home/github-actions/commit/d903a86cd80080f569ce39752f83f5b1772b2e08))

## [1.6.3](https://github.com/kube-the-home/github-actions/compare/v1.6.2...v1.6.3) (2026-11-03)


### Bug Fixes

* **deps:** update helm/chart-releaser-action action to v1.9.0 ([5958183](https://github.com/kube-the-home/github-actions/commit/59581839df82867153faabb99b90ff62ada4c1f2))

## [1.6.2](https://github.com/kube-the-home/github-actions/compare/v1.6.1...v1.6.2) (2026-11-03)


### Bug Fixes

* **deps:** update zizmorcore/zizmor-action action to v0.8.1 ([d4e5d73](https://github.com/kube-the-home/github-actions/commit/d4e5d7324aed40335f7c9313cd8f11d0dbc631ff))

## [1.6.1](https://github.com/kube-the-home/github-actions/compare/v1.6.0...v1.6.1) (2026-11-03)


### Bug Fixes

* **deps:** update actions/setup-dotnet action to v6.1.0 ([31cd91d](https://github.com/kube-the-home/github-actions/commit/31cd91d2d96abed1c838f06a5f77812f011c73e1))

## [1.6.0](https://github.com/kube-the-home/github-actions/compare/v1.5.6...v1.6.0) (2026-10-31)


### Features

* switch to own implementation for git conventional commits ([489d85e](https://github.com/kube-the-home/github-actions/commit/489d85ef058f3c2e014fa02f593efae9b5db7a3a))

## [1.5.6](https://github.com/kube-the-home/github-actions/compare/v1.5.5...v1.5.6) (2026-10-31)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8.1.4 ([3b5ef2e](https://github.com/kube-the-home/github-actions/commit/3b5ef2eb85f57da9c326db7bf19c7638458988af))

## [1.5.5](https://github.com/kube-the-home/github-actions/compare/v1.5.4...v1.5.5) (2026-10-31)


### Bug Fixes

* **deps:** update helm/chart-releaser-action action to v1.8.0 ([48df567](https://github.com/kube-the-home/github-actions/commit/48df567c08a3a5987b57fa3304b6f1a546cad780))

## [1.5.4](https://github.com/kube-the-home/github-actions/compare/v1.5.3...v1.5.4) (2026-10-31)


### Bug Fixes

* **deps:** update zizmorcore/zizmor-action action to v0.8.0 ([626d1c4](https://github.com/kube-the-home/github-actions/commit/626d1c413c9eda5b99daee4053f8c3c3a98551fe))

## [1.5.3](https://github.com/kube-the-home/github-actions/compare/v1.5.2...v1.5.3) (2026-10-31)


### Bug Fixes

* **deps:** update docker/login-action action to v4.7.0 ([a755ee9](https://github.com/kube-the-home/github-actions/commit/a755ee940485b403e3e1d3d3d89835409d014afe))

## [1.5.2](https://github.com/kube-the-home/github-actions/compare/v1.5.1...v1.5.2) (2026-10-31)


### Bug Fixes

* **deps:** update lukashankeln/glint action to v0.3.0 ([fece4d9](https://github.com/kube-the-home/github-actions/commit/fece4d9e9ba11ec9ba17169f494c497700bafd26))

## [1.5.1](https://github.com/kube-the-home/github-actions/compare/v1.5.0...v1.5.1) (2026-10-24)


### Bug Fixes

* **deps:** update lukashankeln/glint action to v0.2.9 ([af579c3](https://github.com/kube-the-home/github-actions/commit/af579c3404166daaff67baaaf15aa17399e20496))

## [1.5.0](https://github.com/kube-the-home/github-actions/compare/v1.4.21...v1.5.0) (2026-10-22)


### Features

* adding action for nuget publish ([5b44e7a](https://github.com/kube-the-home/github-actions/commit/5b44e7a71b25dff53182e911f7708c62ac20fd3a))
* adding glint and yamlint as reusable workflow ([56796cc](https://github.com/kube-the-home/github-actions/commit/56796ccec9822d5562214fa5917b9ad109f75855))
* adding golang reusable workflows ([e3e121c](https://github.com/kube-the-home/github-actions/commit/e3e121c15185392a69a779a71f91e2b0a6936cbe))
* adding helm template as reusable workflow ([b94c478](https://github.com/kube-the-home/github-actions/commit/b94c47829a0f47e55a2def6c2d746c2a95309a66))
* adding mkdocs to gh pages as reusable workflow ([aacd0d6](https://github.com/kube-the-home/github-actions/commit/aacd0d66f91ce202ecd883b67228ee1a41e447db))
* adding new git conventions reusable workflow ([7fcc74b](https://github.com/kube-the-home/github-actions/commit/7fcc74b56d7576379a09367132aa7a9b553e211d))
* adding release please with github app integration as reusable workflow ([f24734d](https://github.com/kube-the-home/github-actions/commit/f24734d48238a5fca0cc6647c8e13e9e226de44a))
* adding semantic release and dotnet actions ([1b0db0c](https://github.com/kube-the-home/github-actions/commit/1b0db0ca7b749acb29927b132258edafc7bac7b0))
* adding the first set of reusable workflows ([780e4ee](https://github.com/kube-the-home/github-actions/commit/780e4ee8b3c096ca100458c5f489bed1db8162a4))
* docker build workflow ([cb85be7](https://github.com/kube-the-home/github-actions/commit/cb85be74aea09666f090472a4dcb92dad3ed3680))


### Bug Fixes

* adding admin flag to bypass and merge the pr ([5b854cd](https://github.com/kube-the-home/github-actions/commit/5b854cdbe95be5af7cae3f30b045c275d79983b6))
* adding concurency groups to running actions ([eefd1ec](https://github.com/kube-the-home/github-actions/commit/eefd1ec1421b9ddc62d58018999e98d782f2bfc7))
* adding documentation for automerge via release please ([d895d9d](https://github.com/kube-the-home/github-actions/commit/d895d9d734c2929fc41639be96f8d0a533b7d0ff))
* auto approve the release please pr ([298a382](https://github.com/kube-the-home/github-actions/commit/298a382dbd3f35e38d71c84d1f0aa00a9a30ae29))
* auto cannot be specified together with admin ([625dfd2](https://github.com/kube-the-home/github-actions/commit/625dfd24eb2ef4f1db4b1fd6133b767b5cfa7348))
* build gh pr url ourselfs ([2085803](https://github.com/kube-the-home/github-actions/commit/208580325dcf0bb4aa418aee0ab73c2b6db1d025))
* but merge strategy needs to be specified when running admin mode ([f41e493](https://github.com/kube-the-home/github-actions/commit/f41e493512f609e181cf7cef4cf1ceb049fb22f3))
* **deps:** replace google-github-actions/release-please-action action with googleapis/release-please-action v4.1.1 ([b37e563](https://github.com/kube-the-home/github-actions/commit/b37e563755aa16f2da7c3cf08721f683d4c7b5a3))
* **deps:** update actions/cache action to v6 ([8610aa7](https://github.com/kube-the-home/github-actions/commit/8610aa78f10c000080880ab6ae94b4f8c0fec9eb))
* **deps:** update actions/cache action to v6.1.0 ([cecf735](https://github.com/kube-the-home/github-actions/commit/cecf73518060a2cf8bf2de25f75b9e48e37d7ffb))
* **deps:** update actions/checkout action to v6.0.3 ([74545a0](https://github.com/kube-the-home/github-actions/commit/74545a04c66f8dc2641ef3e13f1578330b384115))
* **deps:** update actions/checkout action to v7 ([6a42c4b](https://github.com/kube-the-home/github-actions/commit/6a42c4b92ae30747603d0846aad29a463f0ea11e))
* **deps:** update actions/checkout action to v7.0.1 ([b4d1061](https://github.com/kube-the-home/github-actions/commit/b4d1061d70fe99cdc924777da43a7cc4f4396416))
* **deps:** update actions/create-github-app-token action to v3.3.0 ([607e196](https://github.com/kube-the-home/github-actions/commit/607e196b90becd9df338b6f574745b2b6c8c67bf))
* **deps:** update actions/setup-dotnet action to v5.4.0 ([2b44df6](https://github.com/kube-the-home/github-actions/commit/2b44df6e69f5674627ef7a7b3c0ddd752781e6f3))
* **deps:** update actions/setup-dotnet action to v6 ([21a6f63](https://github.com/kube-the-home/github-actions/commit/21a6f636e27bdf0904bf5580e2dbde6c870cdcaf))
* **deps:** update actions/setup-go action to v6.5.0 ([cb82b8c](https://github.com/kube-the-home/github-actions/commit/cb82b8c45c1e40d78a6d86a328a3e907d7c76599))
* **deps:** update actions/setup-go action to v7 ([b6f20ad](https://github.com/kube-the-home/github-actions/commit/b6f20adba22b8de0a0951bf7bd11c231af2dae45))
* **deps:** update actions/setup-node action to v7 ([fa45770](https://github.com/kube-the-home/github-actions/commit/fa45770cb91e92acf4b3b38347db2afab222a2f8))
* **deps:** update actions/setup-node action to v7.1.0 ([2fe7eb6](https://github.com/kube-the-home/github-actions/commit/2fe7eb6c1f5081a25ad255e0eb0efa578a98ea0c))
* **deps:** update actions/setup-python action to v6.3.0 ([a304cea](https://github.com/kube-the-home/github-actions/commit/a304ceac9554092356f5c968f6f1c8762aae9f2b))
* **deps:** update actions/setup-python action to v7 ([e4202c7](https://github.com/kube-the-home/github-actions/commit/e4202c786052b3dc884136840d36e4d7a0069b99))
* **deps:** update actions/setup-python action to v7.1.0 ([8a1ed6c](https://github.com/kube-the-home/github-actions/commit/8a1ed6c663abf2aec3b6998a1874f043d3f69581))
* **deps:** update azure/setup-helm action to v5.0.1 ([a4e300d](https://github.com/kube-the-home/github-actions/commit/a4e300db6adb24b0f86b3fee25548b76dd18f999))
* **deps:** update cycjimmy/semantic-release-action action to v8 ([c6c75b3](https://github.com/kube-the-home/github-actions/commit/c6c75b34a4c280140d560f09edf3942fe35dbfbf))
* **deps:** update cycjimmy/semantic-release-action action to v8.0.1 ([b57177e](https://github.com/kube-the-home/github-actions/commit/b57177e4a6dedbd66856992bd08f562f1f168be7))
* **deps:** update cycjimmy/semantic-release-action action to v8.1.0 ([005e1e1](https://github.com/kube-the-home/github-actions/commit/005e1e14a216283756b8381e454a503d08a76814))
* **deps:** update cycjimmy/semantic-release-action action to v8.1.2 ([02e4af6](https://github.com/kube-the-home/github-actions/commit/02e4af64b0b46fe6e671a23559fe77aba6e1f871))
* **deps:** update cycjimmy/semantic-release-action action to v8.1.3 ([8468dc7](https://github.com/kube-the-home/github-actions/commit/8468dc7c0d08f41b1b58d55a9b7733aba437ad42))
* **deps:** update docker/build-push-action action to v6.19.2 ([171a909](https://github.com/kube-the-home/github-actions/commit/171a909e51b5063ca79ed6c5156189948d0aefa0))
* **deps:** update docker/build-push-action action to v7 ([962260b](https://github.com/kube-the-home/github-actions/commit/962260b6048afd17325015c372eeb835a04b25b2))
* **deps:** update docker/build-push-action action to v7.3.0 ([9d1f372](https://github.com/kube-the-home/github-actions/commit/9d1f37254d58aa95cf2148ddef60264c3467bfa7))
* **deps:** update docker/build-push-action action to v7.4.0 ([0548b07](https://github.com/kube-the-home/github-actions/commit/0548b0756f3911a38e2be0dc3d5ccad14e78d1a9))
* **deps:** update docker/login-action action to v4 ([0fa7140](https://github.com/kube-the-home/github-actions/commit/0fa7140d877b3739aefa3500dd558ec0b6546690))
* **deps:** update docker/login-action action to v4.4.0 ([d2f977b](https://github.com/kube-the-home/github-actions/commit/d2f977b28d06a89ab5227ba9a37cc9d5250ac258))
* **deps:** update docker/login-action action to v4.5.0 ([b67640d](https://github.com/kube-the-home/github-actions/commit/b67640d904b560a3a20f5cb94e6ddd5bfa955d65))
* **deps:** update docker/login-action action to v4.6.0 ([70b35bb](https://github.com/kube-the-home/github-actions/commit/70b35bb255a89f5a9281934be8941da086031276))
* **deps:** update docker/setup-buildx-action action to v4 ([ea16f4c](https://github.com/kube-the-home/github-actions/commit/ea16f4c6676744df4e0d92b50d3c9035ac43a625))
* **deps:** update docker/setup-buildx-action action to v4.2.0 ([ef42a90](https://github.com/kube-the-home/github-actions/commit/ef42a9056c28fb2ff16e0885b637c715184067d6))
* **deps:** update docker/setup-buildx-action action to v4.3.0 ([601417e](https://github.com/kube-the-home/github-actions/commit/601417e664f480d08c76084e5d4af6c3888af517))
* **deps:** update docker/setup-buildx-action action to v4.4.1 ([b6f77e5](https://github.com/kube-the-home/github-actions/commit/b6f77e56729e7080f1d692d70b8ece93d11d9a68))
* **deps:** update docker/setup-qemu-action action to v4.2.0 ([9a47716](https://github.com/kube-the-home/github-actions/commit/9a4771645c64b73a0f4c5409e3c3b714932590f2))
* **deps:** update docker/setup-qemu-action action to v4.3.0 ([a6fd05a](https://github.com/kube-the-home/github-actions/commit/a6fd05ac3410abd1206a926f7aa981fdbaf9c4bd))
* **deps:** update docker/setup-qemu-action action to v4.4.0 ([835ece3](https://github.com/kube-the-home/github-actions/commit/835ece3a6092a0672cbfde7f859298086f92c40b))
* **deps:** update golangci/golangci-lint-action action to v9.3.0 ([a742a2e](https://github.com/kube-the-home/github-actions/commit/a742a2eda2b622e6902ee5e97db2fcd1d6c432a9))
* **deps:** update googleapis/release-please-action action to v4.4.1 ([8278f5c](https://github.com/kube-the-home/github-actions/commit/8278f5cff77f1f2a90c367c6fa9726e27cbc5612))
* **deps:** update googleapis/release-please-action action to v5 ([cc715d5](https://github.com/kube-the-home/github-actions/commit/cc715d5c26c3498c970eb730b01344aa61c5152d))
* **deps:** update losisin/helm-docs-github-action action to v2.0.1 ([76e050b](https://github.com/kube-the-home/github-actions/commit/76e050b9b47bd0f6356ce460ba3cbb9840538c5b))
* **deps:** update lukashankeln/glint action to v0.1.16 ([166839a](https://github.com/kube-the-home/github-actions/commit/166839a6326d0404f2ee48d01aaceac004402652))
* **deps:** update lukashankeln/glint action to v0.2.0 ([7d8043b](https://github.com/kube-the-home/github-actions/commit/7d8043b1d454e713b465c324c99d929a4a625a98))
* **deps:** update lukashankeln/glint action to v0.2.3 ([6bbc4e5](https://github.com/kube-the-home/github-actions/commit/6bbc4e5c13df94715c58aa76ee4858c3e9f6e1ca))
* **deps:** update lukashankeln/glint action to v0.2.7 ([9a3de23](https://github.com/kube-the-home/github-actions/commit/9a3de2375727bb41242744abd929d3c92e2a6246))
* **deps:** update lukashankeln/glint action to v0.2.8 ([7fb765a](https://github.com/kube-the-home/github-actions/commit/7fb765a774c570593b7295c3a3406e751f542304))
* **deps:** update webiny/action-conventional-commits action to v1.4.2 ([fe98580](https://github.com/kube-the-home/github-actions/commit/fe98580ed98ea0175f4f491114fe3ac5b83177ca))
* **deps:** update zizmorcore/zizmor-action action to v0.7.1 ([e763602](https://github.com/kube-the-home/github-actions/commit/e763602970d0104e91a5a738406d60f86925ebb2))
* leave release type empty per default ([e698429](https://github.com/kube-the-home/github-actions/commit/e698429ae3d6096c14d7eb6d2ffef1da8c26cdea))
* parse pr result json to get the number ([612daea](https://github.com/kube-the-home/github-actions/commit/612daea833d85ec190cddf1c5eef3c67b622a058))
* pin changelog writer version ([1237ca6](https://github.com/kube-the-home/github-actions/commit/1237ca63ecdd384bb0ddc52c7700b602602e4649))
* pin golang action dependencies ([b29e22b](https://github.com/kube-the-home/github-actions/commit/b29e22b65f3b836dda35195262ae35f7981dd7b9))
* pull before commiting helm chart changes ([c39f562](https://github.com/kube-the-home/github-actions/commit/c39f5628086cb9bc466b19a6138b0c8a5232ce08))
* **release-please:** invalid action format ([7812862](https://github.com/kube-the-home/github-actions/commit/7812862cc4080b9e77ded104f090ebf4b4877e1e))
* Remove upload-sarif input from glint action ([74c04a5](https://github.com/kube-the-home/github-actions/commit/74c04a58c457be1f18aa17c98943f2a199bb3e20))
* setting checkout depth to zero for dotnet workflows ([7c87972](https://github.com/kube-the-home/github-actions/commit/7c879724555fc18be9f0d0a78b3c75283a95d406))
* use release please auto merge to manage releases in this repository ([b90310b](https://github.com/kube-the-home/github-actions/commit/b90310b1fce938cd9f5ea8873cb703701f14abe1))

## [1.4.21](https://github.com/kube-the-home/github-actions/compare/v1.4.20...v1.4.21) (2026-10-22)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8.1.3 ([8468dc7](https://github.com/kube-the-home/github-actions/commit/8468dc7c0d08f41b1b58d55a9b7733aba437ad42))

## [1.4.20](https://github.com/kube-the-home/github-actions/compare/v1.4.19...v1.4.20) (2026-10-22)


### Bug Fixes

* **deps:** update actions/setup-python action to v7.1.0 ([8a1ed6c](https://github.com/kube-the-home/github-actions/commit/8a1ed6c663abf2aec3b6998a1874f043d3f69581))

## [1.4.19](https://github.com/kube-the-home/github-actions/compare/v1.4.18...v1.4.19) (2026-10-21)


### Bug Fixes

* **release-please:** invalid action format ([7812862](https://github.com/kube-the-home/github-actions/commit/7812862cc4080b9e77ded104f090ebf4b4877e1e))

## [1.4.18](https://github.com/kube-the-home/github-actions/compare/v1.4.17...v1.4.18) (2026-10-18)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8.1.2 ([02e4af6](https://github.com/kube-the-home/github-actions/commit/02e4af64b0b46fe6e671a23559fe77aba6e1f871))

## [1.4.17](https://github.com/kube-the-home/github-actions/compare/v1.4.16...v1.4.17) (2026-10-18)


### Bug Fixes

* **deps:** update lukashankeln/glint action to v0.2.7 ([9a3de23](https://github.com/kube-the-home/github-actions/commit/9a3de2375727bb41242744abd929d3c92e2a6246))

## [1.4.16](https://github.com/kube-the-home/github-actions/compare/v1.4.15...v1.4.16) (2026-10-16)


### Bug Fixes

* **deps:** update cycjimmy/semantic-release-action action to v8.1.0 ([005e1e1](https://github.com/kube-the-home/github-actions/commit/005e1e14a216283756b8381e454a503d08a76814))

## [1.4.15](https://github.com/kube-the-home/github-actions/compare/v1.4.14...v1.4.15) (2026-10-13)


### Bug Fixes

* adding admin flag to bypass and merge the pr ([5b854cd](https://github.com/kube-the-home/github-actions/commit/5b854cdbe95be5af7cae3f30b045c275d79983b6))
* adding documentation for automerge via release please ([d895d9d](https://github.com/kube-the-home/github-actions/commit/d895d9d734c2929fc41639be96f8d0a533b7d0ff))
* auto approve the release please pr ([298a382](https://github.com/kube-the-home/github-actions/commit/298a382dbd3f35e38d71c84d1f0aa00a9a30ae29))
* auto cannot be specified together with admin ([625dfd2](https://github.com/kube-the-home/github-actions/commit/625dfd24eb2ef4f1db4b1fd6133b767b5cfa7348))
* build gh pr url ourselfs ([2085803](https://github.com/kube-the-home/github-actions/commit/208580325dcf0bb4aa418aee0ab73c2b6db1d025))
* but merge strategy needs to be specified when running admin mode ([f41e493](https://github.com/kube-the-home/github-actions/commit/f41e493512f609e181cf7cef4cf1ceb049fb22f3))
* parse pr result json to get the number ([612daea](https://github.com/kube-the-home/github-actions/commit/612daea833d85ec190cddf1c5eef3c67b622a058))
* use release please auto merge to manage releases in this repository ([b90310b](https://github.com/kube-the-home/github-actions/commit/b90310b1fce938cd9f5ea8873cb703701f14abe1))
