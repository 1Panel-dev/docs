---
hide:
  - navigation
---

# 1Panel Changelog

## Release Notes

### v2.6.1

2026-12-15

!!! note "New Features"

    - **Websites**: Added support for custom package mirrors when building OpenResty modules
    - **Terminal**: Users can now connect to a server directly from the host list
    - **Cron**: Added a choice of compression formats for directory backups, log backups, and website log rotation

!!! note "Improvements"

    - **App Store**: Administrators can now include child nodes when manually syncing the remote app catalog on the primary node
    - **App Store**: When installing an app or creating a runtime, users can click its status in the list to view the task log
    - **App Store**: Organized the settings page into functional groups
    - **App Store**: The panel now shows how many apps and runtimes must be removed before switching custom repositories
    - **Models**: Improved resource usage reporting in the vLLM deployment list
    - **Agents**: Users can now view and edit installation parameters from the agent list
    - **Database**: Improved validation and guidance for MySQL database names and usernames
    - **Containers**: Improved image update checks and status messages when a registry is unavailable
    - **Containers**: The Compose project list can now be sorted by name, creation time, or status
    - **Containers**: Improved container resource usage reporting in Compose project details

!!! note "Bug Fixes"

    - **App Store**: Fixed an issue that hid some AI apps from the Installed and Updates lists
    - **App Store**: Fixed issues starting, stopping, and restarting multi-node vLLM deployments on GB10 systems
    - **Models**: Fixed missing usage data for some Intel integrated GPUs
    - **Websites**: Fixed a false domain mismatch warning when creating a site with a wildcard certificate
    - **Containers**: Fixed lost drafts and stale container status after starting, stopping, or restarting a Compose project
    - **Terminal**: Fixed incorrect sorting of IPv4 addresses in the host list

### v2.6.0

2026-12-10

!!! note "New Features"

    - **Models**: Added chat to model services
    - **DNS Management**: Added DNS record management for existing Cloudflare, Alibaba Cloud, Tencent Cloud, and AWS Route 53 accounts
    - **Database**: Added user management for PostgreSQL
    - **Virtual Machines**: Added support for attaching data disks when creating a virtual machine
    - **Network Management**: Added host network management
    - **Cron**: Scripts in the script library can now run on multiple nodes at once
    - **Multi-Node**: Added automatic setup of passwordless SSH when adding a panel node
    - **Resource Sync**: Added batch distribution of files and directories to multiple nodes
    - **Application High Availability**: Added database cluster backup, restore, and backup record management

!!! note "Improvements"

    - **Overview**: Removed deleted container bridges from the network interface list in traffic monitoring
    - **App Store**: Current and target configurations can now be compared before upgrading, even if the installed version is no longer listed
    - **Models**: Improved shared GPU memory detection on NVIDIA Thor and isolated GPU monitoring failures so they no longer affect other devices
    - **Models**: Model services now support provider-specific account types. Users can fetch model lists automatically or maintain them manually
    - **Models**: vLLM now supports four-node GB10 clusters with a choice of nodes and communication addresses. Improved recipe parameter selection and startup wait times for multi-node deployments
    - **Models**: Added a dedicated standard vLLM image for Qwen4. GB10 deployments now support Qwen3.8 and use updated defaults for DeepSeek V4.1 Flash 1017
    - **Models**: vLLM instances now support configurable shared memory and notes. Improved configuration loading, previews, and log access
    - **Agents**: Added the missing MiniMax M4 model capabilities to the OpenClaw configuration
    - **Websites**: Creating a PHP site preserves its existing index file. When converting between static and PHP sites, users can choose whether to generate a default index file
    - **Websites**: Added drag-and-drop ordering in the site list and a site switcher with search on the settings page
    - **Websites**: When creating a site on a nonstandard port, users can allow that port through the firewall
    - **Websites**: HTTPS redirects can now use port 443 or the HTTPS port configured in OpenResty
    - **Websites**: Binding a certificate now highlights site domains it does not cover
    - **Websites**: Added batch runtime switching for PHP sites and batch conversion of static sites to PHP
    - **Websites**: Reverse proxies now support backend port connectivity checks and batch cache clearing
    - **Certificates**: Certificates can now be uploaded while OpenResty is stopped
    - **Runtime**: PHP builds now show progress in real time and continue after individual extension installation failures, listing the failed extensions
    - **Database**: Added support for PostgreSQL 19
    - **Database**: Rollback backups are now retained if both restore and rollback fail. PostgreSQL rollbacks also restore permissions
    - **Containers**: Added an option to force an image pull before rebuilding a Compose project
    - **File Browser**: SSH-related files can now be viewed and downloaded
    - **File Browser**: The context menu now supports copying, cutting, compressing, changing permissions, and deleting files in batches. Archive extraction now offers a choice of whether to overwrite existing files
    - **File Browser**: Improved file list loading for large directories
    - **Monitoring**: Monitoring data covering long periods can now be exported in batches
    - **Terminal**: Saving a host connection can now set up passwordless SSH automatically
    - **Terminal**: The host list now supports filtering by username, sorting by IP address or port, and choosing which columns to show and in what order
    - **Cron**: Websites can now be started and stopped on a schedule or backed up by group. Group backups automatically include newly added sites
    - **Cron**: Run history now shows how many scheduled runs were skipped while the previous run was still active
    - **Toolbox**: Fail2ban now supports switching SSH detection modes and better recognizes failed logins on Debian 13 and the UFW firewall
    - **Multi-Node**: The node list and overview now show GPU models and memory usage. The overview also supports renaming nodes and switching between available nodes
    - **Website Monitoring**: Request logs and CSV exports now show the domain that visitors accessed
    - **Resource Sync**: PHP extension templates and certificates can now be synchronized to multiple nodes in batches
    - **Application High Availability**: Added support for changing the cluster administrator password and repairing credentials after a failed password change
    - **Panel Settings**: Synchronization now preserves manually imported panel HTTPS certificates
    - **System**: Strengthened local API token validation and page content escaping, and updated dependencies with known security issues
    - **System**: Deletion dialogs now display resource names and can fill in the confirmation text with one click

!!! note "Bug Fixes"

    - **App Store**: Fixed the app list failing to load when an upgrade template lacked the installed service
    - **App Store**: Fixed installed version information being lost after an offline App Store sync
    - **App Store**: Fixed Redis service address resolution and incorrect restart policy assignment in multi-service apps
    - **Models**: Fixed Intel vLLM upgrades failing when the image build tag changed
    - **Models**: Fixed model service verification results not being saved
    - **Agents**: Fixed DeepSeek Harness and OctoP opening the wrong page when launched after installation from the App Store
    - **Agents**: Fixed OpenClaw failing to recognize OpenRouter models
    - **Agents**: Fixed incorrect model service status detection and loss of account types during batch agent installation
    - **Websites**: Fixed backup failures for sites using a local PHP runtime
    - **Websites**: Fixed parsing of addresses containing variables in braces in Nginx configurations
    - **Websites**: Fixed an issue that could expose source code or disable password protection in protected directories when switching PHP versions
    - **Runtime**: Fixed live logs stopping after Java restarts and large runtime logs downloading as empty files or opening slowly in the preview
    - **Database**: Fixed the Redis terminal creating duplicate client containers and connection failures when switching instances
    - **File Browser**: Prevented copied or cut files from overwriting themselves when pasted back into their original location
    - **Firewall**: Fixed the port forwarding page failing to open on systems using nftables
    - **Cron**: Fixed a scheduling issue that prevented imported tasks from running after they were configured and enabled
    - **Toolbox**: Fixed an issue that disabled scheduled scan rules when the virus scan page was opened without clamdscan installed
    - **Toolbox**: Fixed changes to the Fail2ban ban duration overwriting incremental ban settings
    - **Multi-Node**: Fixed false missing-license warnings when switching to a Community Edition node and licenses becoming unbound when editing a node
    - **Log Audit**: Fixed live website log tracking stopping after the logs were cleared
    - **Panel Settings**: Fixed custom webhooks such as WxPusher failing to save because successful test responses were treated as failures
    - **Panel Settings**: Fixed incorrect panel service file permissions after reverting from Enterprise Edition to Community Edition

### v2.5.1

2026-11-12

!!! note "New Features"

    - **Models**: Added support for connecting external vLLM instances and including them in Overview monitoring

!!! note "Improvements"

    - **Models**: Improved the GPU group card layout with topology-based sorting
    - **Models**: Improved the vLLM deployment list and disabled the image pull option by default

!!! note "Bug Fixes"

    - **Models**: Fixed abnormal custom image synchronization for vLLM and unexpected default image resets when switching versions
    - **Models**: Fixed version matching errors during vLLM deployment and upgrades on GB10 dual-node setups
    - **MCP Management**: Fixed installation failures caused by a nonexistent default image version
    - **Multi-Node**: Fixed prerelease version detection errors during node upgrades

### v2.5.0

2026-11-11

!!! note "New Features"

    - **Overview**: Added GPU status views and vLLM token throughput monitoring
    - **Overview**: Added support for multiple directory shortcuts
    - **Models**: Completely rebuilt GPU management
    - **Models**: Completely rebuilt vLLM management
    - **Models**: Completely rebuilt model services
    - **Agents**: Added support for DeepSeek Harness and OctoP
    - **MCP Management**: Added 1Panel MCP service management
    - **Websites**: Added reverse proxy timeout configuration in performance tuning
    - **Certificates**: Added support for pushing issued certificates to multiple local directories at once
    - **Certificates**: Added support for importing self-signed root certificates
    - **Containers**: Added support for batch file uploads to container directories
    - **Containers**: Added container image update detection and status indicators
    - **Containers**: Added support for batch upgrades in the container list
    - **Containers**: Added support for searching remote images on Docker Hub
    - **Containers**: Added a switch for NVIDIA GPU runtime configuration
    - **Virtual Machines**: Added virtual machine management support for Community Edition users
    - **Cron**: Added support for setting the User-Agent header in URL access tasks
    - **Multi-Node**: Added support for installing and upgrading nodes using existing installation packages
    - **Ops Report**: Added operations report support for Professional Edition users
    - **Resource Sync**: Added support for synchronizing PHP extension templates across nodes

