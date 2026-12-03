<a name="unreleased"></a>
## [Unreleased]


<a name="v0.2.6"></a>
## [v0.2.6] - 2026-11-02
### Chore
- Bump version and update changelog


<a name="v0.2.5"></a>
## [v0.2.5] - 2026-10-01
### Chore
- Bump version and update changelog


<a name="v0.2.4"></a>
## [v0.2.4] - 2026-09-09
### Chore
- Bump version and update changelog


<a name="v0.2.3"></a>
## [v0.2.3] - 2026-08-03
### Chore
- Bump version and update changelog


<a name="v0.2.2"></a>
## [v0.2.2] - 2026-07-10
### Chore
- Bump version and update changelog


<a name="v0.2.1"></a>
## [v0.2.1] - 2026-07-06
### Chore
- Bump version and update changelog


<a name="v0.2.0"></a>
## [v0.2.0] - 2026-06-24
### Chore
- Bump version and update changelog

### Feat
- update templates to composable ([#169](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/169))

### BREAKING CHANGE

This changes the templates to the not use the legacy format.


<a name="v0.1.76"></a>
## [v0.1.76] - 2026-06-17
### Chore
- Bump version and update changelog

### Fix
- need to set content type header ([#168](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/168))


<a name="v0.1.75"></a>
## [v0.1.75] - 2026-06-17
### Chore
- Bump version and update changelog

### Feat
- remove compatibility header ([#167](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/167))

### BREAKING CHANGE

When running against Elasticsearch 9, you can only set
the compatibility header to ES 8, not 7. To avoid having
to set this within the application and update it for different
target Elastsicsearch clusters, this PR removes the header
entirely. It is up to the user to apply this header using a
proxy or other means within their network setup.


<a name="v0.1.74"></a>
## [v0.1.74] - 2026-06-03
### Chore
- Bump version and update changelog


<a name="v0.1.73"></a>
## [v0.1.73] - 2026-05-18
### Chore
- Bump version and update changelog


<a name="v0.1.72"></a>
## [v0.1.72] - 2026-04-03
### Chore
- Bump version and update changelog


<a name="v0.1.71"></a>
## [v0.1.71] - 2026-03-02
### Chore
- Bump version and update changelog


<a name="v0.1.70"></a>
## [v0.1.70] - 2026-02-02
### Chore
- Bump version and update changelog


<a name="v0.1.69"></a>
## [v0.1.69] - 2026-01-07
### Chore
- Bump version and update changelog


<a name="v0.1.68"></a>
## [v0.1.68] - 2025-12-02
### Chore
- Bump version and update changelog


<a name="v0.1.67"></a>
## [v0.1.67] - 2025-11-20
### Chore
- Bump version and update changelog


<a name="v0.1.66"></a>
## [v0.1.66] - 2025-11-03
### Chore
- Bump version and update changelog


<a name="v0.1.65"></a>
## [v0.1.65] - 2025-10-02
### Chore
- Bump version and update changelog


<a name="v0.1.64"></a>
## [v0.1.64] - 2025-09-30
### Chore
- Bump version and update changelog


<a name="v0.1.63"></a>
## [v0.1.63] - 2025-09-29
### Chore
- Bump version and update changelog

### Ci
- group dependencies into monthly PRs ([#155](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/155))


<a name="v0.1.62"></a>
## [v0.1.62] - 2025-09-25
### Build
- bump aws-sdk-go-v2 version ([#150](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/150))

### Chore
- Bump version and update changelog


<a name="v0.1.61"></a>
## [v0.1.61] - 2025-09-23
### Chore
- Bump version and update changelog


<a name="v0.1.60"></a>
## [v0.1.60] - 2025-09-18
### Build
- bump dependency versions ([#145](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/145))

### Chore
- Bump version and update changelog


<a name="v0.1.59"></a>
## [v0.1.59] - 2025-05-30
### Chore
- Bump version and update changelog

### Refactor
- reduce cognitive complexity ([#142](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/142))


<a name="v0.1.58"></a>
## [v0.1.58] - 2025-05-06
### Chore
- Bump version and update changelog


<a name="v0.1.57"></a>
## [v0.1.57] - 2025-05-05
### Chore
- Bump version and update changelog

### Refactor
- address golangci-lint issues ([#140](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/140))


<a name="v0.1.56"></a>
## [v0.1.56] - 2025-04-23
### Chore
- Bump version and update changelog


<a name="v0.1.55"></a>
## [v0.1.55] - 2025-04-23
### Build
- bump various versions ([#137](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/137))

### Chore
- Bump version and update changelog

### Ci
- swap back to personal access token ([#139](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/139))
- use default github.token for bumps ([#138](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/138))

### Refactor
- Remove version package ([#136](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/136))


<a name="v0.1.54"></a>
## [v0.1.54] - 2022-10-15
### Chore
- Bump version and update changelog

### Feat
- fix mapping using _doc field ([#123](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/123))


<a name="v0.1.53"></a>
## [v0.1.53] - 2022-10-15
### Chore
- Bump version and update changelog

### Feat
- disable building windows arm64 ([#122](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/122))


<a name="v0.1.52"></a>
## [v0.1.52] - 2022-10-15
### Chore
- Bump version and update changelog

### Feat
- support compatibility with elasticsearch 8 ([#121](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/121))


<a name="v0.1.51"></a>
## [v0.1.51] - 2022-04-21
### Chore
- Bump version and update changelog


<a name="v0.1.50"></a>
## [v0.1.50] - 2022-04-11
### Chore
- Bump version and update changelog


<a name="v0.1.49"></a>
## [v0.1.49] - 2022-03-09
### Chore
- Bump version and update changelog


<a name="v0.1.48"></a>
## [v0.1.48] - 2022-01-11
### Chore
- Bump version and update changelog


<a name="v0.1.47"></a>
## [v0.1.47] - 2021-12-15
### Chore
- Bump version and update changelog


<a name="v0.1.46"></a>
## [v0.1.46] - 2021-12-02
### Chore
- Bump version and update changelog


<a name="v0.1.45"></a>
## [v0.1.45] - 2021-11-24
### Chore
- Bump version and update changelog


<a name="v0.1.44"></a>
## [v0.1.44] - 2021-11-12
### Chore
- Bump version and update changelog


<a name="v0.1.43"></a>
## [v0.1.43] - 2021-09-15
### Chore
- Bump version and update changelog


<a name="v0.1.42"></a>
## [v0.1.42] - 2021-09-01
### Chore
- Bump version and update changelog


<a name="v0.1.41"></a>
## [v0.1.41] - 2021-08-30
### Chore
- Bump version and update changelog
- Update bump and test workflows for latest versions ([#102](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/102))


<a name="v0.1.40"></a>
## [v0.1.40] - 2021-07-08
### Chore
- Bump version and update changelog


<a name="v0.1.39"></a>
## [v0.1.39] - 2021-06-30
### Chore
- Bump version and update changelog


<a name="v0.1.38"></a>
## [v0.1.38] - 2021-06-18
### Chore
- Bump version and update changelog


<a name="v0.1.37"></a>
## [v0.1.37] - 2021-06-17
### Chore
- Bump version and update changelog


<a name="v0.1.36"></a>
## [v0.1.36] - 2021-06-17
### Chore
- Bump version and update changelog


<a name="v0.1.35"></a>
## [v0.1.35] - 2021-06-17
### Chore
- Bump version and update changelog


<a name="v0.1.34"></a>
## [v0.1.34] - 2021-06-17
### Chore
- Bump version and update changelog


<a name="v0.1.33"></a>
## [v0.1.33] - 2021-04-28
### Chore
- Bump version and update changelog


<a name="v0.1.32"></a>
## [v0.1.32] - 2021-04-22
### Chore
- Bump version and update changelog


<a name="v0.1.31"></a>
## [v0.1.31] - 2021-03-10
### Chore
- Bump version and update changelog
- Remove ci skip from bump commit so release stage will run


<a name="v0.1.30"></a>
## [v0.1.30] - 2021-03-10
### Chore
- Bump version and update changelog [ci skip]
- Fix inclusify changes


<a name="v0.1.29"></a>
## [v0.1.29] - 2021-02-09
### Chore
- Bump version and update changelog [ci skip]
- Update golang versions to 1.15.8


<a name="v0.1.28"></a>
## [v0.1.28] - 2020-09-12
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.27"></a>
## [v0.1.27] - 2020-08-14
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.26"></a>
## [v0.1.26] - 2020-07-21
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.25"></a>
## [v0.1.25] - 2020-07-14
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.24"></a>
## [v0.1.24] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.23"></a>
## [v0.1.23] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]
- remove all concourse stuff


<a name="v0.1.22"></a>
## [v0.1.22] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.21"></a>
## [v0.1.21] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.20"></a>
## [v0.1.20] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]

### Ci
- Testing out github workflows ([#67](https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/issues/67))


<a name="v0.1.19"></a>
## [v0.1.19] - 2020-07-13
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.18"></a>
## [v0.1.18] - 2020-02-11
### Chore
- Bump version and update changelog [ci skip]
- go mod tidy


<a name="v0.1.17"></a>
## [v0.1.17] - 2020-02-11
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.16"></a>
## [v0.1.16] - 2019-12-10
### Chore
- Bump version and update changelog [ci skip]
- Fix demonstration code
- go mod tidy

### Feat
- Allow users to make alerts fire only when certain conditions are satisfied


<a name="v0.1.15"></a>
## [v0.1.15] - 2019-10-22
### Chore
- Bump version and update changelog [ci skip]
- Add unit test for basic auth

### Feat
- Enable basic authentication for elasticsearch requests


<a name="v0.1.14"></a>
## [v0.1.14] - 2019-10-15
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.13"></a>
## [v0.1.13] - 2019-09-19
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.12"></a>
## [v0.1.12] - 2019-09-15
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.11"></a>
## [v0.1.11] - 2019-06-27
### Chore
- Bump version and update changelog [ci skip]
- Make better default alert message for SNS

### Feat
- Expose github.com/Masterminds/sprig to template


<a name="v0.1.10"></a>
## [v0.1.10] - 2019-06-24
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.9"></a>
## [v0.1.9] - 2019-06-19
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.8"></a>
## [v0.1.8] - 2019-06-19
### Chore
- Bump version and update changelog [ci skip]

### Feat
- Implement SNS output method


<a name="v0.1.7"></a>
## [v0.1.7] - 2019-06-11
### Chore
- Bump version and update changelog [ci skip]


<a name="v0.1.6"></a>
## [v0.1.6] - 2019-06-11
### Chore
- Bump version and update changelog [ci skip]
- Update deprecated field in .goreleaser.yml


<a name="v0.1.5"></a>
## [v0.1.5] - 2019-06-11
### Chore
- Bump version and update changelog [ci skip]
- Bump version and update changelog [ci skip]
- Bump version and update changelog [ci skip]
- Add golang.org/x/xerrors and enforce authentication when setting pipeline
- Fix linting issues
- Removed github.com/hashicorp/helper/jsonutil as a dependency and general housekeeping

### Ci
- Fix missing secrets [ci skip]

### Feat
- Improve pipeline


<a name="v0.1.4"></a>
## [v0.1.4] - 2019-04-13
### Ci
- FIx PR context not being interpolated
- Clean up some pipeline stuff

### Make
- Missed a line break in fly check

### Templates
- Reduce number of shards to 1


<a name="v0.1.2"></a>
## [v0.1.2] - 2019-03-26
### Chore
- Add pending step before running test-pr
- Bump Goreleaser version and use new pull request Concourse resource

### Ci
- Fix tag_filter to use glob [ci skip]


<a name="v0.1.3"></a>
## [v0.1.3] - 2019-01-10
### Chore
- Updated other files to reflect migration to go modules
- Using go modules instead of dep
- Using go modules instead of dep
- Updated license header to 2019; command/client.go: Separated logic for creating new Consul client into its own file; .drone.yml: Deleted since no longer using drone

### Ci
- fixing some errors with pipeline [ci skip]

### Dockerfile
- Update go image to 1.11.4

### Vendor
- now using go module

### Reverts
- ci: fixing some errors with pipeline [ci skip]


<a name="v0.1.1"></a>
## [v0.1.1] - 2019-01-10

<a name="v0.1.0"></a>
## [v0.1.0] - 2019-01-09
### Chore
- Using go modules instead of dep
- Using go modules instead of dep
- Updated license header to 2019; command/client.go: Separated logic for creating new Consul client into its own file; .drone.yml: Deleted since no longer using drone
- Sign drone file
- Try to trigger build using protected mode

### Dockerfile
- Update go image to 1.11.4

### Docs
- Added Consul to demo
- Date command in demo is compatible with Mac and Linux
- increased interval in the example
- Edited Demonstration section
- Fixed a command in the demo section
- Added documentation on Demonstration; examples: Added a demo
- Added a brief intro and some badges; config/parse.go: Added more verbose error messages for rule parsing
- Rules dir env var now is correct
- Edited Nomad file
- Neglected to make html before committing
- Added links in Nomad section
- Fleshed out Usage section
- Added section in intro about architecture and statefulness
- Version bump

### Examples
- Minor modification to script

### Vendor
- now using go module


<a name="v0.0.22"></a>
## [v0.0.22] - 2018-12-11
### Chore
- go fmt
- More comments and examples
- Further commented exported assets

### Docs
- Added sidebar; README.md: Simplified and added link to docs page
- Changed build directory to be compatible with GH pages
- remove docs/build
- Added shadow to some images
- Increased documentation coverage
- Wrote the Installation section and some of the Intro
- Begin doc creation


<a name="v0.0.21"></a>
## [v0.0.21] - 2018-12-05
### Merge Requests
- Merge branch 'better-slack-formatting' into 'master'
- Merge branch 'master' into 'better-slack-formatting'


<a name="v0.0.20"></a>
## [v0.0.20] - 2018-12-05
### Chore
- Added more commenting to exported assets and formatting slack attachments better


<a name="v0.0.19"></a>
## [v0.0.19] - 2018-12-04

<a name="v0.0.18"></a>
## [v0.0.18] - 2018-12-04

<a name="v0.0.17"></a>
## [v0.0.17] - 2018-12-04
### Merge Requests
- Merge branch 'dynamic-body-field' into 'master'


<a name="v0.0.16"></a>
## [v0.0.16] - 2018-12-03

<a name="v0.0.15"></a>
## [v0.0.15] - 2018-12-03

<a name="v0.0.14"></a>
## [v0.0.14] - 2018-12-03
### Merge Requests
- Merge branch 'enable-rule-refresh' into 'master'


<a name="v0.0.13"></a>
## [v0.0.13] - 2018-12-03
### Chore
- Updated unit tests


<a name="v0.0.12"></a>
## [v0.0.12] - 2018-11-30
### Chore
- Include hits.hits array with state doc

### Merge Requests
- Merge branch 'improved-state-index' into 'master'


<a name="v0.0.11"></a>
## [v0.0.11] - 2018-11-30

<a name="v0.0.10"></a>
## [v0.0.10] - 2018-11-29

<a name="v0.0.9"></a>
## [v0.0.9] - 2018-11-29

<a name="v0.0.8"></a>
## [v0.0.8] - 2018-11-29

<a name="v0.0.7"></a>
## [v0.0.7] - 2018-11-28
### Chore
- formatted .go files

### Merge Requests
- Merge branch 'goreleaser' into 'master'


<a name="v0.0.6"></a>
## [v0.0.6] - 2018-11-28

<a name="v0.0.5"></a>
## [v0.0.5] - 2018-11-28
### Merge Requests
- Merge branch 'v0.0.1' into 'master'


<a name="v0.0.4"></a>
## [v0.0.4] - 2018-11-28

<a name="v0.0.3"></a>
## [v0.0.3] - 2018-11-28
### Chore
- Migrated dependencies to github

### Ci
- Build test-pr stage
- added some CI files

### Dockerfile
- Image built with Dockerfile runs the binary; scripts/build-binary.sh: Forgot to include version flags in cascade; scripts/docker-build.sh: Create a temporary Dockerfile for building only


<a name="v0.0.2"></a>
## v0.0.2 - 2018-11-27
### Bin
- Deleted

### Chore
- go fmt
- Delete changelog
- Added Changelog
- Added license
- minor logic fixes
- minor changes
- Fixed some mistakes

### Makefile
- Allow for relative paths when running git-chglog

### Vendor
- Updated deps
- Checked deps into vendoring


[Unreleased]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.6...HEAD
[v0.2.6]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.5...v0.2.6
[v0.2.5]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.4...v0.2.5
[v0.2.4]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.3...v0.2.4
[v0.2.3]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.2...v0.2.3
[v0.2.2]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.1...v0.2.2
[v0.2.1]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.2.0...v0.2.1
[v0.2.0]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.76...v0.2.0
[v0.1.76]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.75...v0.1.76
[v0.1.75]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.74...v0.1.75
[v0.1.74]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.73...v0.1.74
[v0.1.73]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.72...v0.1.73
[v0.1.72]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.71...v0.1.72
[v0.1.71]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.70...v0.1.71
[v0.1.70]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.69...v0.1.70
[v0.1.69]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.68...v0.1.69
[v0.1.68]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.67...v0.1.68
[v0.1.67]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.66...v0.1.67
[v0.1.66]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.65...v0.1.66
[v0.1.65]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.64...v0.1.65
[v0.1.64]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.63...v0.1.64
[v0.1.63]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.62...v0.1.63
[v0.1.62]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.61...v0.1.62
[v0.1.61]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.60...v0.1.61
[v0.1.60]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.59...v0.1.60
[v0.1.59]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.58...v0.1.59
[v0.1.58]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.57...v0.1.58
[v0.1.57]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.56...v0.1.57
[v0.1.56]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.55...v0.1.56
[v0.1.55]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.54...v0.1.55
[v0.1.54]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.53...v0.1.54
[v0.1.53]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.52...v0.1.53
[v0.1.52]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.51...v0.1.52
[v0.1.51]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.50...v0.1.51
[v0.1.50]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.49...v0.1.50
[v0.1.49]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.48...v0.1.49
[v0.1.48]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.47...v0.1.48
[v0.1.47]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.46...v0.1.47
[v0.1.46]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.45...v0.1.46
[v0.1.45]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.44...v0.1.45
[v0.1.44]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.43...v0.1.44
[v0.1.43]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.42...v0.1.43
[v0.1.42]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.41...v0.1.42
[v0.1.41]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.40...v0.1.41
[v0.1.40]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.39...v0.1.40
[v0.1.39]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.38...v0.1.39
[v0.1.38]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.37...v0.1.38
[v0.1.37]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.36...v0.1.37
[v0.1.36]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.35...v0.1.36
[v0.1.35]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.34...v0.1.35
[v0.1.34]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.33...v0.1.34
[v0.1.33]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.32...v0.1.33
[v0.1.32]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.31...v0.1.32
[v0.1.31]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.30...v0.1.31
[v0.1.30]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.29...v0.1.30
[v0.1.29]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.28...v0.1.29
[v0.1.28]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.27...v0.1.28
[v0.1.27]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.26...v0.1.27
[v0.1.26]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.25...v0.1.26
[v0.1.25]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.24...v0.1.25
[v0.1.24]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.23...v0.1.24
[v0.1.23]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.22...v0.1.23
[v0.1.22]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.21...v0.1.22
[v0.1.21]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.20...v0.1.21
[v0.1.20]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.19...v0.1.20
[v0.1.19]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.18...v0.1.19
[v0.1.18]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.17...v0.1.18
[v0.1.17]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.16...v0.1.17
[v0.1.16]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.15...v0.1.16
[v0.1.15]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.14...v0.1.15
[v0.1.14]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.13...v0.1.14
[v0.1.13]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.12...v0.1.13
[v0.1.12]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.11...v0.1.12
[v0.1.11]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.10...v0.1.11
[v0.1.10]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.9...v0.1.10
[v0.1.9]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.8...v0.1.9
[v0.1.8]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.7...v0.1.8
[v0.1.7]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.6...v0.1.7
[v0.1.6]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.5...v0.1.6
[v0.1.5]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.4...v0.1.5
[v0.1.4]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.2...v0.1.4
[v0.1.2]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.3...v0.1.2
[v0.1.3]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.1...v0.1.3
[v0.1.1]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.1.0...v0.1.1
[v0.1.0]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.22...v0.1.0
[v0.0.22]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.21...v0.0.22
[v0.0.21]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.20...v0.0.21
[v0.0.20]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.19...v0.0.20
[v0.0.19]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.18...v0.0.19
[v0.0.18]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.17...v0.0.18
[v0.0.17]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.16...v0.0.17
[v0.0.16]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.15...v0.0.16
[v0.0.15]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.14...v0.0.15
[v0.0.14]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.13...v0.0.14
[v0.0.13]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.12...v0.0.13
[v0.0.12]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.11...v0.0.12
[v0.0.11]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.10...v0.0.11
[v0.0.10]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.9...v0.0.10
[v0.0.9]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.8...v0.0.9
[v0.0.8]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.7...v0.0.8
[v0.0.7]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.6...v0.0.7
[v0.0.6]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.5...v0.0.6
[v0.0.5]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.4...v0.0.5
[v0.0.4]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.3...v0.0.4
[v0.0.3]: https://gitlab.morningconsult.com/mci/go-elasticsearch-alerts/compare/v0.0.2...v0.0.3
