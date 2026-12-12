# Changelog

All notable changes to this image will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Image tags follow the pattern `php{PHP_VERSION}-{MAJOR}.{MINOR}.{PATCH}`.

## [Unreleased]

### Changed
- The publish workflow runs only on a `php*` tag push, and that one build publishes `php8.4-X.Y.Z`, `php8.4-latest`, and `latest`. A push to `main` started a second build that also published `latest`, so `latest` ended up with a different digest from the versioned tags whenever the `main` run finished last. The workflow now sets `flavor: latest=false`, because `latest=auto` adds `latest` to every `type=match` tag, and it adds `latest` through a `type=raw` rule that applies only to `php*` tag refs (`.github/workflows/docker-publish.yml`, `README.md`).

## [php8.4-1.2.4] - 2026-12-12

### Security
- Rebuilt on the `wordpress:php8.4-fpm-alpine` base, which now ships PHP 8.4.28 on Alpine 3.25.0 with WordPress 7.2. XDebug stays at 3.5.3, and the Dockerfile is unchanged. [PHP 8.4.28](https://www.php.net/ChangeLog-8.php#8.4.28) fixes 14 CVEs, and these include:
  - PHP-FPM request smuggling through an unread request body (CVE-2026-129289)
  - a PHP-FPM epoll use-after-free that can lead to local privilege escalation (CVE-2026-129291)
  - an XSS in the PHP-FPM status page (CVE-2026-129292)
  - three session bugs, two of which can lead to remote code execution (CVE-2026-126714, CVE-2026-115560, CVE-2026-129481)
- WordPress 7.2 contains the security fixes from [WordPress 7.1.4](https://wordpress.org/news/2026/10/wordpress-7-1-4/) and [WordPress 7.1.5](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/). The 7.1.5 fixes include an unauthenticated privilege escalation through Template Part block attributes that can lead to remote code execution, and two SQL injections.

### Changed
- Updated the pinned actions in the publish workflow (`.github/workflows/docker-publish.yml`):
  - `docker/setup-buildx-action` v4.3.0 to v4.4.1
  - `docker/login-action` v4.6.0 to v4.8.0
  - `docker/build-push-action` v7.3.0 to v7.4.0

## [php8.4-1.2.3] - 2026-10-21

### Security
- Rebuilt on the `wordpress:php8.4-fpm-alpine` base, which now ships PHP 8.4.27. [PHP 8.4.27](https://www.php.net/) fixes CVE-2026-109618 and CVE-2026-109619, two remote code execution bugs that affect PHP-FPM. WordPress stays at 7.1.3, Alpine at 3.24.2, and XDebug at 3.5.3, and the Dockerfile is unchanged.

## [php8.4-1.2.2] - 2026-10-14

### Changed
- Rebuilt on the `wordpress:php8.4-fpm-alpine` base, which now ships WordPress 7.1.3 on PHP 8.4.26 and Alpine 3.24.2, with `apk upgrade` re-applied for the latest Alpine security patches. XDebug stays at 3.5.3, and the Dockerfile is unchanged.
- The `php8.4-1.2.1` tag was never pushed, so `php8.4-latest` stayed on the `php8.4-1.2.0` build while `latest` moved to the 1.2.1 commit. This release publishes `latest`, `php8.4-latest`, and `php8.4-1.2.2` from one commit, and the README release steps now push `main` and the tag in one command (`README.md`).

## [php8.4-1.2.1] - 2026-09-13

### Changed
- Rebuilt on the `wordpress:php8.4-fpm-alpine` base, which now bundles WordPress 7.1 (up from 7.0) on PHP 8.4.25 and Alpine 3.24.1, with `apk upgrade` re-applied for the latest Alpine security patches. XDebug stays at 3.5.3, and the Dockerfile is unchanged.
- Pinned every action in the publish workflow to a release commit SHA, since a tag or branch reference can be moved to different code after it is reviewed:
  - `actions/checkout` v4 to v7.0.1
  - `docker/setup-buildx-action` v3 to v4.3.0
  - `docker/login-action` v3 to v4.6.0
  - `docker/metadata-action` v5 to v6.2.0
  - `docker/build-push-action` v6 to v7.3.0
  - `snyk/actions/docker` from the `master` branch to v1.0.0

## [php8.4-1.2.0] - 2026-07-05

### Changed
- Security rebuild on the `wordpress:php8.4-fpm-alpine` base (Alpine 3.24.1, PHP 8.4.23), re-applying `apk upgrade` to clear the latest base-image CVEs flagged by Snyk. WordPress remains at 7.0.
- Updated XDebug 3.4.7 → 3.5.3.

## [php8.4-1.1.1] - 2026-06-11

### Changed
- Security rebuild on the updated `wordpress:php8.4-fpm-alpine` base (now Alpine 3.24, up from 3.23). `apk upgrade` clears 41 base-image CVEs flagged by Snyk — including a High in `libxml2` (Type Confusion) plus issues in `openssl`, `imagemagick`, `libcurl`, and `libpng`. No Dockerfile change.

## [php8.4-1.1.0] - 2026-06-11

### Changed
- Rebuilt on `wordpress:php8.4-fpm-alpine`, now bundling WordPress 7.0 (up from 6.9.4), with `apk upgrade` re-applied for the latest Alpine security patches.
- Updated XDebug 3.4.2 → 3.4.7.

## [php8.4-1.0.0] - 2026-04-30

### Added
- Initial release based on `wordpress:php8.4-fpm-alpine`
- `apk upgrade` applied at build time to patch known CVEs
- XDebug 3.4.2 installed (configuration left to per-project Dockerfiles)