!!! note "Improvements"

    - **App Store**: Added support for including child nodes in local app synchronization
    - **App Store**: Added independent configuration and enable/disable controls for the image prefix
    - **App Store**: Reduced resource requests during App Store synchronization
    - **Agents**: Updated the MiniMax Flash model list and default configuration
    - **Agents**: Updated the default DeepSeek model name
    - **Websites**: Improved status messages for Brotli settings that have not yet taken effect
    - **Runtime**: Updates now wait for image pulls to finish before stopping existing containers
    - **Database**: Unified database username and password validation rules
    - **Containers**: Added sorting by creation time and restored the default order when sorting is cleared
    - **Containers**: Reduced prolonged loading of the container list
    - **File Browser**: Improved Esc key and cancel handling during file renaming
    - **File Browser**: Strengthened source validation for sensitive file operations and source tracking in history records
    - **Terminal**: Improved border display for terminal shortcuts in dark mode
    - **Multi-Node**: Improved SFTP upload speed between nodes
    - **Multi-Node**: Extended the retry period for node data synchronization
    - **Interface Settings**: Unified task log and deletion confirmation dialogs
    - **Interface Settings**: Updated the Enterprise Edition login page background
    - **Log Audit**: Improved client IP logging and login information retention when using trusted proxies
    - **Panel Settings**: Added support for deleting revoked API keys
    - **Panel Settings**: Improved certificate validation for backup storage and HTTPS proxies with support for custom CA certificates
    - **System**: Standardized table tooltips to appear below the corresponding content
    - **System**: Increased the maximum number of items per page and improved responsive table layouts
    - **System**: Strengthened access restrictions on expired sessions and credential use
    - **System**: Improved TLS certificate validation for external resource requests
    - **System**: Upgraded Markdown and HTML parsing dependencies

!!! note "Bug Fixes"

    - **App Store**: Fixed numeric passwords starting with "+" or "-0" being altered during app installation or parameter changes
    - **App Store**: Fixed environment variable values being altered during app upgrades
    - **App Store**: Fixed apps being unable to upgrade from unlisted versions
    - **App Store**: Fixed app icon redirect errors when accessing through a node proxy
    - **App Store**: Fixed app resource cache refresh errors and incorrect PHP runtime version options
    - **Agents**: Fixed missing module errors and QR codes not appearing during Hermes WeChat channel setup
    - **Agents**: Fixed Feishu plugin compatibility issues after OpenClaw upgrades while preserving legacy Feishu configuration
    - **Websites**: Fixed PHP runtime changes not being synchronized to subsites
    - **Runtime**: Fixed runtime project terminals reporting missing containers and failing to connect
    - **Database**: Fixed management tool links not using the app's custom web access URL
    - **Containers**: Fixed search filters being lost when returning to the list after editing a container
    - **Containers**: Fixed log cleanup failures for app instance names containing uppercase letters
    - **File Browser**: Fixed file renaming directly overwriting existing files with the same name
    - **File Browser**: Fixed downloaded files potentially being saved outside the selected directory
    - **File Browser**: Fixed argument injection in tar compression commands
    - **Terminal**: Fixed automatically generated terminal keys not displaying correctly after adding a node and SSH passwords still being required to connect
    - **Cron**: Fixed script library synchronization using an outdated resource cache
    - **WAF**: Fixed errors when opening website settings and basic APIs being blocked on Community Edition child nodes
    - **Website Monitoring**: Fixed request log statistics errors
    - **Log Audit**: Fixed operation logs showing resource IDs instead of names when switching website PHP versions or deleting PHP runtimes
    - **Panel Settings**: Fixed panel access failures after re-enabling the security entrance
    - **Panel Settings**: Fixed backup account searches by name
    - **System**: Fixed password changes through 1pctl not following password complexity settings
    - **System**: Fixed time synchronization moving the system clock back by one hour during the repeated time period after daylight saving time ends

### v2.4.2

2026-10-30

!!! note "Bug Fixes"

    - **System**: Disabled MPTCP by default to mitigate a Linux kernel remote code execution vulnerability (CVE-2026-98432)

### v2.4.1

2026-10-22

!!! note "Bug Fixes"

    - **System**: Upgraded Go to 1.27.3 to fix the crypto/x509 security vulnerability (CVE-2026-111943)

### v2.4.0

2026-10-20

!!! note "New Features"

    - **Models**: Added vLLM monitoring with real-time metrics, request analysis charts, and history
    - **Certificates**: Added Netcup as a DNS provider
    - **Containers**: Added support for uploading local files when importing images
    - **Monitor**: Added monitoring data export
    - **Firewall**: Added an IPv6 support switch, along with rule reset backup and startup restore
    - **Cron**: Added success alerts for scheduled tasks and improved alert content
    - **Virtual Machine Management**: Added Windows VirtIO driver installation guidance
    - **Virtual Machine Management**: Added VM disk management and offline expansion

!!! note "Improvements"

    - **Overview**: Optimized disk information collection and query performance
    - **Overview**: Optimized default chart styles and theme adaptation on the homepage
    - **Agents**: Optimized the Hermes Agent version upgrade logic
    - **Models**: Improved vLLM monitoring with real-time metrics, historical request statistics, and page layout
    - **GPU Monitoring**: Improved native monitoring for GPU, NPU, and XPU
    - **Websites**: Adjusted the order of certificate and private key fields when uploading certificates
    - **Certificates**: Certificate requests now default to the key algorithm of the ACME account
    - **Certificates**: Improved the certificate deletion flow, with delete-and-revoke support for ACME certificates
    - **Database**: Redis remote database terminals now run as background tasks
    - **Containers**: Improved log output when pulling images
    - **Containers**: Improved container log text
    - **Monitor**: Optimized monitoring queries and charts for large time ranges
    - **Firewall**: Improved compatibility handling for imported firewalld rules
    - **Terminal**: Improved terminal session detach and grace period expiry handling
    - **Cron**: Script library interactive column now shows Yes/No text
    - **Virtual Machine Management**: Added VNC keyboard controls and macvtap network mode, and improved network configuration descriptions
    - **Virtual Machine Management**: Added support for managing VMs through node agents and improved error messages
    - **Interface Settings**: Improved user information and node switching entries in the bottom navigation
    - **Log Audit**: Improved operation log content for firewall and port forwarding operations
    - **Panel Settings**: Optimized SFTP backup upload speed
    - **Panel Settings**: Improved database file handling during snapshot recovery and upgrades
    - **Panel Settings**: Improved log text for alert configuration
    - **System**: Improved search and pagination state persistence on list pages

!!! note "Bug Fixes"

    - **Overview**: Fixed inaccurate monitoring rate calculations on the homepage
    - **App Store**: Fixed backup and restore handling errors during AI Gateway application upgrades
    - **Models**: Fixed a stuck vLLM startup state blocking subsequent operations
    - **Websites**: Fixed existing files being cleared when the target directory already exists during website creation
    - **Runtime**: Fixed operation logs showing resource IDs instead of names
    - **Containers**: Fixed protected networks being deleted during network cleanup, leaving containers unable to start
    - **Containers**: Fixed relative path handling and multi-file project saving issues for Compose
    - **File Browser**: Fixed layout jitter when closing file tabs
    - **Firewall**: Fixed read-only APIs being unavailable in demo mode
    - **Firewall**: Fixed IPv6 RA protection rules being overwritten and legacy system compatibility issues
    - **Firewall**: Fixed incorrect Fail2Ban rule priority after binding iptables chains
    - **Firewall**: Fixed panel port whitelist not being synchronized when a node starts
    - **Firewall**: Fixed access whitelist not being ready before firewall startup
    - **SSH**: Fixed incomplete validation for imported key pairs
    - **Multi-Node**: Fixed context switching errors after deleting the current node
    - **Virtual Machine Management**: Fixed task timeout cleanup failures and command groups not terminating
    - **Virtual Machine Management**: Fixed incorrect VM autostart configuration and unprotected orphan disk chains
    - **Virtual Machine Management**: Fixed login state being invalidated on node access errors
    - **Virtual Machine Management**: Fixed owned snapshot chains not being cleaned up when deleting VMs
    - **Panel Settings**: Fixed local logins still triggering SSH login alerts
    - **Panel Settings**: Fixed Webhook response judgment errors and improved configuration and testing experience
    - **Panel Settings**: Fixed repeated page refreshes after unbinding the current node license
    - **System**: Fixed selected items being cleared after scheduled list refreshes
    - **System**: Fixed release notes failing to load in some scenarios
    - **System**: Fixed incomplete WebSocket origin validation
    - **System**: Fixed the built-in Default group name being translated

### v2.3.2

2026-09-24

!!! note "New Features"

    - **Panel Settings**: Added support for creating multiple API keys
    - **Virtual Machine Management**: Added support for mounting multiple CD-ROM ISO images

!!! note "Improvements"

    - **Overview**: Improved logging for disk command failures
    - **File Browser**: Improved task messages for file copy, move, compress, and decompress
    - **Firewall**: Optimized firewall state reads and batch verification logic
    - **System**: Removed the minimum upgrade backup copies limit

!!! note "Bug Fixes"

    - **Models**: Fixed the Ollama page failing to open properly in some scenarios
    - **Models**: Fixed vLLM uninstall failures in some scenarios
    - **App Store**: Fixed application upgrade failures in some scenarios
    - **Websites**: Fixed incorrect priority between HTTP-to-HTTPS redirects and website redirects
    - **Certificates**: Fixed auto-renewing certificates still triggering expiry alerts
    - **File Browser**: Fixed file rename failures in some scenarios
    - **Firewall**: Fixed IPv6 forwarding being disrupted by RA
    - **Firewall**: Fixed incomplete batch operation and task logs
    - **Firewall**: Fixed incorrect reporting of port allowances and whitelist synchronization
    - **Firewall**: Fixed rule synchronization failures in some firewalld scenarios
    - **Log Audit**: Fixed SSH login logs not being displayed in the server timezone
    - **Virtual Machine Management**: Fixed abnormal display of some virtual machine states and the inability to wake sleeping virtual machines
    - **Virtual Machine Management**: Fixed incorrect CPU topology settings for virtual machines

### v2.3.1

2026-09-18

!!! note "New Features"

    - **Agents**: Added support for setting a maximum reply length for models in OpenClaw
    - **Models**: Added a Qwen3.8-Flash-Next model deployment template for dual RTX Pro 5000 GPUs
    - **File Browser**: Added support for using the filename provided by the server in remote downloads and improved error handling
    - **Toolbox**: Added panel main service diagnostics and performance data collection to process management

!!! note "Improvements"

    - **Containers**: Improved container network forwarding checks and error messages
    - **Containers**: Improved the theme display and text layout of container details
    - **Firewall**: Optimized the firewall startup, restart, and rule synchronization flows
    - **Firewall**: Optimized port whitelist management, rule recovery, and protection logic
    - **Firewall**: Improved loading and deletion speed for large rule sets and added support for queued background deletion

!!! note "Bug Fixes"

    - **Websites**: Fixed the issue where related settings could not be saved after enabling Brotli compression in OpenResty
    - **Terminal**: Fixed interference between the terminal shortcut and terminal page sessions
    - **Virtual Machine Management**: Fixed forced deletion failures when virtual machine names contain special characters
    - **Panel Settings**: Fixed excessive CPU usage when accessing the panel with a large authorized IP range

### v2.3.0

2026-09-14

