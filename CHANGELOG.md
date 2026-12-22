# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [26.12.0] - 2026-12-22
### Changed
- rebuilt with the current Ubuntu 24.04 security updates (apt, glibc, shadow and
  others); same Bitcoin Cash Node 29.2.0
### Fixed
- build BCHN with `-DCLIENT_VERSION_IS_RELEASE=ON`, as the official release
  builds do: without it the node reported "This is a pre-release test build"
  and the version `vX.Y.Z-<commit>` although it is built from the release tag
  (same code; BCHN's option is off by default)

## [26.10.0] - 2026-10-02
### Changed
- Updated Bitcoin Cash client to 29.1.0 -> 29.2.0

## [26.07.0] - 2026-07-29
### Changed
- Updated Bitcoin Cash client to 29.0.0 -> 29.1.0

## [26.01.0] - 2026-01-14
### Changed
- Updated Bitcoin Cash client to 28.0.1 -> 29.0.0

## [25.05.1] - 2025-05-15
### fixed
- fixed missing runtime dependencies

## [25.05.0] - 2025-05-15
### Changed
- Updated Bitcoin Cash client to 27.1.0 -> 28.0.1

## [24.11.1] - 2025-02-12
### Changed
- update docker file to ubuntu 24.04

## [24.11.0] - 2024-11-11
### Changed
- Updated Bitcoin Cash client to 27.0.0 -> 27.1.0

## [24.01.0] - 2024-01-05
### Changed
- Updated Bitcoin Cash client to 26.1.0 -> 27.0.0
- retired semantic versions, new versions are based on vYEAR.MONTH.VERSION


## [23.09/1.4.1] - 2023-09-20
### Changed
- setup automatic docker file publish on github packages

## [23.09/1.4.0] - 2023-09-20
### Changed
- Updated Bitcoin Cash client to 26.0.0 -> 26.1.0

## [23.06/1.3.0] - 2023-06-12

## [23.03/1.3.0] - 2023-03-29

## [23.01/1.3.0] - 2023-01-30
### Added
- Updated Bitcoin Cash client to 24.1.0 -> 26.0.0
- standard dev Makefile

## [22.11] - 2022-11-24

## [22.10] - 2022-10-10

## [1.0.0] - 2022-07-08
### Changed
- Updated Bitcoin Cash client to v24.1.0

## [0.5.2] - 2022-03-08
### Changed
- Updated Bitcoin Cash client to v24.0.0

## [0.5.1] - 2021-11-17
### Changed
- Updated Bitcoin Cash client to v23.1.0
- Changed handling of client config file

## [0.5.0] - 2021-05-31
### Changed
- Switch to Bitcoin Cash Node (BCHN) client after Bitcoin Cash Fork
  on 2020-11-15; BCHN came out of the hard fork as the dominant network

## [0.4.5] 2020-11-16
### Changed
- Use shallow clone with truncated history ([#6](https://github.com/graphsense/btc-client/issues/6))
- Changed Docker base image to Ubuntu 20.04
- Updated Bitcoin Cash client to v0.22.6

## [0.4.4] 2020-06-12
### Changed
- Updated Bitcoin Cash client to v0.21.8

## [0.4.3] 2020-05-11
### Changed
- Removed deprecated `autotools` build system, replaced by `cmake`
- Upgraded Alpine Linux base image
- Added Docker Compose file

## [0.4.2] - 2019-12-19
### Changed
- Updated Bitcoin Cash client to v0.20.8
- Using --cap-drop all option in docker run command
- Removed invalid configuration value rpcclienttimeout

## [0.4.1] - 2019-06-28
### Changed
- Updated Alpine Linux base image (CVE-2019-5021)
- Updated Bitcoin Cash client to v0.19.8

## [0.4.0] - 2019-02-01
### Changed
- Updated Bitcoin Cash client to v0.18.7

## [0.3.3] - 2018-11-30
### Changed
- Updated Bitcoin Cash client to v0.18.5
