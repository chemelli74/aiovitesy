# Changelog

## v1.5.2 (2026-12-31)

### Bug fixes

- Update dependency @commitlint/config-conventional to ^21.3.0 ([`f3f33cf`](https://github.com/chemelli74/aiovitesy/commit/f3f33cf8b9c556963f8d34b5f940ef1a02fa756c))


### Build system

- Keep devcontainer-lock.json up to date ([`dc74dac`](https://github.com/chemelli74/aiovitesy/commit/dc74dac24d7246f9f89011e283df2f78253b2b20))
- Bump npm ranges along with the lock file ([`1b2699d`](https://github.com/chemelli74/aiovitesy/commit/1b2699d119120bb7cd995b1f6c3ccc3bfa7544d5))
- Add lower bounds to all dependencies ([`4c65e5f`](https://github.com/chemelli74/aiovitesy/commit/4c65e5f78dec631c3b9715f3826c32751a02d28f))


## v1.5.1 (2026-12-20)

### Bug fixes

- Keep sensor readings reported without a unit ([`5e72b0d`](https://github.com/chemelli74/aiovitesy/commit/5e72b0d0652c59cef8cc00e8ab8d6010a46ed9a0))


## v1.5.0 (2026-12-16)

### Features

- Log api response bodies at debug level ([`7db8b05`](https://github.com/chemelli74/aiovitesy/commit/7db8b05b24587772dfe4916bad9210aeb191df45))


## v1.4.10 (2026-12-11)

### Bug fixes

- Replace orjson with meteorjson ([`7cd01c1`](https://github.com/chemelli74/aiovitesy/commit/7cd01c1f62ee59056994c73700ec3973807df744))


## v1.4.9 (2026-11-22)

### Bug fixes

- Update dependency certifi to >=2026.11.20 ([`0cfa99b`](https://github.com/chemelli74/aiovitesy/commit/0cfa99b869c2c0d5da986e3bd442adfd4378cd2a))


## v1.4.8 (2026-11-07)

### Bug fixes

- Raise cannotconnect when a request times out ([`1c37305`](https://github.com/chemelli74/aiovitesy/commit/1c373058d33edfe6028f6757d440480908c3ef2a))


### Build system

- Anchor the uv version lookup in pyproject.toml ([`19182f3`](https://github.com/chemelli74/aiovitesy/commit/19182f3947b74e11a62b5070ec29fb5eb69df027))
- Make cleanup scripts safer to run ([`48bb203`](https://github.com/chemelli74/aiovitesy/commit/48bb2038a01b7520f5deb3138d679b20030665f7))
- Stop grouping python dependency bumps ([`7f75032`](https://github.com/chemelli74/aiovitesy/commit/7f750326a98862054018c92d8775cb1c98e2d182))


## v1.4.7 (2026-11-02)

### Bug fixes

- Update dependency yarl to >=1.25.1 ([`1dd786e`](https://github.com/chemelli74/aiovitesy/commit/1dd786e76b8464970e5a158a12f3e1db05f9245e))


### Refactoring

- Build api urls with yarl ([`ad8bdfd`](https://github.com/chemelli74/aiovitesy/commit/ad8bdfdce3fea451129d71346f03a61b0623322e))


### Build system

- Target python 3.12 in pyupgrade ([`9418db9`](https://github.com/chemelli74/aiovitesy/commit/9418db9bbdf4d444ac488a6b5374c99eeacf5864))


## v1.4.6 (2026-10-23)

### Bug fixes

- Update dependency certifi to >=2026.10.23 ([`daf10f5`](https://github.com/chemelli74/aiovitesy/commit/daf10f5a942c84c0d104c75a30cbc602d15cd440))


## v1.4.5 (2026-10-20)

### Bug fixes

- Update python dependencies ([`f7fa0f4`](https://github.com/chemelli74/aiovitesy/commit/f7fa0f49d6fc42aa26e3fea26ac3f0cecd190669))


## v1.4.4 (2026-10-19)

### Bug fixes

- Update dependency certifi to >=2026.10.18 ([`7edb477`](https://github.com/chemelli74/aiovitesy/commit/7edb4774cb3297ed6d9350d5892a6cde1f980420))


## v1.4.3 (2026-10-19)

### Build system

- Stop bumping the python minor/major version ([`c7b3675`](https://github.com/chemelli74/aiovitesy/commit/c7b367509f1cac383c101b74d0e0e03d7b189e13))


### Bug fixes

- Update dependency certifi to v2024 ([`b9c2eb1`](https://github.com/chemelli74/aiovitesy/commit/b9c2eb183980f8e7820b80dc85d97dc8e61b8081))
- Trust public cas and the account root ([`51a6095`](https://github.com/chemelli74/aiovitesy/commit/51a6095e8263569ae1b492c2b5ddeab209d263fc))


## v1.4.2 (2026-10-19)

### Bug fixes

- Map mqtt errors to library exceptions ([`fa5ec01`](https://github.com/chemelli74/aiovitesy/commit/fa5ec01a487074132cd2198966c3dea3e1bbd5fe))


## v1.4.1 (2026-10-18)

### Bug fixes

- Update python dependencies ([`e168e52`](https://github.com/chemelli74/aiovitesy/commit/e168e52396070c554acadde00299da5212abf0a6))


### Build system

- Update devcontainer, vscode and renovate ([`d38d3e0`](https://github.com/chemelli74/aiovitesy/commit/d38d3e00fef4388d329167ab5e8206270788296b))
- Always use the repository .venv for uv ([`0812534`](https://github.com/chemelli74/aiovitesy/commit/0812534117903a5af922471400bf773807021bf5))


### Testing

- Parametrize mqtt tests over get and update requests ([`d6af907`](https://github.com/chemelli74/aiovitesy/commit/d6af9075e4f273871e36988b5e5f3b252355e0f6))


### Refactoring

- Share aws iot client setup ([`cc4a6c5`](https://github.com/chemelli74/aiovitesy/commit/cc4a6c54aac46879d346f1b0ce8aea866f81b3e5))


## v1.4.0 (2026-10-11)

### Features

- Expose sensor readings per type and device constants ([`6049bd4`](https://github.com/chemelli74/aiovitesy/commit/6049bd4a3fffd52cb6e391d317082c5ff8c90436))


### Build system

- Run mypy hook on whole project ([`0662730`](https://github.com/chemelli74/aiovitesy/commit/0662730ee31802ccfdb97f74e9b920091821fc33))
- Align vs code terminal env and contributing guide ([`9fc7cb3`](https://github.com/chemelli74/aiovitesy/commit/9fc7cb3567a9f06ff657aa13493cf5e398212fe5))
- Remove unused ruff ignores ([`08506af`](https://github.com/chemelli74/aiovitesy/commit/08506aff40f9634dd99b9fcf07e52861d9317153))
- Move coverage config to pyproject ([`7cb78a4`](https://github.com/chemelli74/aiovitesy/commit/7cb78a4bbb6bcb924314e500b88b5ce27ac1a183))
- Move pylint config out of project table ([`0c7f965`](https://github.com/chemelli74/aiovitesy/commit/0c7f965c0c7fe0df583f2ef66ef01b979a396802))
- Enable coverage collection in pytest ([`eb15227`](https://github.com/chemelli74/aiovitesy/commit/eb1522731b04384485944ac252f355d3fea7536a))
- Replace unmaintained labels tool ([`95890bb`](https://github.com/chemelli74/aiovitesy/commit/95890bbd9645b2d7969574104bd76e089eb1b710))


## v1.3.0 (2026-09-13)

## v1.2.0 (2026-09-12)

### Features

- Add maintenance reset and history ([`7e22569`](https://github.com/chemelli74/aiovitesy/commit/7e22569b2cd496ae7717950d682da2a9ae3b0b1f))
- Add get/set mode via aws iot shadow ([`b22843c`](https://github.com/chemelli74/aiovitesy/commit/b22843c1eb76836e7ead0dd69414322ce8b59f4e))


## v1.1.0 (2026-09-10)

### Features

- Async vitesy hub cloud api client ([`b4e0ccf`](https://github.com/chemelli74/aiovitesy/commit/b4e0ccf32ee8b193ff931bb23bcdfe2d9751355d))


## v1.0.0 (2026-09-10)

### Documentation

- Contrib-readme-action has updated readme ([`be5295b`](https://github.com/chemelli74/aiovitesy/commit/be5295bf4e1e389bbd98547646ab02e2ca2b4472))