!!! note "New Features"

    - **Models**: Added llmman as a local model provider for model accounts
    - **Models**: Added DashScope text-to-image API support for custom model accounts
    - **Models**: Added GB10 images for deploying DeepSeek V4 Flash Vision Exp with vLLM
    - **Models**: Added an Ascend Qwen3.6-35B-A3B model startup template for vLLM
    - **Models**: Added support for selecting Ascend device IDs in vLLM
    - **GPU Monitoring**: Added support for Ascend 910B, AMD, and more accelerator devices
    - **Websites**: Added automatic compression activation when the OpenResty Brotli module is enabled and improved Gzip defaults
    - **Runtime**: Added support for bulk environment variable imports
    - **Runtime**: Added support for changing the version of installed runtimes
    - **Firewall**: Rebuilt firewall management
    - **Terminal**: Added support for preserving SSH sessions and recovering them after disconnections
    - **Terminal**: Added a shortcut in the bottom-right corner of the page with visibility controlled in terminal settings
    - **Virtual Machine Management**: Added virtual machine management to Professional Edition
    - **Panel Settings**: Added custom webhook support for alert notifications
    - **Panel Settings**: Added support for preserving page sessions in menu tabs

!!! note "Improvements"

    - **App Store**: Optimized the app upgrade workflow
    - **Certificates**: Improved key usage configuration for self-signed certificates
    - **Containers**: Changed the default container list order to sort by name
    - **Containers**: Improved logging for container startup failures
    - **System**: Optimized mobile page layouts and file editing
    - **System**: Optimized footer navigation display
    - **File Browser**: Improved timeout retries and status prompts for file uploads and cross-node transfers
    - **File Browser**: Improved progress display and error handling for remote downloads
    - **File Browser**: Improved filename compatibility and path validation for ZIP extraction
    - **APP**: Improved connection QR code generation and error messages
    - **Multi-Node**: Improved prompts for node version mismatches
    - **Multi-Node**: Improved authentication for node communication
    - **Interface Settings**: Optimized saving and resetting panel appearance settings
    - **Panel Settings**: Improved parent-child visibility handling for hidden menus
    - **System**: Displayed backup upload records in reverse chronological order

!!! note "Bug Fixes"

    - **Overview**: Fixed inaccurate disk usage statistics when device aliases are used
    - **App Store**: Fixed image pull errors when upgrading OpenList
    - **Agents**: Fixed installation failures for OpenClaw extension channel plugins in some scenarios
    - **Models**: Fixed validation failures for b.ai model accounts
    - **Websites**: Fixed an issue where default document names containing underscores or hyphens could not be saved
    - **Websites**: Fixed SSL port conflicts when creating websites
    - **Certificates**: Fixed self-signed certificates not being issued by the selected CA
    - **Containers**: Fixed loss of Compose configuration after deployment failures
    - **Containers**: Fixed duplicate entries in container port mappings
    - **Containers**: Fixed missing authentication when pulling images again from private registries
    - **Containers**: Fixed changes to IP allocation methods after container upgrades or recreation
    - **Containers**: Fixed disk usage statistics timing out in some scenarios
    - **System**: Fixed version information not updating after uninstalling and reinstalling while retaining data
    - **System**: Fixed table selections being unexpectedly cleared when clicking table content
    - **File Browser**: Fixed file loss when copying or moving large directories
    - **File Browser**: Fixed a potential bypass of rate limits on public file shares
    - **Cron**: Fixed scheduled task timeouts accepting values other than positive integers
    - **Toolbox**: Fixed antivirus scan timeout settings not taking effect
    - **Multi-Node**: Fixed node status not updating promptly after a successful health check
    - **Multi-Node**: Fixed forwarding errors for real-time node connections such as terminals
    - **Interface Settings**: Fixed panel appearance settings being reset when a license is unbound or expires
    - **Log Audit**: Fixed inaccurate correlation between SSH login and disconnect records
    - **Panel Settings**: Fixed allowed IP validation errors when accessing the panel through trusted proxies
    - **Panel Settings**: Fixed documentation source settings not taking effect promptly
    - **Panel Settings**: Fixed menus disappearing after switching service regions

### v2.2.5

2026‑08‑07

!!! note "New Features"

    - **Agents**: Added plugin management support for OpenClaw
    - **Agents**: Added username and password configuration for QwenPaw
    - **Models**: Added text-to-image API support for model accounts
    - **Models**: Added a DeepSeek model startup template
    - **Websites**: Added website template management
    - **Containers**: Added pinning support for Compose and unified pinning interactions across resource lists
    - **Containers**: Added support for hiding Compose projects created by the App Store
    - **Cron**: Added an option to exclude GTID information from MySQL backups
    - **Multi-Node**: Added automatic detection of failed or abnormal nodes to node health checks
    - **Panel Settings**: Added trusted proxy configuration for API access restrictions
    - **Panel Settings**: Added time range filtering for alert logs

!!! note "Improvements"

    - **App Store**: Optimized the app upgrade workflow
    - **Models**: Updated Xiaomi MiMo models and added support for the OpenAI Responses API
    - **Models**: Updated the default API address for DeepSeek model accounts
    - **File Browser**: Optimized file share password handling and remote download filename parsing
    - **Firewall**: Optimized port forwarding logic
    - **Toolbox**: Optimized FTP user identity initialization
    - **Toolbox**: Website-created and standalone FTP accounts now use separate user identities
    - **Cron**: Optimized duration display for task execution records
    - **WAF**: Optimized configuration file saving
    - **WAF**: Optimized cleanup of WAF and website monitoring logs and statistics
    - **Multi-Node**: Optimized connection reuse for node requests
    - **Log Audit**: Optimized host system log pagination
    - **Panel Settings**: Optimized file handling when restoring system snapshots from local backup accounts
    - **System**: Optimized table pagination settings on list pages

!!! note "Bug Fixes"

    - **Overview**: Fixed an issue where uptime did not match the system boot time
    - **Overview**: Fixed abnormal column heights of overview page cards
    - **App Store**: Fixed OpenResty upgrade failures in some scenarios
    - **Websites**: Fixed an issue where the website list order changed after editing a website
    - **Websites**: Fixed an issue where website configuration files could not be restored from backups
    - **Websites**: Fixed an issue where multi-file website templates could still be saved without uploading a ZIP file
    - **Websites**: Fixed incomplete cleanup of website monitoring directories when deleting websites
    - **Containers**: Fixed inconsistent project name parsing when creating Compose projects from a path
    - **File Browser**: Fixed loss of user and group information when extracting files
    - **Terminal**: Fixed abnormal display of the group column in the host list
    - **Toolbox**: Fixed an issue where device cleanup scan results included empty directories
    - **Toolbox**: Fixed abnormal process start time display in LXC environments
    - **Cron**: Fixed an issue where clearing execution records incorrectly deleted records for running tasks
    - **Multi-Node**: Fixed an issue where resource information was still loaded for some unhealthy nodes
    - **Multi-Node**: Fixed an issue with requests to IPv6 nodes
    - **Panel Settings**: Fixed incorrect page navigation from the passkey setup guide in some scenarios

### v2.2.4

2026‑07‑27

!!! note "New Features"

    - **Models**: Added support for retrieving model lists from model accounts
    - **MCP**: Added support for custom command-line arguments for MCP Server
    - **Websites**: Added dynamic compilation support for OpenResty modules
    - **Databases**: Added MySQL user management
    - **File Browser**: Added support for canceling chunked file uploads
    - **File Browser**: Added directory size caching and sorting by size
    - **Toolbox**: Added runtime diagnostics to process management
    - **WAF**: Added province-based access restriction configuration
    - **WAF**: Added observation mode
    - **WAF**: Added support for configuring allowed search engine crawlers
    - **WAF**: Added Host filtering for interception logs
    - **WAF**: Added origin server protection
    - **WAF**: Added IP geolocation lookup to interception and website monitoring logs
    - **WAF**: Added website-level statistics to attack reports
    - **Multi-Node**: Added node health check configuration
    - **Website Monitoring**: Added support for blocking IP addresses and IP ranges from logs
    - **Log Audit**: Added Linux host system log viewer
    - **System**: Added Lao (lo_LA) language support

!!! note "Improvements"

    - **Models**: Model downloader now supports navigating to the download directory
    - **Models**: Optimized synchronization of associated models after editing model accounts
    - **Websites**: Optimized website list page styles
    - **Websites**: Optimized OpenResty module compilation and upgrade workflows
    - **Certificates**: Optimized SSL certificate request logic
    - **Containers**: Optimized the location of batch operation entries
    - **File Browser**: Improved multilingual copy for canceling chunked file uploads
    - **File Browser**: Added prompts when creating files in protected directories
    - **Terminal**: Optimized page performance when outputting large amounts of content
    - **WAF**: Optimized overview page information display
    - **WAF**: Optimized export functionality for interception logs and website monitoring logs
    - **WAF**: WAF and website monitoring reports now retain filter criteria
    - **WAF**: Optimized file upload content inspection settings
    - **Website Monitoring**: Added support for sorting the website list by access data
    - **Website Tamper Protection**: Optimized website information display in the tamper protection list
    - **Log Audit**: Optimized host log management and added support for clearing SSH login logs
    - **Panel Settings**: Optimized API adaptation logic for OneDrive backup accounts
    - **System**: Automatically synchronizes the script library at 1Panel startup
    - **System**: Optimized table interactions on some list pages
    - **System**: List pages now retain filter criteria

!!! note "Bug Fixes"

    - **Overview**: Fixed inconsistent heights of cards on the right side of the overview page
    - **App Store**: Fixed an issue where app versions removed from remote servers could still be selected for installation
    - **MCP**: Fixed an issue where HTTPS could not be enabled when binding MCP Server to a website
    - **Databases**: Fixed an incorrect image tag for MariaDB remote backups
    - **Containers**: Fixed an issue where local image imports could be submitted with an empty path
    - **Containers**: Fixed an issue where containers could not roll back properly after an upgrade failure
    - **File Browser**: Fixed file permission changes after overwriting files during extraction
    - **File Browser**: Fixed an issue with batch-selecting items using the Shift key
    - **Monitoring**: Fixed duplicate disk I/O statistics
    - **Firewall**: Fixed an issue where Fail2Ban blocking rules were lost after restarting the firewall
    - **Cron**: Fixed an issue where temporary files were not cleaned up after backup failures
    - **Multi-Node**: Fixed abnormal database authorization information display in the node overview
    - **Resource Sync**: Fixed insufficient permission validation for the application installation synchronization API
    - **Panel Settings**: Fixed an issue where the system snapshot upload timeout did not take effect

### v2.2.3

2026‑07‑07

!!! note "New Features"

    - **App Store**: Added support for deleting old version images during app upgrades
    - **Agents**: Added username and password configuration for Hermes Agent
    - **Models**: Added Huawei vLLM support
    - **Models**: Added MiniMax M3 model
    - **MCP**: Added support for customizing container images for MCP Server
    - **MCP**: Added task logs for MCP Server
    - **Websites**: Added multi-dimensional website search
    - **Certificates**: Added Ionos DNS provider
    - **Certificates**: Added support for synchronizing self-signed and manually uploaded certificates to other nodes
    - **Containers**: Added rebuild support for container orchestration
    - **Runtime**: Integrated runtime creation and deletion workflows with task management
    - **Runtime**: Node runtime now supports configuring whether to install node_modules
    - **File Browser**: Added code editor theme management and synchronization
    - **File Browser**: Added right-click operations in the file editor
    - **File Browser**: Added Ctrl + / shortcut comments in the file editor
    - **Firewall**: Added support for importing all firewall rules
    - **WAF**: Added support for applying global settings to websites
    - **WAF**: Added support for blocking IP ranges
    - **Resource Sync**: Added cross-node transfer support for applications, images, and certificates
    - **Panel Settings**: Added support for menu accordion expansion settings
    - **System**: Added Persian (fa) language support
    - **System**: Added support for non-interactive installation

