# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.5] - 2026-12-23

### Changed

- `timeout` of the `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp` and `phare_uptime_monitor_icmp` resources has a minimum of 5000 milliseconds, up from 1000.

## [1.2.4] - 2026-12-10

### Changed

- `body` in the `request` block of the `phare_uptime_monitor_http` resource accepts up to 2048 characters, up from 500.

## [1.2.3] - 2026-11-29

### Added

- `access_identity_provider` parameter on the `phare_uptime_status_page` resource, to let members of the organization sign in to private status pages with Phare.
- `access_identity_provider` computed attribute on the `phare_uptime_status_page` and `phare_uptime_status_pages` data sources.

### Changed

- `url` of the `phare_integration_outgoing_webhook` resource accepts up to 2048 characters, up from 250.

## [1.2.2] - 2026-11-29

### Added

- `phare_uptime_heartbeat` resource.
- `phare_uptime_heartbeat` and `phare_uptime_heartbeats` data sources.
- `uptime/heartbeat` component type on the `phare_uptime_status_page` resource.
- `uptime.heartbeat.created` and `uptime.heartbeat.deleted` events on the `phare_alert_rule` resource.
 
## [1.2.1] - 2026-11-16

### Deprecated

- `monitor` incident type in the `event_settings` of the `phare_alert_rule` resource, renamed to `automatic`.

## [1.2.0] - 2026-11-09

### Added

- `secret` parameter on the `headers` of the `phare_uptime_monitor_http` resource, to encrypt the header value.
- `user_agent_secret_enabled` and `headers.secret` computed attributes on the `phare_uptime_monitor` and `phare_uptime_monitors` data sources.

### Changed

- **Breaking:** the Phare API no longer returns `user_agent_secret` and secret header values, they are now kept from the state. Earlier versions show a diff on every plan and must be upgraded.
- **Breaking:** header values of the `phare_uptime_monitor_http` resource are sensitive.

### Deprecated

- `user_agent_secret` on the `phare_uptime_monitor` and `phare_uptime_monitors` data sources, always null.

## [1.1.1] - 2026-10-25

### Security

- Updated Go requirement to 1.27.3 to pick up standard library security fixes.

## [1.1.0] - 2026-10-25

### Added

- `display_name` parameter on the `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp` and `phare_uptime_monitor_icmp` resources, the public name of the monitor on status pages.
- `display_name` computed attribute on the `phare_uptime_monitor` and `phare_uptime_monitors` data sources.

### Removed

- **Breaking:** `display_name` on the `components` of the `phare_uptime_status_page` resource and data sources, as the display name now belongs to the monitor and applies to every status page showing it. 

## [1.0.0] - 2026-10-11

### Added

- `phare_integration_email`, `phare_integration_ilert`, `phare_integration_ntfy`, `phare_integration_outgoing_webhook`, `phare_integration_pushover` and `phare_integration_sms` resources to manage integrations.

### Changed

- First stable release, version constraints such as `~> 0.0.1` do not include it and must be updated to `~> 1.0`.
- **Breaking:** `border` is required in the `light` and `dark` theme blocks of the `phare_uptime_status_page` resource, like the other theme colors. Add it to existing `theme` blocks, the previous default colors are `#e5e5e5` for `light` and `#3f3f46` for `dark`.

### Fixed

- The border color of status pages with a `theme` block was reset to its default on every apply, as the provider did not send it.
- Invalid examples in the documentation of the `phare_alert_rule` and `phare_uptime_status_page` resources, and of the `phare_integration`, `phare_project` and `phare_uptime_monitor` data sources.

## [0.0.19] - 2026-10-11

### Added

- `SECURITY.md` describing how to privately report vulnerabilities.

### Security

- Upgraded `github.com/cloudflare/circl` to v1.6.5, `google.golang.org/grpc` to v1.84.0, and `github.com/ProtonMail/go-crypto` to v1.5.2 to address known CVEs.
- Updated Go requirement to 1.27.2 to pick up standard library security fixes.


## [0.0.18] - 2026-10-10

### Fixed

- Retry requests that the API rate limits (429), after the `Retry-After`, up to 5 times.


