---
hide:
  - navigation
---

# 1Panel Changelog

## Release Notes

### v1.10.35-lts

2026-12-10

!!! note "Bug Fixes"

    - **System**: Fixed an issue that could trigger stored cross-site scripting (XSS) on the system monitoring page.

### v1.10.34-lts

2026-01-05

!!! note "Bug Fixes"

    - Improved the stability of the Markdown editor component

### v1.10.33-lts

2025-12-05

!!! note "Bug Fixes"

    - Fixed the issue where installing the imap extension failed in the PHP 8.4.6 runtime
    - Fixed a data migration issue that occurred in some cases when switching local backup accounts
    - Fixed X-Forwarded-For header bypass allowing forged authorized IPs
    - Fixed login endpoint bypassing captcha verification

### v1.10.32-lts

2025-07-09

!!! note "Bug Fixes"

    - Fixed the issue where GPU configuration was lost when comparing application versions after enabling GPU support
    - Fixed the issue where default client authentication for OneDrive was invalid
    - Fixed the issue where editing an HTTPS image registry would cause Docker to restart by default
    - Fixed console errors on some pages (F12)

### v1.10.31-lts

2025-06-27

!!! note "Improvements"

    - Added PbootCMS extension template for PHP runtime environment
    - Optimized password validation rules for image repositories
    - Added Docker restart prompt when editing HTTP image repositories
    - Added support for riscv64 architecture
    - Added support for procd, OpenRC, and SysVinit

!!! note "Bug Fixes"

    - Fixed the issue of container IP changes after upgrade in Macvlan network mode
    - Fixed occasional syntax highlighting issues in Shell script type scheduled tasks
    - Fixed intermittent errors in displaying backup file sizes in scheduled tasks

### v1.10.30-lts

2025-06-10

!!! note "Improvements"

    - Optimized the prompt messages on some MCP pages.
    - Database settings page now displays current status by default.
    - File editor now supports INI format.
    - Added username attribute to login page's username input field for better password manager compatibility.

!!! note "Bug Fixes"

    - Fixed the issue where parsing errors occurred when source text of reverse proxy websites contained comments.
    - Fixed the issue with abnormal status of MySQL remote access option.
    - Fixed the issue where image usage status was not checked during image cleanup.
    - Fixed the issue with abnormal save prompt messages in file editor under certain scenarios.
    - Fixed the issue where the scroll cursor could not be locked when viewing scheduled task logs under certain scenarios.
    - Fixed the issue with abnormal document link redirection.

### v1.10.29-lts

2025-04-10

!!! note "New Features"

    - DNS account supports West.cn.
    - DNS account supports ClouDNS.
    - Added MCP Server management functionality.

!!! note "Improvements"

    - Optimized panel password validation rules when password complexity verification is disabled.
    - Improved database password and IP permission validation rules.
    - Added support for retaining remote backup files when deleting a schedule.
    - Upgraded SQLite dependency to support building on LoongArch.

!!! note "Bug Fixes"

    - Fixed the issue where parameter labels were not loaded when creating an app in Brazilian Portuguese.
    - Fixed the issue where container terminal connections could fail in certain situations.
    - Fixed the issue where editing a bridge-type container network could fail due to IP conflicts.
    - Fixed the issue where a failure in one backup account schedule task could cause all tasks to fail.
    - Fixed the file management access issue when the default data directory was missing.
    - Fixed the issue where incorrect route annotations appeared in some Swagger documentation comments.

### v1.10.28-lts

2025-03-19

!!! note "Bug Fixes"

    - Fixed the issue where CPU usage spiked after running exit in the container terminal. @ssongliu
    - Fixed some issues with Traditional Chinese translations.
    - Fixed some issues with Simplified Chinese translations.
    - Fixed the issue where the international version license failed to sync properly.

### v1.10.27-lts

2025-03-12

!!! note "New Features"

    - Added SMS alert feature for license expiration.

!!! note "Improvements"

    - Optimized memory usage percentage calculation by excluding cache.
    - Improved the styling of the file download progress bar.
    - Optimized the file editor to better handle long file path display.
    - Default to user-configured unauthenticated page when accessing Swagger without login.