!!! note "Improvements"

    - **Websites**: Unified the operation entry for default website and default site
    - **Certificates**: Optimized error messages for HTTP certificate request failures
    - **Runtime**: Optimized container configuration options when installing runtime environments
    - **File Browser**: Enhanced Python language support in Monaco editor
    - **File Browser**: Optimized the code editor split layout
    - **SSH Management**: Optimized SSH session performance on Ubuntu 26
    - **Cron**: Added operation instructions for WAF IP group synchronization tasks
    - **WAF**: Optimized WAF page prompts
    - **Log Audit**: Completed and improved operation log content
    - **Panel Settings**: Optimized log handling when alert configuration is missing

!!! note "Bug Fixes"

    - **Overview**: Fixed dashboard runtime calculation anomalies
    - **App Store**: Fixed abnormal app host binding IP updates
    - **Agents**: Fixed OpenClaw Telegram configuration failures
    - **Models**: Fixed errors after editing vLLM in some scenarios
    - **Certificates**: Fixed website certificates failing to be pushed to specified nodes in some scenarios
    - **Containers**: Fixed incomplete log downloads in some scenarios
    - **Containers**: Fixed abnormal network IP handling during container upgrades
    - **Containers**: Fixed container monitoring chart rendering abnormalities
    - **File Browser**: Fixed abnormal file tree expansion state
    - **Firewall**: Fixed firewall import dialogs not resetting when opened
    - **Firewall**: Fixed abnormal firewall import address formatting
    - **Resource Sync**: Fixed errors when starting resource transfers with one side unselected
    - **Cron**: Fixed abnormal MariaDB cron backup parameters
    - **Panel Settings**: Fixed missing snapshot decompression directories in some scenarios
    - **System**: Fixed SSL configuration reload failures in some scenarios

### v2.2.2

2026‑06‑16

!!! note "Improvements"

    - **App Store**: Optimized app upgrade logic
    - **Panel Settings**: Added prompt information to the snapshot recovery rollback process

!!! note "Bug Fixes"

    - **Certificates**: Fixed abnormal certificate request status display in some scenarios
    - **Containers**: Fixed incorrect task log prompt display when deleting images
    - **Monitoring**: Fixed abnormal monitoring chart tooltip style display
    - **SSH Management**: Fixed abnormal SSH key generation in some scenarios
    - **System**: Fixed login page compatibility issues in some browsers
    - **System**: Fixed occasional "current session has expired" prompts when adding servers by scanning QR codes in the app

### v2.2.1

2026‑06‑11

!!! note "New Features"

    - **Certificates**: Added Dynadot DNS provider
    - **File Browser**: Added proxy configuration for remote file downloads
    - **Firewall**: Added firewall port whitelist management
    - **Multi-Node**: Overview page now displays agents and certificates
    - **Multi-Node**: Added support for 1Panel system installation package management
    - **Panel Settings**: Added support for multiple alert methods of the same type

!!! note "Improvements"

    - **Overview**: Optimized memo styles
    - **Containers**: Improved container log display
    - **Containers**: Automatically displays task logs after image deletion
    - **File Browser**: Added Shift-key multi-row table selection
    - **File Browser**: Optimized file editor save logic
    - **Firewall**: Added port occupancy checks for firewall port range rules
    - **SSH Management**: Optimized SSH log parsing logic
    - **Terminal**: Added security validation for generated terminal commands
    - **Multi-Node**: Optimized node count limit handling logic
    - **Multi-Node**: Optimized node switching logic for large node sets
    - **MCP**: Optimized MCP menu title display
    - **Panel Settings**: SMS alerts now support display names and enhanced configuration validation
    - **Panel Settings**: Added warning prompts when importing licenses
    - **System**: Improved command execution result display
    - **System**: Optimized task list and sidebar interactions
    - **System**: Optimized captcha verification method
    - **System**: Improved API documentation annotations
    - **System**: Optimized API documentation and logs
    - **System**: Optimized disabled button styles in tables
    - **System**: Optimized dark theme styles

!!! note "Bug Fixes"

    - **App Store**: Fixed an issue where runtime environments could not be created when using custom app repositories
    - **Websites**: Fixed an issue where custom rewrite template name casing was not preserved
    - **Certificates**: Fixed an issue where panel certificates were not synchronized after auto-renewal
    - **Containers**: Fixed an issue where container IPs were not preserved after Compose upgrades in some scenarios
    - **File Browser**: Fixed abnormal wildcard file copy in some scenarios
    - **Firewall**: Fixed abnormal firewall port occupancy information display
    - **Toolbox**: Fixed virus scan failures in some scenarios
    - **Toolbox**: Fixed abnormal parsing when process guard uptime exceeds one day
    - **SSH Management**: Fixed abnormal SSH service auto-enable behavior in some scenarios
    - **Cron**: Fixed failure when executing script libraries on child nodes
    - **Cron**: Fixed an issue where backup retention count did not take effect when updating scripts in some scenarios
    - **Multi-Node**: Fixed node auto-upgrade failures in some scenarios
    - **Multi-Node**: Fixed node terminal connection failures on the overview page
    - **Log Audit**: Fixed abnormal operation log display in some scenarios
    - **System**: Fixed system exceptions caused by file open failures in some scenarios
    - **System**: Fixed delayed theme updates after importing licenses
    - **System**: Fixed abnormal custom login background image display in some scenarios

### v2.1.13

2026‑05‑20

!!! note "New Features"

    - **Models**: Added model downloader

!!! note "Improvements"

    - **File Browser**: Optimized error handling logic when retrieving file history content
    - **File Browser**: Optimized directory size calculation logic and added concurrency control
    - **File Browser**: Optimized the file management UI and improved selection operations
    - **Panel Settings**: Optimized license rebinding logic in some scenarios
    - **System**: Added remaining disk space checks to the upgrade process

!!! note "Bug Fixes"

    - **Runtime**: Fixed an issue where project directories could be mistakenly deleted when runtime environment creation failed in some scenarios
    - **Runtime**: Fixed an issue where runtime environment host mappings could not be deleted in some scenarios
    - **File Browser**: Fixed an issue where an error occurred when loading non-existent directories in some scenarios
    - **Panel Settings**: Fixed abnormal snapshot recovery in some scenarios

### v2.1.12

2026‑05‑08

!!! note "Improvements"

    - **Overview**: Optimized the homepage monitoring chart display

!!! note "Bug Fixes"

    - **Overview**: Fixed an issue where the homepage carousel did not pause while editing memos
    - **File Browser**: Fixed abnormal decompression for some zip files
    - **File Browser**: Fixed an issue where parent directory permissions were modified after file decompression
    - **File Browser**: Fixed an issue where moving large binary files could cause the server to become unreachable
    - **File Browser**: Fixed an issue where parent directory permissions were modified after uploading files
    - **Terminal**: Fixed abnormal default host connections for child node terminals
    - **System**: Fixed 1Panel upgrade failures on OpenWRT

### v2.1.11

2026‑05‑07

!!! note "Improvements"

    - **Agents**: DeepSeek model account model pools now support the latest V4 models by default
    - **Containers**: Optimized the timeout waiting period for container log downloads
    - **File Browser**: Added support for stopping decompression tasks and optimized the task management UI
    - **File Browser**: Optimized VS Code connection instructions and supplemented SSH setup script content
    - **Terminal**: Optimized the internal element height of terminal connections to avoid external scrollbars
    - **Panel Settings**: Added support for enabling panel SSL self-signed certificates for IPv6 servers

!!! note "Bug Fixes"

    - **Overview**: Fixed abnormal loading of homepage monitoring charts
    - **Overview**: Fixed abnormal memo component display in some language environments
    - **App Store**: Fixed missing arrows on the app upgrade file comparison page
    - **Websites**: Fixed an issue where redirect settings did not support wildcard domains
    - **Containers**: Fixed an issue where Docker processes were not cleaned up after container log download timeouts
    - **Containers**: Fixed abnormal dialog buttons after saving container orchestration changes
    - **Containers**: Fixed abnormal Docker service detection on Arch Linux
    - **File Browser**: Fixed abnormal editor context menu and filtering functions in some cases
    - **File Browser**: Fixed incorrect return types for file service interfaces
    - **Multi-Node**: Fixed an issue where child nodes could not use host connections from the main node
    - **Website Monitoring**: Fixed inaccurate prompts on the website monitoring page when OpenResty was not running
    - **System**: Fixed abnormal table column sorting

### v2.1.10

2026‑04‑23

!!! note "Bug Fixes"

    - **Agents**: Fixed an issue where some model accounts in Hermes Agent were invalid

### v2.1.9

2026‑04‑23

!!! note "New Features"

    - **Agents**: Added Hermes Agent support
    - **Databases**: Added MongoDB management support
    - **File Browser**: Added file history management

!!! note "Improvements"

    - **App Store**: Optimized change detection logic for app Compose files
    - **Agents**: Added website unbinding support
    - **Agents**: Optimized the OpenClaw channel bot addition workflow
    - **Websites**: Optimized website name badge styles
    - **Containers**: Optimized container data handling and status synchronization logic
    - **File Browser**: Added support for stopping compression tasks and enhanced compression capabilities
    - **File Browser**: Added Dockerfile language support for file editing
    - **File Browser**: Added optional header configuration for file sharing to improve localization support
    - **File Browser**: Enhanced metadata validation capabilities for file and recycle bin services
    - **Panel Settings**: Improved AWS S3 object storage compatibility and connection stability
    - **System**: Optimized system table styles

!!! note "Bug Fixes"

    - **Runtime**: Fixed an issue where directories could still be modified while editing the runtime environment
    - **File Browser**: Fixed an issue where files shared via QR codes could not be downloaded
    - **Firewall**: Fixed an issue where firewall rule descriptions could not be modified
    - **Firewall**: Fixed abnormal listening status display on the firewall page
    - **Tamper**: Fixed translation errors in some languages

### v2.1.8

2026‑04‑10

!!! note "New Features"

    - **App Store**: Added a unified switch for external port access
    - **Agents**: Added role management support
    - **Agents**: Added support for multiple accounts per channel
    - **Agents**: Added website binding support
    - **Agents**: Added remark support
    - **Agents**: Added ClawHub China mirror support in the skill marketplace
    - **File Browser**: Added AI search support
    - **File Browser**: Added file link sharing support
    - **Panel Settings**: Added Bark alert channel support

