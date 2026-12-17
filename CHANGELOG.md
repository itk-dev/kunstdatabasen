# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic
Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.5] - 2026-12-17

* [PR-104](https://github.com/itk-dev/kunstdatabasen/pull/104)
  * Upgraded bundles.
* [PR-105](https://github.com/itk-dev/kunstdatabasen/pull/105)
  * Replaced the removed DBAL `getName()` call in the migrations.
  * Replaced the removed `Criteria::DESC` constant in the repositories.
  * Replaced the removed ORM `$_em` property in `UserRepository`.

## [2.0.4] - 2026-10-26

* [PR-103](https://github.com/itk-dev/kunstdatabasen/pull/103)
  * Switched to maintained nginx/nginx-unprivileged image.

## [2.0.3] - 2026-05-21

* [PR-101](https://github.com/itk-dev/kunstdatabasen/pull/100)
  * Upgraded bundles.

## [2.0.2] - 2026-02-25

* [PR-99](https://github.com/itk-dev/kunstdatabasen/pull/99)
  * Fixed Image.updatedAt type issue.

## [2.0.1] - 2025-12-09

* [PR-98](https://github.com/itk-dev/kunstdatabasen/pull/98)
  * Added woodpecker stg file
* [PR-96](https://github.com/itk-dev/kunstdatabasen/pull/96)
  * Composer update
  * Cleaned up package.json

## [2.0.0] - 2025-07-09

* [PR-86](https://github.com/itk-dev/kunstdatabasen/pull/86)
  * Upgraded to Symfony 7.3 and PHP 8.4

## [1.8.1] - 2025-06-16

* [PR-92](https://github.com/itk-dev/kunstdatabasen/pull/92)
  * 4719: Made it possible to delete items

## [1.8.0] - 2025-05-13

* [PR-90](https://github.com/itk-dev/kunstdatabasen/pull/90)
  * Cleaned up modals
* [PR-89](https://github.com/itk-dev/kunstdatabasen/pull/89)
  * Cleaned up assets
* [PR-88](https://github.com/itk-dev/kunstdatabasen/pull/88)
  * Updated Yarn packages
* [PR-87](https://github.com/itk-dev/kunstdatabasen/pull/87)
  * Updated docker compose setup
  * Updated workflow templates
  * Cleaned up js, css, php and twig files
  * Applied security updates

## [1.7.1] - 2024-12-04

* Automatisk deployment

## [1.7.0] - 2024-10-17

* [PR-83](https://github.com/itk-dev/kunstdatabasen/pull/83)
  Security updates.
* Upgrade docker setup
* Updated to php 8.3
* Updated Symfony update to 6.4 LTS

## [1.6.7] - 2023-12-11

* [PR-81](https://github.com/itk-dev/kunstdatabasen/pull/81)
  Security updates.

## [1.6.6] - 2023-11-09

* [PR-79](https://github.com/itk-dev/kunstdatabasen/pull/79)
  Security and recipe updates.

## [1.6.5] - 2023-10-10

* [PR-77](https://github.com/itk-dev/kunstdatabasen/pull/77)
  Applied search filter on export
* [PR-76](https://github.com/itk-dev/kunstdatabasen/pull/76)
  Updated composer packages

## [1.6.4] - 2023-09-18

* [PR-74](https://github.com/itk-dev/kunstdatabasen/pull/74)
  Fixed issue with serializing dates

## [1.6.3] - 2023-08-25

* [PR-73](https://github.com/itk-dev/kunstdatabasen/pull/73)
  Fixed closing X in admin popups.

## [1.6.2] - 2023-08-20

* [PR-72](https://github.com/itk-dev/kunstdatabasen/pull/72)
  Applied patch to issue with timestampable.

## [1.6.1] - 2023-08-17

* [PR-69](https://github.com/itk-dev/kunstdatabasen/pull/69)
  Fixed image carousels.
  Changed default ordering to by createdAt descending.

## [1.6.0] - 2023-08-10

* [PR-68](https://github.com/itk-dev/kunstdatabasen/pull/68)
  Upgraded to Symfony 6.3.

## [1.5.2] - yyyy-mm-dd

## [1.5.1] - yyyy-mm-dd

## [1.5.0] - yyyy-mm-dd

## [1.4.0] - yyyy-mm-dd

## [1.3.1] - yyyy-mm-dd

## [1.3.0] - yyyy-mm-dd

## [1.2.0] - yyyy-mm-dd

## [1.1.0] - yyyy-mm-dd

## [1.0.0] - yyyy-mm-dd

[Unreleased]: https://github.com/itk-dev/kunstdatabasen/compare/2.0.0...HEAD
[2.0.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.8.1...2.0.0
[1.8.1]: https://github.com/itk-dev/kunstdatabasen/compare/1.8.0...1.8.1
[1.8.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.7.1...1.8.0
[1.7.1]: https://github.com/itk-dev/kunstdatabasen/compare/1.7.1...1.7.1
[1.7.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.8...1.7.0
[1.6.7]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.6...1.6.7
[1.6.6]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.5...1.6.6
[1.6.5]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.4...1.6.5
[1.6.4]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.4...1.6.3
[1.6.3]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.3...1.6.2
[1.6.2]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.2...1.6.1
[1.6.1]: https://github.com/itk-dev/kunstdatabasen/compare/1.6.1...1.6.0
[1.6.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.5.2...1.6.0
[1.5.2]: https://github.com/itk-dev/kunstdatabasen/compare/1.5.1...1.5.2
[1.5.1]: https://github.com/itk-dev/kunstdatabasen/compare/1.5.0...1.5.1
[1.5.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.3.1...1.4.0
[1.3.1]: https://github.com/itk-dev/kunstdatabasen/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/itk-dev/kunstdatabasen/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/itk-dev/kunstdatabasen/releases/tag/1.0.0