!!! note "Bug Fixes"

    - Fixed the issue with adding read-only storage volumes during container creation.
    - Fixed the issue where CPU usage spiked after running exit in the container terminal.
    - Fixed the issue with incorrect Fail2ban log path configuration.

### v1.10.26-lts

2025-02-26

!!! note "New Features"

    - DNS account supports FreeMyIP.

!!! note "Improvements"

    - GPU monitoring supports CUDA version 11.
    - Optimized the display layout of the model list page in English mode.
    - Added support for forcibly deleting port forwarding rules.
    - API interface IP whitelist now supports IPv6.
    - Optimized some Traditional Chinese translations.
    - When viewing logs, canceling tracking will default to the last line.

!!! note "Bug Fixes"

    - Fixed the issue where the “Temporarily Unavailable” page appeared when refreshing the homepage in certain scenarios.
    - Fixed the issue where the AI proxy enhancement feature encountered certificate parsing errors in certain scenarios.
    - Fixed the issue where models in abnormal status could not be deleted.
    - Fixed the issue where SSL certificates were not correctly reflected when editing the AI proxy enhancement feature.
    - Fixed the issue where data loading errors occurred when editing containers.

### v1.10.25-lts

2025-02-20

!!! note "New Features"

    - Support for Ollama model management.
    - Support for AI proxy enhancement.
    - GPU monitoring feature is now available in the community edition.
    - Released the 1Panel App.

!!! note "Improvements"

    - Support for one-click GPU acceleration configuration for certain applications.
    - Default document settings now support special characters such as underscores.
    - Optimize the slow log loading mechanism of MySQL and MariaDB.
    - Optimized the logic for copying and moving files with the same name.
    - Added a check for existing files with the same name before uploading.

!!! note "Bug Fixes"

    - Fixed the issue where the local application description was not displayed.
    - Fixed the issue where the upgradeable application list layout was distorted in certain scenarios.
    - Fixed the issue of port forwarding deletion failure in complex network environments.
    - Fixed the issue of security entry validation errors.

### v1.10.24-lts

2025-02-10

!!! note "New Features"

    - System language now supports Korean.

!!! note "Improvements"

    - Adapted application categories and installation form fields for multilingual support.
    - Optimized restrictions on special characters in application names.
    - Added function backup support for MySQL and MariaDB database backups.
    - Optimized the style of some tab pages.
    - Improved the display of license types.
    - Unified the response body of API interfaces.
    - Encrypted user passwords for the login interface.
    - Added backend validation for some interfaces.
    - Optimized some Traditional Chinese translations.

!!! note "Bug Fixes"

    - Fixed the issue where the tags field in the application details interface was empty.
    - Fixed the issue where the website reverse proxy configuration could not be deleted in certain scenarios.
    - Fixed the issue where reverse proxy website anti-leech protection did not take effect in certain scenarios.
    - Fixed the issue where deleting complex port forwarding rules caused an error.

### v1.10.23-lts

2025-01-10

!!! note "New Features"

    - DNS accounts now support Rainyun.
    - Added support for configuring API key expiration.
    - System language now supports Malay.
    - System language now supports Japanese.
    - System language now supports Brazilian Portuguese.
    - System language now supports Russian.
    - Pro features are now available for the international version.

!!! note "Improvements"

    - Optimized the overall layout of the Overview page.
    - Improved the display of the status bar tooltip buttons when zooming the website.
    - Optimized the global configuration of OpenResty.
    - Enhanced the default configuration for reverse proxy caching.
    - Updated default PHP extensions.
    - Improved the prompt messages when deleting container images.
    - Added support for firewall port forwarding in complex network environments.
    - Optimized the FTP synchronization feature.
    - Enhanced the display of task execution cycles in scheduled tasks.
    - Improved the display of login addresses in system login logs.
    - Panel aliases now support the use of common special characters.
    - Added support for saving custom themes.
    - Improved Traditional Chinese translations.
    - Enhanced the vertical centering of the system version in the bottom-right corner.
    - Refined the Swagger API definitions.
    - Added support for asynchronously retrieving backup file sizes.