!!! note "Improvements"

    - **Overview**: Optimized the app card layout
    - **Agents**: Added more channel configuration options
    - **Agents**: Switched QQ and Feishu channels to official plugins
    - **Agents**: Updated the default model configuration
    - **Agents**: Improved the model-related menu structure
    - **Agents**: Optimized OpenClaw plugin setup options
    - **Agents**: Added support for OpenClaw plugin uninstallation and upgrades
    - **Agents**: Added backup model configuration support for OpenClaw
    - **Agents**: Optimized OpenClaw DingTalk channel settings
    - **Agents**: Improved API call stability
    - **Models**: Improved model pull log display effects
    - **Models**: Added vLLM status sync logic
    - **Websites**: Optimized the layout of the OpenResty Other Settings page
    - **Websites**: Improved validation mechanisms when deleting OpenClaw websites
    - **Websites**: Simplified website binding options
    - **Runtime**: Improved script selection for the Node.js runtime
    - **File Browser**: Improved file operation stability
    - **SSH Management**: Improved the SSH config editing experience
    - **Terminal**: Improved the AI terminal update experience
    - **Panel Settings**: Added suspicious IP protection for two-factor authentication login
    - **System**: Optimized internationalized copy
    - **System**: Improved request handling and session management experience
    - **System**: Optimized auth lock handling and login feedback experience
    - **System**: Improved login security checks and entrance access experience
    - **System**: Improved code filtering mechanisms in development
    - **System**: Improved dialog display and interactions
    - **System**: Improved code editor loading speed

!!! note "Bug Fixes"

    - **Overview**: Fixed abnormal monitoring delta data display
    - **Agents**: Fixed incorrect OpenClaw Discord channel configuration
    - **Certificates**: Fixed abnormal certificate auto-renewal logic
    - **Panel Settings**: Fixed an issue where proxy checks were still performed after the proxy was disabled
    - **Panel Settings**: Fixed an issue where users could not return to the login page when two-factor authentication required a captcha

### v2.1.7

2026‑03‑26

!!! note "Bug Fixes"

    - **Agents**: Fixed search issues on the Installed Skills page
    - **System**: Fixed abnormal menu display in some languages

### v2.1.6

2026‑03‑26

!!! note "New Features"

    - **Agents**: Added skill management support
    - **Agents**: Added WeChat channel support
    - **Agents**: Added DingTalk channel support
    - **Agents**: Added Xiaomi support for model accounts
    - **Agents**: Added custom npm registry support
    - **Agents**: Added model pool configuration for model accounts
    - **Agents**: Added overview information support
    - **Agents**: Added main config file editing support
    - **Terminal**: Added AI terminal support

!!! note "Improvements"

    - **Agents**: Optimized plugin installation logic
    - **Agents**: Optimized the OpenClaw terminal page
    - **Agents**: Optimized validation logic for MiniMax model accounts
    - **Websites**: Added an option to skip SSL certificate verification in reverse proxy settings
    - **Containers**: Changed the default container directory entry path to the working directory
    - **Containers**: Added path bar navigation support in file management
    - **Containers**: Added a prompt when the Compose file is missing
    - **File Browser**: Optimized editor tab management and file handling logic
    - **File Browser**: Added validation and error messages for remote download URLs
    - **File Browser**: Added favorites to the file selection list page
    - **File Browser**: Added cancel support for remote downloads
    - **File Browser**: Moved tooltips to the left for better visibility
    - **File Browser**: Added total progress display for file uploads
    - **File Browser**: Preserved the original modification time after file extraction
    - **Terminal**: Optimized the quick command selection page style for the host terminal
    - **Multi-Node**: Optimized node dropdown page styles
    - **Multi-Node**: Added a multi-node overview entry on the node selection page
    - **System**: Unified sidebar menu item heights

!!! note "Bug Fixes"

    - **App Store**: Fixed missing form fields when installing apps in some languages
    - **Agents**: Fixed an issue where the access address could not be set to a domain when creating OpenClaw agents
    - **Websites**: Fixed a failure when creating OpenClaw one-click deployment websites
    - **Websites**: Fixed extra whitespace in the default Composer command list
    - **Websites**: Fixed an issue where websites could not be started after being stopped
    - **Certificates**: Fixed missing options on the column selection page
    - **Containers**: Fixed abnormal Compose status display in some scenarios
    - **File Browser**: Fixed an issue where gz files could not be previewed after extraction
    - **Terminal**: Fixed an issue where the scroll speed setting did not take effect in the container terminal
    - **Toolbox**: Fixed an issue where unchecked items were still cleaned up during system upgrade backup cleanup
    - **Logs**: Fixed abnormal display for some operation logs
    - **Panel Settings**: Fixed an issue where entering an incorrect 2FA code redirected users to the login page
    - **Panel Settings**: Fixed an issue where file uploads failed for Qiniu backup accounts
    - **System**: Fixed abnormal overview status display when the panel theme followed system color mode changes
    - **System**: Fixed the abnormal display of the More button in table action columns on first entry

### v2.1.5

2026‑03‑17

!!! note "New Features"

    - **Agents**: Added WeCom Channel support
    - **Agents**: Added secure access address configuration
    - **Containers**: Added image update support
    - **Containers**: Added container file management
    - **Containers**: Added backup and restore for containers and Compose

!!! note "Improvements"

    - **Overview**: Added agents overview info with quick jump
    - **Agents**: OpenClaw now enables HTTPS access by default
    - **Agents**: Improved validation when adding Gemini model accounts
    - **Agents**: Added icons for agent types
    - **Panel Settings**: Improved Docker proxy setting prompt

!!! note "Bug Fixes"

    - **Local Models**: Fixed navigation failures when switching between some pages
    - **Containers**: Fixed image pull failures when creating Compose with private registries
    - **System**: Fixed failures when building from source

### v2.1.4

2026‑03‑11

!!! note "New Features"

    - **Agents**: Added QQ Channel support
    - **Agents**: Added OpenRouter model account support
    - **Local Models**: Added vLLM management support
    - **File Browser**: Added column show/hide support for the file list

!!! note "Improvements"

    - **Agents**: Optimized saving logic for custom model name configuration
    - **Databases**: Optimized PostgreSQL database deletion logic
    - **Containers**: Optimized Docker restart prompt message

!!! note "Bug Fixes"

    - **Containers**: Fixed an issue where the env file could be cleared when manually pasting the orchestration path
    - **Logs**: Fixed abnormal log display for some child nodes
    - **Panel Settings**: Fixed inability to receive emails when the sender name is Chinese
    - **System**: Fixed missing translations in some languages

### v2.1.3

2026‑03‑06

!!! note "Improvements"

    - **Agents**: Adapted to the latest OpenClaw configuration format
    - **Certificates**: Certificate selector now displays issuer and expiration time
    - **Panel Settings**: Optimized prompt information on the panel SSL page

!!! note "Bug Fixes"

    - **App Store**: Fixed abnormal sorting behavior for newly installed apps
    - **Websites**: Fixed errors when adding reverse proxy in some scenarios
    - **Containers**: Fixed container orchestration creation failures in some scenarios
    - **System**: Fixed several known issues in the international edition
    - **System**: Fixed menu flickering in some pages when switching language

### v2.1.2

2026‑03‑04

!!! note "New Features"

    -  **App Store**: Added installed app sorting support
    -  **Agents**: Added support for creating CoPaw agents
    -  **Agents**: Added Telegram channel support
    -  **Agents**: Added Discord channel support
    -  **Agents**: Added browser configuration support
    -  **Agents**: Added timezone configuration support
    -  **Agents**: Added API type selection for Ollama model accounts
    -  **Agents**: Added Z.ai model account support
    -  **Agents**: Added Ark Coding Plan model account support
    -  **Agents**: Added Alibaba Bailian Coding Plan model account support
    -  **Agents**: Added custom model account support for anthropic-messages API type
    -  **Certificates**: Added Technitium support for DNS accounts
    -  **Terminals**: Added custom font support
    -  **Terminals**: Added custom foreground and background color support
    -  **Settings**: Added panel runtime region switching support

!!! note "Improvements"

    -  **App Store**: Optimized remote app sync logic
    -  **App Store**: Optimized installed app card display style
    -  **Agents**: Added optional credential retention when creating model accounts
    -  **Agents**: Preserved Feishu account mapping during configuration updates
    -  **Agents**: Optimized Kimi Coding model account creation logic
    -  **WebSites**: Optimized website proxy API and log handling
    -  **WebSites**: Optimized domain handling logic during website creation
    -  **WebSites**: Added wildcard certificate issuance support for primary domains
    -  **GPU Monitoring**: Optimized selected-state style
    -  **Databases**: Added one-click full URL copy for database connection info
    -  **Containers**: Optimized container orchestration page layout
    -  **Containers**: Added `extra_hosts` support
    -  **Containers**: Optimized container log viewer and improved log download options
    -  **File Browser**: Optimized name column width
    -  **File Browser**: Added last-opened-file memory
    -  **File Browser**: Optimized file extraction workflow
    -  **Monitoring**: Optimized monitoring interval prompt text
    -  **Settings**: Optimized refresh-time prompt for two-factor verification
    -  **Settings**: Enhanced passkey login capability
    -  **System**: Made sort parameters optional for some APIs to support third-party systems
    -  **System**: Updated Prettier config to avoid unnecessary formatting
    -  **System**: Optimized i18n copywriting
    -  **System**: Completed partial system security updates
    -  **System**: Optimized SQLite connection configuration
    -  **System**: Optimized invocation patterns for some system commands
    -  **System**: Added cache mechanism to some system settings for better performance

!!! note "Bug Fixes"

    -  **App Store**: Fixed app restore failures in some scenarios
    -  **App Store**: Fixed abnormal README loading for some apps
    -  **WebSites**: Fixed inability to restart sub-sites after stopping
    -  **WebSites**: Fixed inability to operate website reverse proxy under special configurations
    -  **WebSites**: Fixed errors when deleting some website types
    -  **Databases**: Fixed startup failures after app restore in some scenarios
    -  **Containers**: Fixed Compose creation failures in some scenarios
    -  **File Browser**: Fixed abnormal preview drawer opening when clicking compressed files
    -  **Terminals**: Fixed extra blank lines after modifying terminal settings
    -  **Website Monitoring**: Fixed date-based search failures in some scenarios
    -  **Logs**: Fixed abnormal login log recording in some scenarios

### v2.1.1

2026‑02‑25

!!! note "New Features"

    - **Agent**: Support custom model accounts
    - **Agent**: Adapt to latest OpenClaw version

### v2.1.0

2026‑02‑12

!!! note "New Features"

    - **Overview**: Notes module
    - **AI**: OpenClaw agent management
    - **SSL**: Custom ACME account validation
    - **Container**: Bulk import images
    - **File**: Notes support in File Manager
    - **WAF**: Export block records
    - **Settings**: WeCom, DingTalk, Feishu alerts
    - **System**: Key‑based login