## [0.0.17] - 2026-10-07

### Added

- `tags` parameter on the `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp`, `phare_uptime_monitor_icmp`, and `phare_uptime_status_page` resources.
- `tags` computed attribute on the `phare_uptime_monitor`, `phare_uptime_monitors`, `phare_uptime_status_page`, and `phare_uptime_status_pages` data sources.
- `tags` filter on the `phare_uptime_monitors` and `phare_uptime_status_pages` data sources.
- Missing documentation examples for the `phare_user` and `phare_users` data sources.

### Fixed

- `id` is now a required argument on the `phare_user`, `phare_uptime_monitor`, `phare_uptime_status_page`, and `phare_alert_rule` data sources.


## [0.0.16] - 2026-09-30

### Added

- `phare_uptime_monitor_icmp` resource to manage ICMP ping uptime monitors.
- Support for `<project_scope>/<id>` import syntax on `phare_uptime_monitor_icmp`, `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp`, `phare_uptime_status_page`, and `phare_alert_rule` when using organization-scoped API keys.

### Fixed

- Changing `project_scope` now forces resource replacement across `phare_uptime_monitor_icmp`, `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp`, `phare_uptime_status_page`, and `phare_alert_rule`, preventing invalid update requests targeting IDs from the previous project.

## [0.0.15] - 2026-09-13

### Added

- `phare_uptime_status_page` resource and data sources now support the `show_response_times` parameter
- `phare_uptime_status_page` resource and data sources now support the `display_name` parameter for monitor components

## [0.0.14] - 2026-09-12

### Added

- Early parameter validation to prevent apply errors across all resources (`phare_project`, `phare_uptime_monitor_http`, `phare_uptime_monitor_tcp`, `phare_uptime_status_page`, and `phare_alert_rule`).

### Changed

- Updated Go requirement to 1.27.

## [0.0.13] - 2026-08-14

### Fixed

- `phare_uptime_monitor_http` and `phare_uptime_monitor_tcp` can now be imported with `terraform import`.

## [0.0.12] - 2026-07-31

### Added

- `phare_uptime_status_page` now supports the `uptime/group` component type.

## [0.0.11] - 2026-07-27

### Fixed

- Improve multi-part form parsing logic to preserve status page components ordering 

## [0.0.10] - 2026-05-31

### Changed

- Updated the `phare_uptime_status_page` resource default document theme with new values

## [0.0.9] - 2026-05-17

### Added

- `phare_uptime_status_page` now supports the `access_ips`, `access_token` and `access_password` parameters

## [0.0.8] - 2026-04-10

### Added

- `phare_uptime_monitor_tcp` and `phare_uptime_monitor_tcp` now support the `region_threshold` parameter

## [0.0.7] - 2026-03-27

### Added

- `phare_uptime_status_page` resource now supports logo and favicon file uploads via new attributes:
  - `logo_light` - Path to light theme logo image file (jpeg/png/svg)
  - `logo_dark` - Path to dark theme logo image file (jpeg/png/svg)
  - `favicon_light` - Path to light theme favicon file (png/svg)
  - `favicon_dark` - Path to dark theme favicon file (png/svg)

### Changed

- `components` attribute is now required for the `phare_uptime_status_page` resource

## [0.0.6] - 2026-03-14

### Changed

- Fix resource validation when using project-scoped API keys
- Add acceptance tests for project-scoped API keys

## [0.0.5] - 2026-03-06

### Changed

- Documentation updates

## [0.0.4] - 2026-03-06

### Added

- `uptime_status_page_resource` now support the `color_scheme` and `theme` properties

### Changed

- Added string trimming to avoid state mismatch
- Update `uptime_monitor_tcp_resource` schema to nested block
- Update `uptime_monitor_http_resource` schema to nested block
- Update `project_resource` schema to nested block
- Update `uptime_status_page_resource` schema to nested block
- Improve and update documentation

## [0.0.3] - 2026-02-22

### Changed

- Updated documentation
- Updated development tooling

## [0.0.2] - 2026-02-22

### Changed

- Code linting

## [0.0.1] - 2026-02-22

### Added

- Initial release
