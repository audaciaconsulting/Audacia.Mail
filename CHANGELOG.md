# Changelog

## 1.4.8 - 2026-12-29
- Removed redundant reference to transient package System.Security.Cryptography.Pkcs.
- Updated Microsoft.Extensions.DependencyInjection to version 10.0.16.
- Updated Microsoft.Extensions.DependencyInjection.Abstractions to version 10.0.16.
- Updated Microsoft.Extensions.Http to version 10.0.16.
- Updated System.Net.Http.Json to version 10.0.16.
- Updated System.Text.Json to version 10.0.16.

## 1.4.7 - 2026-11-24

### Fixed

- Fixed an existing bug where BCC recipients could be visible.

## 1.4.6 - 2026-11-23

### Changed

- Updated Microsoft.Extensions.DependencyInjection.Abstractions to version 10.0.15.
- Updated Microsoft.Extensions.Http to version 10.0.15.
- Updated System.Net.Http.Json to version 10.0.15.
- Updated System.Text.Json to version 10.0.15.
- Updated System.Security.Cryptography.Pkcs to version 10.0.15.
- Resolved one `using` statement `warning as error` in Audacia.Mail project.

## 1.4.5 - 2026-11-02

### Added

- No new functionality added

### Changed

- Updated MailKit dependency to 4.18.2.
- Updated System.Security.Cryptography.Pkcs dependency to version 10.0.14.
- Updated Microsoft.Extensions.DependencyInjection.Abstractions to version 10.0.14.
- Updated Microsoft.Extensions.Http to version 10.0.14.
- Updated System.Net.Http.Json to version 10.0.14.
- Updated System.Text.Json to version 10.0.14.
- Updated Swashbuckle.AspNetCore to version 10.3.1.

## 1.4.4 - 2026-10-14

### Added

- No new functionality added

### Changed

- Updated MailKit dependency to 4.18.1.
- Updated System.Security.Cryptography.Pkcs dependency to 10.0.13.
- Updated Microsoft.Extensions.DependencyInjection.Abstractions to 10.0.13.
- Updated Microsoft.Extensions.Http to 10.0.13.
- Updated System.Net.Http.Json to 10.0.13.
- Updated System.Text.Json to 10.0.13.
- Updated Swashbuckle.AspNetCore to 10.3.0.

## 1.4.3 - 2026-10-05

### Added

- No new functionality added

### Changed

- Updated Mailkit dependency to 4.18.0.
- Updated Microsoft.Extensions.DependencyInjection.Abstractions dependency to 10.0.12.
- Updated Microsoft.Extensions.Http dependency to 10.0.12.
- Updated System.Net.Http.Json dependency to 10.0.12.
- Updated System.Text.Json dependency to 10.0.12.
- Updated Swashbuckle.AspNetCore dependency to 10.2.3.

## 1.4.2 - 2026-05-12

### Added

- No new functionality added

### Changed

- Updated Mailkit dependency to 4.16.0 to address security vulnerabilities.

## 1.4.1 - 2026-03-18

### Added

- No new functionality added

### Changed

- Updated Mailkit dependency to address security vulnerabilities.

## 1.4.0 - 2026-02-09

### Added

- No new functionality added

### Changed

- Upgraded test apps to target net10.0.
- Updated dependencies including Audacia.CodeAnalysis, MailKit, Swashbuckle, and related Microsoft.Extensions packages.

### Fixed

- Dispose MailKit MimeMessage after sending to avoid resource leaks.
- Throw a clear error when required SmtpOptions configuration is missing.

## 1.3.5 - 2024-11-21

### Added

- No new functionality added

### Changed

- No functionality changed

### Fixed

- Updated vulnerable dependencies ([#7](https://github.com/audaciaconsulting/Audacia.Mail/pull/7))

## 1.3.4 - 2024-09-19

### Added

- Bcc functionality added for SendGrid client.

## 1.3.1 - 2024-07-03

### Added

- No new functionality added

### Changed

- Added support for passing in the host to the MailTrapClient ([20c88b7](https://github.com/audaciaconsulting/Audacia.Mail/pull/4/commits/20c88b7d4563a76b102e081fc988b18880419f94))

## 1.3.0 - 2024-04-25

### Added

- No new functionality added

### Changed

- Upgraded SendGrid to version 9.29.3 ([c6d6a11](https://github.com/audaciaconsulting/Audacia.Mail/pull/2/commits/c6d6a11107c5354486d65b99fe102096cffe1c07))