!!! note "Improvements"

    - **Overview**: Optimize app icon loading
    - **App Store**: Optimize remote app update logic
    - **App Store**: Optimize icon caching
    - **App Store**: Improve installed app modal
    - **App Store**: Optimize OpenResty upgrade
    - **Website**: 3‑level directory support
    - **Website**: Optimize redirects for non‑443 ports
    - **Website**: Optimize browser cache for proxies
    - **Website**: Show parent website in list
    - **Website**: Disable redirects for stopped sites
    - **Website**: Validate name changes
    - **SSL**: Retry mechanism for certificate issuance
    - **Container**: Timestamps in logs
    - **Container**: Force pull option in Compose
    - **File**: Stream download to reduce memory
    - **Monitor**: Align dropdowns
    - **Firewall**: Show process using port
    - **Toolbox**: Optimize virus scan status
    - **Cluster**: Dark theme styling
    - **Cluster**: App upgrade on cluster overview
    - **Settings**: Optimize certificate reload in Mux mode
    - **System**: Validate API parameters

!!! note "Bug Fixes"

    - **Overview**: Hostname cache refresh
    - **App Store**: Hide password in plaintext
    - **Website**: Redirect rule display after disable
    - **Website**: Wrong HTTPS port for non‑443
    - **SSL**: IPv6 certificate issue
    - **Container**: Compose env load failure
    - **File**: Bulk chmod timeout
    - **Monitor**: Default NIC/disk not applied
    - **Terminal**: Leftover sshd processes
    - **Cron**: Task execution issues
    - **Toolbox**: Scan status display
    - **Cluster**: Node edit failure
    - **Monitor**: Wrong time display
    - **Monitor**: List page crash
    - **Logs**: Incorrect operation log after param change
    - **Settings**: OneDrive backup failure
    - **System**: OpenResty reinstall migration
    - **System**: System update failure

### v2.0.17

2026‑01‑16

!!! note "New Features"

    - **App Store**: Multi‑node deployment
    - **SSL**: Porkbun DNS support
    - **Database**: Custom backup params for MySQL
    - **Cluster**: Node overview
    - **Cluster**: Proxy for adding nodes
    - **Toolbox**: Clean unlinked backups
    - **Toolbox**: Clean website logs
    - **Toolbox**: Clean old app packages
    - **Settings**: Mux mode with SSL

!!! note "Improvements"

    - **Website**: UDP listen for TCP/UDP proxy
    - **SSL**: IP cert chain config
    - **Database**: Cache default connection
    - **Disk**: Continue boot on mount failure
    - **Toolbox**: Limit log lines
    - **Settings**: Revert AWS S3 SDK for compatibility
    - **Settings**: Add panel name/IP to email alerts
    - **System**: API timeout control
    - **System**: Stable Markdown editor
    - **System**: Log highlight regex
    - **System**: Security entrance validation

!!! note "Bug Fixes"

    - **App Store**: App icon display
    - **Website**: Duplicate HTTPS redirect
    - **Website**: 404 page sync
    - **Website**: PHP redirect loop
    - **Website**: HTTPS redirect URL error
    - **SSL**: Custom DNS not working
    - **SSL**: Wildcard validation failure
    - **GPU**: History refresh display
    - **Container**: Wrong image delete count
    - **Container**: Create Compose with empty list
    - **Container**: Reset edit on auto‑refresh
    - **File**: Terminal path with spaces
    - **Firewall**: iptables display
    - **Firewall**: ping rule persist
    - **Monitor**: Time filter inaccuracy
    - **Settings**: Too large snapshot restore
    - **Settings**: Email subject garbled
    - **Settings**: Snapshot failed with many images
    - **Settings**: Backup account endpoint echo
    - **Settings**: 444 not closing connection
    - **Settings**: SMS alert failure
    - **System**: Master view slave log error
    - **System**: Blank bottom on expand

### v2.0.16

2025‑12‑25

!!! note "New Features"

    - **Website**: TCP/UDP proxy
    - **Website**: Bulk SSL assignment
    - **SSL**: IP certificate support
    - **GPU**: Real‑time & history monitor
    - **Database**: Restore timeout
    - **Terminal**: Reset default login
    - **Firewall**: Port range forward
    - **Cluster**: Central app management
    - **System**: Switch node in Task Center

!!! note "Improvements"

    - **Website**: HTTP→HTTPS for non‑443
    - **Website**: UI/UX for creation
    - **Website**: Unicode IDN domains
    - **Website**: Left menu scroll
    - **Runtime**: PHP extension install tips
    - **Runtime**: PHP lz4 extension
    - **Container**: Delete confirm
    - **Container**: Compose .env support
    - **Container**: Compose creation
    - **Container**: Resource styling
    - **Container**: Image dependency message
    - **File**: View >10MB files
    - **File**: Upload button layout
    - **Firewall**: Allow UDP 443 (HTTP/3)
    - **Terminal**: Host select modal
    - **WAF**: IP group sync message
    - **Settings**: Preserve custom watermark
    - **System**: Toast position
    - **System**: 2FA input experience
    - **System**: 1pctl rollback message
    - **System**: SSH session logic
    - **System**: Clean temp update files
    - **System**: Swagger format
    - **System**: Simplify process data
    - **System**: Network & WebSocket performance
    - **System**: Process & connection page
    - **System**: Browser cache & i18n

!!! note "Bug Fixes"

    - **App Store**: MySQL charset selection
    - **App Store**: Local app major update config
    - **Website**: >100 redirects not shown
    - **Website**: One‑click deploy failure
    - **Website**: Settings timeout
    - **Database**: PostgreSQL backup failure
    - **Container**: Multi‑Compose YAML error
    - **Container**: Incomplete log on Compose fail
    - **Container**: Compose creation failure
    - **File**: Delete missing symlink error
    - **Firewall**: Forward init status
    - **Firewall**: UFW IPv6 error
    - **Cron**: Manual stop not working
    - **Cluster**: Heterogeneous slave update
    - **Monitor**: Spider count wrong
    - **Settings**: Snapshot local app backup
    - **Settings**: HTTP/HTTPS proxy container error
    - **System**: Monitor write block
    - **System**: Task name i18n
    - **System**: Task log garbage
    - **System**: File picker focus lost
    - **System**: Version update failure

### v2.0.15

2025‑12‑08

!!! note "Improvements"

    - **Container**: Compose UI styling
    - **Container**: Volume/device cleanup close
    - **System**: Remove invalid stat check

!!! note "Bug Fixes"

    - **App Store**: Update diff highlight
    - **App Store**: Remote MySQL root password
    - **Runtime**: Missing redirect after install
    - **Database**: PostgreSQL remote add failure
    - **Database**: PostgreSQL special char backup
    - **Container**: Compose directory redirect
    - **Container**: Compose log cleanup
    - **Container**: Compose/container status sync
    - **Process**: Empty search not refresh
    - **Cluster**: Slave upgrade failure
    - **System**: Captcha function

### v2.0.14

2025‑12‑04

!!! note "New Features"

    - **SSL**: AlibabaCloud ESA DNS
    - **SSL**: Amazon Route 53 DNS
    - **Database**: MySQL charsets & collation
    - **Database**: PostgreSQL 18 remote
    - **Container**: Multi‑network
    - **Container**: Favorite container/image
    - **Container**: Notes for containers
    - **GPU**: Metric reports
    - **Cron**: Multiple URLs for visit task

!!! note "Improvements"

    - **Overview**: CPU metrics detail
    - **Overview**: Distro info logic
    - **Overview**: Data cache
    - **App Store**: Home load performance
    - **App Store**: Local app RAM info
    - **App Store**: MySQL charset/collation
    - **Container**: Compose list UI
    - **Container**: Compose create log
    - **Container**: Network page style
    - **Container**: Async disk usage
    - **Container**: Copy raw config
    - **Container**: Auto‑refresh after reclaim
    - **File**: Path protection
    - **File**: Terminal quick command style
    - **Firewall**: Rule load performance
    - **Process**: Detail fields
    - **Disk**: Format flow
    - **System**: gzip for large response
    - **System**: File save error handling
    - **System**: HTTP status handling
    - **System**: AWS SDK v2
    - **System**: Log queue size
    - **System**: Language init
    - **System**: Immutable cache
    - **System**: Database config
    - **System**: Swagger lazy load
    - **System**: gzip for log API
    - **System**: Log read logic
    - **System**: System info logic
    - **System**: High‑usage process load
    - **System**: Terminal WebSocket buffer
    - **System**: App list memory

!!! note "Bug Fixes"

    - **Overview**: Uptime display on fast refresh
    - **App Store**: Compose change affect list
    - **App Store**: SQL Server version
    - **Runtime**: Edit port failure
    - **Runtime**: PHP extension uninstall
    - **Database**: PostgreSQL 18 settings page
    - **File**: Symlink creation
    - **Firewall**: iptables persist
    - **SSH**: Autostart status
    - **Toolbox**: Daemon page timeout
    - **Toolbox**: Scan status wrong
    - **Settings**: WebDAV init connect
    - **Settings**: Snapshot agent not restart
    - **Settings**: Snapshot get image error
    - **Settings**: Backup down log display
    - **System**: File open crash
    - **System**: X-Forwarded-For IP bypass
    - **System**: Login captcha bypass
    - **System**: Update service path

### v2.0.13

2025‑11‑20

!!! note "New Features"

    - **App Store**: App migrate node
    - **Website**: Bulk group
    - **Database**: Backup encryption
    - **Container**: Compose import/export
    - **Container**: Disk usage overview
    - **Container**: Build args
    - **File**: Editor new file/folder
    - **Monitor**: Process info
    - **Monitor**: Disk I/O select device
    - **Firewall**: iptables support
    - **Firewall**: Rule import/export
    - **Cron**: Clear all website logs
    - **Cron**: Sync WAF IP group
    - **Cluster**: Slave sync upgrade
    - **Cluster**: Import license on add
    - **Cluster**: Proxy for node request
    - **System**: OpenWRT/Alpine (no systemctl)

!!! note "Improvements"

    - **Overview**: Hide sensitive info
    - **Overview**: Real‑time process
    - **App Store**: Local app arch
    - **App Store**: Installed app name
    - **App Store**: Delete app DB detect
    - **App Store**: Install UI
    - **App Store**: Compose diff
    - **App Store**: Upgrade Compose check
    - **Website**: Proxy cache display
    - **Website**: Site code length
    - **Website**: PHP config logic
    - **Website**: Certificate security
    - **Website**: Auto SSL on HTTPS
    - **Website**: LB fail_timeout
    - **Website**: Bulk delete
    - **Runtime**: extra_hosts
    - **Runtime**: Port mapping
    - **Container**: Command input
    - **Container**: Detail tab view
    - **Container**: Env hint
    - **Container**: Background task
    - **Container**: Network tab view
    - **Container**: Copy image name
    - **Container**: Disable IP on invalid net
    - **Container**: Terminal resize
    - **Container**: Cleanup log
    - **File**: Right drawer for more actions
    - **File**: Multi‑tab start path
    - **Monitor**: Shorter interval
    - **Disk**: Detection logic
    - **Disk**: LVM detect
    - **Terminal**: New connect modal
    - **Terminal**: Quick command select
    - **Cron**: Not run status
    - **WAF**: Map load
    - **WAF**: Block HTTP detail
    - **Settings**: License master name
    - **Settings**: S3 region select
    - **System**: Dynamic i18n
    - **System**: Typo fixes
    - **System**: Cron name validate
    - **System**: Upgrade/rollback logic
    - **System**: Regex refactor
    - **System**: Docker check before restart

