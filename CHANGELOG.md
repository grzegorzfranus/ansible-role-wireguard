# Changelog

## [1.4.0](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.3.4...v1.4.0) (2026-12-09)


### Features

* **wireguard:** allow a peer without a public endpoint ([#39](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/39)) ([#40](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/40)) ([9e9392f](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/9e9392f6a03ab2c6e44148dc0aeb92486b6a5cd7))

## [1.3.4](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.3.3...v1.3.4) (2026-10-27)


### Bug Fixes

* **logging:** let rsyslog own the WireGuard log files on Ubuntu ([#35](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/35)) ([#36](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/36)) ([db8567d](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/db8567d95f5ae6cd74cb909dde8449e52298789d))

## [1.3.3](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.3.2...v1.3.3) (2026-10-21)


### Documentation

* **readme:** describe the current CI and release pipelines ([#32](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/32)) ([#33](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/33)) ([1613fd6](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/1613fd69dd4734cc8ea2a11a9c9a514010cc3b02))

## [1.3.2](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.3.1...v1.3.2) (2026-10-21)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#29](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/29)) ([#30](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/30)) ([c891589](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/c891589a73c7d8a50b60d0a369460aa8e0e23743))

## [1.3.1](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.3.0...v1.3.1) (2026-09-03)


### Bug Fixes

* **wireguard:** persist IPv4 forwarding to a sysctl drop-in so it survives reboot ([#26](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/26)) ([#27](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/27)) ([45f3c1c](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/45f3c1cd5b234e2244aaefbd6d5efc9805a8767d))

## [1.3.0](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.2.3...v1.3.0) (2026-08-31)


### Features

* **wireguard:** render peer-advertised routed networks in AllowedIPs ([#23](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/23)) ([#24](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/24)) ([efb6c7f](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/efb6c7fbf8eaddfec01eb83dcc5678145555ca17))

## [1.2.3](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.2.2...v1.2.3) (2026-08-13)


### CI/CD

* track reusable workflows on main branch instead of pinned tag ([#21](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/21)) ([1d26550](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/1d26550cb06993992a9382dd23518b8d67bc6988))

## [1.2.2](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.2.1...v1.2.2) (2026-08-13)


### Bug Fixes

* report actual dyndbg state and correct journald diagnostic command ([#18](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/18)) ([43014d0](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/43014d03b94d473d9903a23d6dd2d605c88f24ea))

## [1.2.1](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.2.0...v1.2.1) (2026-08-13)


### Bug Fixes

* correct logging module load order, CI coverage and logrotate conflict ([#15](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/15)) ([8f41c2a](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/8f41c2aa5014a998192acfa8a6d578e81a15a515))

## [1.2.0](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.1.1...v1.2.0) (2026-08-12)


### Features

* add optional dedicated logging with rsyslog, dyndbg and status snapshots ([#12](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/12)) ([82aed3a](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/82aed3ab991271cac0d891c57d2ab137a373b7dd))

## [1.1.1](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.1.0...v1.1.1) (2026-08-12)


### Dependencies

* **deps:** bump the minor-and-patch group across 1 directory with 2 updates ([#2](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/2)) ([2678aed](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/2678aedc9853d4f342ec8d5307d152fc50105583))

## [1.1.0](https://github.com/grzegorzfranus/ansible-role-wireguard/compare/v1.0.0...v1.1.0) (2026-08-12)


### Features

* implement wireguard mesh role with secure defaults ([#1](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/1)) ([84e1b79](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/84e1b792b56d3cb2385bae3ea24905b8184cd46d))


### Documentation

* update license to Apache-2.0 and align README structure with alloy role ([#8](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/8)) ([b6658f1](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/b6658f1523c4335e998718f135ad3a34f0fcc91f))


### Dependencies

* **deps:** align workflow actions and release-please v1.0.0 manifest with alloy role ([#6](https://github.com/grzegorzfranus/ansible-role-wireguard/issues/6)) ([6e691a4](https://github.com/grzegorzfranus/ansible-role-wireguard/commit/6e691a427fc0460a6fe4f0df5569d3f27d377353))

## Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