!!! note "Bug Fixes"

    - Fixed an issue where multiple applications of the same type failed to restart when the application name contained uppercase letters.
    - Fixed a problem where PostgreSQL database backups failed when the password contained certain special characters.
    - Fixed the missing log background color on the image pull page.
    - Fixed an issue where the firewall status could not be retrieved in certain scenarios.
    - Fixed a pagination error in the backup list.
    - Fixed an issue where access through an outdated security entry point was allowed.
    - Fixed a problem where the panel failed to load properly when accessed through Cloudflare CDN after enabling the security entry point.
    - Fixed an issue where API documentation was accessible anonymously.
    - Fixed missing response types in Swagger API endpoints.
    - Fixed an issue where the language switching function in the demo environment did not work correctly.

### v1.10.22-lts

2024-12-18

!!! note "New Features"

    - Added .NET runtime environment.
    - Added API interface functionality.
    - Added custom notification phone number feature for SMS alerts.
    - Added custom sending time period feature for SMS alerts.

!!! note "Improvements"

    - Optimized the layout of operation buttons for installed applications.
    - Enhanced the error_log configuration for websites.
    - Improved the style of password operation buttons in database connection information.
    - Refined unauthenticated settings to enhance system security.
    - Added 444 and 500 responses to unauthenticated settings.
    - Improved English translations.
    - Optimized the layout of some pages in the English version.
    - Added multi-language support for the installation script.
    - Added support for Brazilian Portuguese in the installation script.

!!! note "Bug Fixes"

    - Fixed the issue where CPU and memory limit warnings were missing when editing installed applications.
    - Fixed the issue where switching PHP versions in the PHP runtime environment caused display anomalies.
    - Fixed the issue where logs were continuously requested after closing the log interface.
    - Fixed the issue where Podman could not create websites in the PHP runtime environment.
    - Fixed the issue where DNS accounts could not be deleted after updating certificate validation methods.
    - Fixed the typo in CloudDNS.
    - Fixed the issue where PostgreSQL database backups failed in certain scenarios.
    - Fixed the issue where adding a remote PostgreSQL database failed when the password contained special characters.
    - Fixed the issue where errors occurred in the Compose console during editing.
    - Fixed the issue where container command parsing failed in certain scenarios.
    - Fixed the issue where keyboard shortcuts for comments in the Compose editor were incorrect.
    - Fixed the issue where the server port forwarding feature did not work in some scenarios.
    - Fixed the issue where the certificate was not updated promptly after being renewed with HTTPS enabled on the panel.
    - Fixed the issue where firewall rules were not updated after changing the 1Panel system port.

### v1.10.21-lts

2024-11-20

!!! note "New Features"

    - Added support for CloudDNS as a DNS provider.
    - Added support for Volcano Engine as a DNS provider.
    - Added support for customizing theme colors.
    - Added support for syncing proxy server configurations to Docker.

!!! note "Improvements"

    - Collapsed the status bar by default when there are too many disks displayed.
    - Prohibited deleting the 1Panel installation directory from the file list.
    - Improved the notification message for unsupported nftables in firewall port forwarding.
    - Ignored application recovery failures during snapshot restoration.
    - Limited backup imports for websites, applications, and databases to single-file uploads.
    - Optimized the color scheme for the dark theme.

!!! note "Bug Fixes"

    - Fixed an issue where the installation status remained incomplete due to extended application image pull times.
    - Fixed an issue where editing container image repositories failed in certain scenarios.
    - Fixed an issue where container deletion failed when the orchestration path was empty.
    - Fixed an issue where switching remote databases failed.
    - Fixed an issue where saving port forwarding rules failed during editing.
    - Fixed an issue where Pure-FTPd had slow upload speeds.
    - Fixed incorrect logging in some operation logs.
    - Fixed a flickering issue on the page when clearing website logs.
    - Fixed an issue where SSL certificate information for the panel could not be retrieved in certain scenarios.
    - Fixed inconsistent status code responses for unauthorized settings.
    - Fixed an issue where the left menu disappeared after closing the browser directly in full-screen mode.