!!! note "Bug Fixes"

    - **Overview**: Space path display
    - **App Store**: Upgrade notice
    - **App Store**: Container search filter
    - **Website**: Cert note lose domain
    - **Website**: Log UA display
    - **Website**: OperateProxy clean misuse
    - **Website**: One‑click deploy load
    - **SSL**: Push lose domain
    - **Runtime**: PHP extension install
    - **Database**: postgres sync
    - **Container**: Dark theme edit page
    - **Monitor**: Settings title
    - **Process**: Network count
    - **SSH**: Config highlight
    - **Cron**: Special char name fail
    - **Monitor**: First read
    - **Settings**: Tab switch
    - **Settings**: Tab delete redirect
    - **Settings**: Email user send fail
    - **Settings**: Menu drag
    - **Settings**: HTTP/HTTPS proxy error
    - **Offline**: Offline update lose version
    - **System**: Enter submit desc

### v2.0.12

2025‑10‑22

!!! note "New Features"

    - **Website**: Bulk actions
    - **SSL**: OVH DNS
    - **SSL**: ACME-DNS
    - **SSL**: Upload local cert
    - **Runtime**: PHP slow log
    - **Runtime**: PHP daemon env
    - **Runtime**: Node.js pm2
    - **Runtime**: PHP extension source
    - **AI**: TensorRT LLM
    - **Database**: DB terminal
    - **Terminal**: Quick command import/export
    - **File**: Image/video convert
    - **SSH**: Authorized keys
    - **Cluster**: External panel
    - **Cluster**: Custom master name
    - **Settings**: Spanish
    - **Settings**: Watermark
    - **Settings**: Menu drag sort
    - **Settings**: Email SMTP user

!!! note "Improvements"

    - **Overview**: Quick setting tooltip
    - **Overview**: Resource status style
    - **Overview**: Path alias
    - **App Store**: Pull logic
    - **App Store**: Edit button style
    - **App Store**: Local app no local prefix
    - **App Store**: URL validate
    - **Website**: CORS
    - **Website**: OpenResty conf
    - **Website**: Delete DB on site delete
    - **Website**: Quick rename
    - **Website**: Nginx quick comment
    - **Website**: Remember last type
    - **Website**: Speed limit tooltip
    - **SSL**: List ID
    - **SSL**: Manual renew local
    - **Runtime**: PHP extension flow
    - **Runtime**: PHP default conf
    - **Runtime**: PHP timeout
    - **Runtime**: PHP daemon log
    - **Database**: Sync password mask
    - **Container**: Bulk pull
    - **Container**: Image tag bulk
    - **Container**: macvlan parent NIC
    - **Container**: Volume shared
    - **File**: Favorite jump
    - **File**: Terminal quick command
    - **Firewall**: Forward inbound if
    - **SSH**: Key edit
    - **Process**: Performance
    - **Process**: Network performance
    - **Process**: Style
    - **Cron**: Border
    - **Cron**: Python2/3
    - **Cron**: Script auto sync
    - **Cron**: Manual stop Shell
    - **Toolbox**: Scan timeout
    - **Toolbox**: Swap background task
    - **Cluster**: IPv6 node
    - **Tamper**: Background task
    - **Tamper**: Input tooltip
    - **Tamper**: Message
    - **Tamper**: Force off
    - **Tamper**: Status
    - **Tamper**: File list
    - **Settings**: Proxy check
    - **System**: Backup status
    - **System**: zh‑TW
    - **System**: Log IPv6
    - **System**: 1pctl app commands
    - **System**: Extract password error
    - **System**: Static traverse
    - **System**: Exclude style
    - **System**: Custom backup count

!!! note "Bug Fixes"

    - **Overview**: Network monitor layout
    - **App Store**: Post‑install param
    - **App Store**: Edit resource missing
    - **App Store**: Upgrade log order
    - **App Store**: Edit var required
    - **App Store**: OpenResty relative path
    - **App Store**: Low RAM OpenResty
    - **Website**: LB backup error
    - **Website**: HTTPS WordPress style
    - **Website**: HSTS off default site
    - **Website**: Restore log
    - **SSL**: Slave sync fail
    - **Container**: Bulk restart timeout
    - **Container**: Push log format
    - **Container**: Network IP range
    - **SSH**: Port sync
    - **SSH**: Port not apply
    - **Cron**: Report delete
    - **Cron**: View log crash
    - **Cron**: Expression comma
    - **Cron**: Shell quote error
    - **Toolbox**: Clean exclude current
    - **Cluster**: Community node name
    - **Cluster**: NIC after switch
    - **Cluster**: Overview refresh
    - **HA**: MySQL backup fail
    - **System**: aarch64 app filter
    - **System**: 1pctl language

### v2.0.11

2025‑09‑15

!!! note "New Features"

    - **Overview**: Quick directory
    - **MCP**: uvx MCP Server
    - **Disk**: Disk management

!!! note "Improvements"

    - **Website**: OpenResty build timeout
    - **SSL**: Sort by expire
    - **Runtime**: Log & terminal style
    - **Database**: ZIP backup upload
    - **Container**: Volume list info
    - **Container**: Fullscreen Compose
    - **Firewall**: Restart Docker option
    - **Process**: Performance
    - **Terminal**: Default connect
    - **Cron**: Backup all with empty
    - **Cron**: Execution mechanism
    - **Toolbox**: Daemon PID detail
    - **Transfer**: rsync check
    - **Tamper**: Delete message
    - **Settings**: 189 mail
    - **System**: Backup server select
    - **System**: Copy version
    - **System**: Log read
    - **System**: Esc/click close log
    - **System**: Default list size 20
    - **System**: HTML log

!!! note "Bug Fixes"

    - **App Store**: Ignore update still show
    - **Website**: Browser cache wrong
    - **Website**: Hotlink duplicate domain
    - **Website**: Hotlink disable cache
    - **SSL**: Push node not work
    - **MCP**: streamablehttp config
    - **Container**: Upgrade lose command
    - **Container**: WSL2 Docker status
    - **Container**: Delete system network
    - **File**: Extract gz fail
    - **Toolbox**: Clear scan record error
    - **Toolbox**: fail2ban IP save fail
    - **Monitor**: Large data error
    - **HA**: Slave install fail
    - **Logs**: Operation log i18n
    - **Settings**: Alert delete not stop
    - **Settings**: Snapshot timeout
    - **Settings**: Offline alert
    - **System**: API doc

### v2.0.10

2025‑09‑02

!!! note "New Features"

    - **Overview**: Copy system info
    - **App Store**: Copy password
    - **SSL**: Push cert to node
    - **File**: Right‑click menu
    - **File**: Multi‑tab
    - **File**: Drag upload
    - **WAF**: IP group import/export
    - **WAF**: URL/UA list import/export
    - **Logs**: Export SSH login
    - **Settings**: Login, SSH, license, node alert
    - **System**: Historical changelog

!!! note "Improvements"

    - **Overview**: Recommend logic
    - **App Store**: Upgrade diff
    - **App Store**: Restart policy
    - **App Store**: Container nav
    - **App Store**: Empty state
    - **App Store**: Tag select
    - **App Store**: Search description
    - **App Store**: Upgrade timeout
    - **App Store**: Tag style
    - **Website**: Reverse proxy root
    - **Website**: Reverse proxy custom conf
    - **Website**: Reverse proxy cache
    - **Website**: Alias special char
    - **Website**: Alias regex
    - **Website**: OpenResty default
    - **Website**: HSTS subdomain
    - **Website**: Quick jump directory
    - **Website**: Sort
    - **Website**: Reverse proxy UI
    - **Website**: Reverse proxy rule
    - **Website**: Hotlink options
    - **Runtime**: Restart PHP
    - **Runtime**: PHP concurrent
    - **Runtime**: PHP fpm status
    - **Runtime**: PHP Composer
    - **Runtime**: PHP daemon bulk restart
    - **GPU**: More versions
    - **Database**: Delete website hint
    - **Database**: Delete message
    - **Container**: Port check
    - **Container**: Bulk image upgrade
    - **Container**: Terminal ctrl+c
    - **Container**: Compose nav
    - **Container**: Push logic
    - **Container**: Push log
    - **Container**: Image sort
    - **Container**: Compose restart
    - **File**: Upload exit confirm
    - **File**: Download dark mode
    - **File**: File picker
    - **File**: Row select
    - **File**: Rename logic
    - **Cron**: Backup logic
    - **Cron**: Backup filename
    - **Cron**: Custom schedule hint
    - **Toolbox**: Cache cleanup
    - **Node**: Rename & group
    - **Node**: Sync logic
    - **Node**: Install hash check
    - **Node**: Edit health check
    - **Settings**: Snapshot exclude IP
    - **Settings**: License error
    - **Settings**: Google Drive logic
    - **System**: Auto focus login
    - **System**: Log highlight
    - **System**: riscv64
    - **System**: No log tip
    - **System**: Log read

!!! note "Bug Fixes"

    - **App Store**: Node.js shown not installed
    - **App Store**: Pagination not cache
    - **Website**: OpenResty module upgrade crash
    - **Website**: Slave HSTS
    - **Website**: proxy_ssl_name wrong
    - **Website**: Hotlink static 404
    - **Website**: OpenResty reinstall directory
    - **SSL**: Slave renew fail
    - **Runtime**: Create port missing
    - **Database**: MySQL slow log switch
    - **Container**: Delete Compose still show
    - **Container**: Image delete warning
    - **SSH**: Session infinite load
    - **Cron**: Report display
    - **Toolbox**: Scan timeout
    - **WAF**: URL allow with param
    - **WAF**: Pagination not cache
    - **Node**: List refresh not cache
    - **Monitor**: Status 0 normal
    - **Monitor**: Clear log not sync
    - **Settings**: Snapshot temp file
    - **Settings**: WebDAV upload fail
    - **Settings**: Allowed IPv6
    - **System**: Mobile task bar
    - **System**: Async log
    - **System**: Command user info
    - **System**: Log missing
    - **System**: Backup load timeout
    - **System**: Multi‑update description
    - **System**: Page flash

### v2.0.9

2025‑08‑14

!!! note "Bug Fixes"

    - **App Store**: Missing app tags
    - **Website**: IPv6 unstar
    - **Runtime**: PHP Supervisor error
    - **File**: Extract tgz
    - **File**: Hidden file state
    - **Terminal**: Connect init fail
    - **Settings**: SSL not update system cert
    - **Settings**: Domain bind IP access
    - **Settings**: Alert config missing

### v2.0.8

2025‑08‑07

!!! note "Bug Fixes"

    - **App Store**: Sync lock

### v2.0.7

2025‑08‑07

!!! note "New Features"

    - **Website**: HTTPS domain lock
    - **MCP**: Streamable HTTP MCP Server
    - **SSH**: Key management
    - **Cron**: Task grouping

!!! note "Improvements"

    - **App Store**: Enter confirm delete
    - **App Store**: Pull timeout message
    - **App Store**: Skip upgrading on uninstall
    - **Website**: Log load
    - **SSL**: Prevent deleting pending cert
    - **Runtime**: PHP list style
    - **Database**: Remote connect timeout
    - **Container**: Clean in Task Center
    - **File**: Dark mode editor
    - **WAF**: Block crawler
    - **HA**: Master IP check
    - **Monitor**: Log usage
    - **Monitor**: List load speed
    - **Monitor**: HOST field
    - **Monitor**: OpenResty version tip
    - **System**: Node switch refresh
    - **System**: Login autocomplete

!!! note "Bug Fixes"

    - **App Store**: Ignore update not work
    - **App Store**: Upgrade pull old image
    - **App Store**: Sync lose local tag
    - **Website**: Reverse proxy config list error
    - **SSL**: Delete fail
    - **SSL**: Apply log display
    - **Runtime**: Site stop not start
    - **Database**: Redis cluster error
    - **Database**: PostgreSQL restore
    - **Database**: Redis cluster display
    - **File**: Overwrite not update
    - **Firewall**: Route fail
    - **Toolbox**: Daemon autostart off
    - **Node**: Slave view master backup
    - **Logs**: SSH fail log
    - **Settings**: Menu tab name
    - **Settings**: Docker proxy no auth
    - **System**: Forward error
    - **System**: EditorConfig warning
    - **System**: tar.gz extract
    - **System**: SSH SDK timeout hang

### v2.0.6

2025‑07‑30

!!! note "New Features"

    - **Cron**: Import/export
    - **Cron**: Report log trace & download
    - **Settings**: Tencent COS Lite
    - **System**: Login button color

!!! note "Improvements"

    - **Backup**: Optimize filename
    - **Settings**: API whitelist tooltip
    - **System**: Dark mode sidebar

!!! note "Bug Fixes"

    - **App Store**: Edit unexposed app bind 127.0.0.1
    - **Website**: Custom domain 443 error
    - **Website**: OpenResty non‑80/443 domain port
    - **Runtime**: Rename PHP fail
    - **Runtime**: Podman PHP site
    - **Database**: MySQL cluster import
    - **Database**: PostgreSQL cluster restore
    - **Cron**: Switch to custom schedule
    - **Node**: Style after switch
    - **Node**: Normal marked deleted
    - **Node**: Slave cert verify
    - **Node**: Init data
    - **UI**: Custom Logo
    - **Settings**: Email alert fail
    - **Settings**: Offline alert

### v2.0.5

2025‑07‑24

!!! note "New Features"

    - **Node**: Master/slave switch
    - **HA**: MySQL, PostgreSQL, Redis cluster
    - **Settings**: Email alert
    - **Settings**: Turkish

!!! note "Improvements"

    - **App Store**: Use existing remote DB
    - **Website**: HSTS optional
    - **Website**: LB tooltip
    - **Runtime**: Docker not install tip
    - **Runtime**: Terminal user
    - **Runtime**: sodium extension
    - **Container**: Async build
    - **Container**: Continue edit or back
    - **Container**: Async create
    - **Cron**: Container status
    - **Node**: Deleted status
    - **Node**: Sync display
    - **Node**: Starting status
    - **Settings**: Backup account type
    - **Settings**: Snapshot timeout
    - **System**: Backup temp dir
    - **System**: Prevent drawer close
    - **System**: Node switch animation

!!! note "Bug Fixes"

    - **Overview**: RAM exclude shared
    - **App Store**: App tag wrong language
    - **App Store**: Log title
    - **App Store**: Script fail
    - **App Store**: No port jump button
    - **App Store**: Mailserver install
    - **App Store**: Encrypted backup restore
    - **Website**: LB display
    - **Website**: Delete HTTPS repo Docker restart
    - **SSL**: Edit IPv6 self‑sign fail
    - **Container**: Log color
    - **Container**: Multi log tail error
    - **Container**: Log download fail
    - **Container**: Log filter off
    - **Container**: Edit DNS
    - **Container**: Edit name get fail
    - **File**: UTF-8 garbage
    - **File**: Sort size wrong
    - **Firewall**: Forward fail
    - **Node**: Add directory not exist
    - **Monitor**: Trend error
    - **System**: Demo terminal

### v2.0.4

2025‑07‑07

!!! note "Improvements"

    - **Toolbox**: FTP root check

!!! note "Bug Fixes"

    - **Overview**: Monitor not auto refresh
    - **App Store**: Stop timeout uninstall
    - **AI**: OpenResty non‑80/443 MCP
    - **Toolbox**: Slave timezone logout
    - **WAF**: Block log detail
    - **Monitor**: Independent IP
    - **System**: License verify

### v2.0.3

2025‑07‑04

!!! note "Improvements"

    - **Overview**: Show installed apps
    - **App Store**: One‑click container terminal
    - **App Store**: Upgrade diff button
    - **Website**: OpenResty public access limit
    - **SSL**: Small screen DNS select
    - **Runtime**: Note
    - **Runtime**: PHP version switch
    - **Runtime**: PHP config
    - **Container**: Docker restart after registry
    - **File**: Show hidden by default
    - **File**: Interpreter by content
    - **Cron**: Backup ignore error
    - **Cron**: Snapshot partial customize
    - **Cron**: Shell output
    - **Cron**: Report style
    - **Toolbox**: Disable clean 0B
    - **WAF**: Apply to all
    - **Node**: Non‑root user
    - **Node**: Long name display
    - **Task**: Highlight IPv6
    - **Settings**: Snapshot app backup
    - **Settings**: Snapshot name
    - **Settings**: Snapshot mechanism
    - **Settings**: Google Drive chunk
    - **Settings**: Backup switch
    - **Settings**: Snapshot docker conf
    - **System**: Node select popup
    - **System**: Compress exclude
    - **System**: More page sizes
    - **System**: 1pctl output
    - **System**: Custom install
    - **System**: Uninstall data choice

!!! note "Bug Fixes"

    - **Overview**: Wrong distro
    - **Overview**: Console error
    - **Overview**: Mount fail load
    - **App Store**: GPU missing
    - **App Store**: Uninstall DB app fail
    - **App Store**: Console error
    - **Website**: Directory wrong
    - **Website**: SSL IPv6
    - **Runtime**: PHP command fail
    - **Runtime**: Java install
    - **Runtime**: Java mount display
    - **Container**: Log error
    - **Container**: Snap Docker mirror
    - **File**: Upload log path
    - **File**: Slave preview
    - **File**: Multi move same name
    - **Toolbox**: Daemon stop loading
    - **WAF**: Chart theme
    - **WAF**: Log clear
    - **Node**: Edit verify
    - **Monitor**: Trend error
    - **Settings**: Snapshot no website check
    - **Settings**: Google Drive token
    - **Settings**: Snapshot create
    - **System**: Empty flash
    - **System**: English error CN
    - **System**: Log copy newline
    - **System**: Slave site icon
    - **System**: Dropdown overflow

### v2.0.2

2025‑06‑20

!!! note "New Features"

    - **SSL**: Rynu DNS
    - **SSL**: Baidu Cloud DNS

!!! note "Improvements"

    - **App Store**: docker‑compose compat
    - **App Store**: Docker not install tip
    - **Runtime**: PHP pcntl extension
    - **Database**: Remove Redis password strength
    - **File**: GBK encode
    - **File**: Edit size limit
    - **Cron**: Container Shell user
    - **Cron**: Status button
    - **Script**: Sync log
    - **Toolbox**: Swap timeout
    - **WAF**: Deploy rule to sites
    - **Node**: Filter
    - **Node**: Pro delete
    - **Node**: Availability check
    - **Node**: Add check
    - **SMS**: Cache record
    - **Settings**: License node filter
    - **Settings**: License retry
    - **System**: Button style
    - **System**: Snap Docker compat
    - **System**: Drawer close

!!! note "Bug Fixes"

    - **App Store**: Init container status
    - **App Store**: Local app port
    - **App Store**: Edit field validate
    - **Website**: HTTP/3
    - **Runtime**: Edit .NET env missing
    - **Runtime**: PHP 7.2 Swoole
    - **Database**: PostgreSQL remote no same name
    - **File**: Hidden file page
    - **Cron**: Log incomplete
    - **Toolbox**: Swap enable fail
    - **Toolbox**: Cache auto check
    - **WAF**: Site rule apply
    - **Tamper**: Exclude file delete
    - **UI**: Clear cache image
    - **Logs**: Login log
    - **Settings**: Menu show & sort
    - **Settings**: Google Drive backup
    - **Settings**: Hide AI website
    - **Settings**: Alipan bind sync
    - **System**: Script no output
    - **System**: Container log open
    - **System**: Docker log not terminate
    - **System**: 1pctl update port

### v2.0.1

2025‑06‑13

!!! note "New Features"

    - AI Website Builder
    - reg.ru DNS

!!! note "Improvements"

    - PHP runtime jump to Files
    - Command container create
    - Toolbox doc link
    - System messages
    - EN & zh‑TW translation

!!! note "Bug Fixes"

    - Overview align
    - Overview status bar
    - HTTPS SSL protocol
    - Daemon log clear fail
    - HTTPS unsafe TLS
    - Cron backup all DB
    - Cron retention not work
    - Theme after restart
    - Google Drive proxy leftover
    - Snapshot create
    - Doc link
    - Version info
    - Multi‑arch slave
    - Slave non‑default port transfer

### v2.0.0

2025‑06‑10

!!! note "Highlights"

    - **Multi‑Server Management**
    
      One master manages multiple slaves, cross‑server resource scheduling.

    - **Custom Repo & Offline Install**
    
      Custom app/image repos for offline environments.

    - **Server File Transfer**
    
      High‑speed rsync over SSH.

    - **Website Management Redesigned**
    
      - Subwebsites
      - One‑click HTTPS & DB
      - Real IP, type switch, DB switch

    - **Website Load Balancer**
    
      Visual config for high availability.

    - **Script Library**
    
      Manage install scripts, upload custom, use in Cron.

    - **Container Page Redesigned**
    
      - Overview page
      - More create params
      - Command‑line create

    - **Snapshot Redesigned**
    
      Flexible policies.

!!! Abstract "Full List"

    - **Task Center** for app/website tasks
    - **WAF** performance
    - Runtime: custom port, env, volume
    - **OpenResty** HTTP/3
    - OpenResty custom directory
    - Multi‑site PHP sharing
    - PHP **Supervisor**
    - PHP extension management
    - **Backup Accounts** upgraded
    - Support Google Drive, Alipan, UPYUN
    - Multiple accounts same type
    - Overview custom app cards
    - Hide sidebar
    - **Terminal Redesigned**
    - Default SSH key login
    - Font, cursor, scroll settings
    - Custom login page
    - Many UX improvements
    - **Fixed known issues**
