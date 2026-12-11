Sastre 1.29 [December 11, 2026]
================================

#### Improvements:
- Added support for backup/restore/deletion of network hierarchy nodes (SD-WAN Manager 20.15 and newer). On restore, nodes are pushed parent before child and their parent references are remapped to the ids on the target. The global node is never pushed, it is matched to the target global node so that nodes under it can be restored. On delete, child nodes are removed before their parents and the global node is skipped, as it cannot be deleted.
- SD-WAN Manager 20.18 support, including support for the following API endpoints:
  - New SD-WAN transport profile parcels: dsl-ipoe, and policy object subparcels to ipv4-acl and ipv6-acl
  - New SD-WAN service profile parcels: policy object subparcels to ipv4-acl and ipv6-acl [#102]
  - New SD-WAN system profile parcels: ca-cert
  - New SD-WAN topology profile and the following parcels: custom-control, hubspoke and mesh
- Backup task now skips device templates when all of them are factory default. Feature templates are similarly skipped when all of them are factory default and device templates are all factory default (or not present).

#### Fixes:
- When updating an existing item, restore task can fail with a traceback and the whole task is aborted if SD-WAN Manager returns an empty response payload to the update (PUT) request. This has been fixed, now the item is logged as failed but the task itself continues. This condition only happens with restore --update.
- Restore task could fail to resolve references to newly created items when SD-WAN Manager does not list them immediately after creation. Restore now retries with exponential backoff and reports all items that could not be found.
- Restore of transport profiles containing routing protocols that reference route-policies could fail due to the ordering in which parcels were restored, for example a route-policy referenced by a BGP neighbor. This has been fixed.


Sastre 1.28 [June 4, 2026]
================================

#### Improvements:
- Added support for device tag association in the restore task. That is, devices in the backup that were associated with a tag and are present in SD-WAN Manager will be reassociated as part of the restore task. Note: Re-associating devices to a tag that already exists on the target requires the --update flag; otherwise, tag associations are only applied when the tag itself is newly created during restore.
- Added support for device tag dissociation in the delete task. For tags selected for deletion, all associated devices will be dissociated first so that the tag can be deleted.
- Added support for rules and rule/config-group association/dissociation.
- SD-WAN Manager 20.15 support, including support for the following API endpoints:
  - New SD-Routing service profile parcels: dhcp-server, vrf
  - New SD-Routing transport profile parcels: global-vrf
  - New SD-Routing system profile parcels: global, banner, ntp-sd-routing, logging-sd-routing, aaa-sd-routing
  - New SD-Routing cli profile parcels: config
  - [#76] Support for port-channel interfaces in transport profiles.
- New show realtime control wan-interfaces command.
- Improved formatting of column titles in show command output tables. Titles from SD-WAN Manager are now normalized by keeping only the last segment of dotted property names (e.g. device.control.dataControlWanInterface.interface), splitting camelCase into separate words (e.g. privateIp becomes Private Ip), and capitalizing the leading character, while preserving existing acronyms.

#### Fixes:
- When unsupported parcels are present, transform task can fail with a traceback and the whole task is aborted. This has been fixed, now the item is skipped with an error logged but the task itself continues.
- [#98] Feature templates with multiline values (e.g. cli or banner) may fail to be restored on newer SDWAN Manager releases due to increased validation performed on the payload. Sastre now removes 'editedTemplateDefinition' key from feature templates during restore (PUT/POST calls).


Sastre 1.27 [February 11, 2026]
================================

#### Improvements:
- Added support for backup/restore/deletion of tags. Note: Device tag association will come in the next release.
- Added new show realtime bfd summary command
- Added support for API key based SD-WAN manager authentication.

#### Fixes:
- Embedded-security profiles did not support all parcels available in 20.15. This is now fixed.
- Fix for config-group deployment error with optional variables. 

#### Changes:
- Updated minimum Python version to 3.10 (from 3.9). As Python 3.9 is now EOL.


Sastre 1.26 [July 7, 2025]
==========================

#### Improvements:
- SD-WAN Manager 20.15 support, including support for the following API endpoints:
  - New SDWAN policy-object parcels: ipv4-network-object-group, ipv4-service-object-group
  - New SDWAN service profile parcels: objecttracker, objecttrackergroup, dual-router-ha
  - New SDWAN transport profile parcels: ethpppoe, dsl-pppoa
  - New SDWAN application-priority profile parcels: cloud-probe
  - New SDWAN embedded-security profile parcels: security-data-ip-prefix
  - New SD-Routing service profile parcels: multicloud-connection
  - New SD-Routing transport profile parcels: multicloud-connection
  - Support for port-channel interfaces in service profiles.
  - Support for data-prefix references under SDWAN system profile ipv4-device-access-policy
  - Support for data-ipv6-prefix references under SDWAN system profile ipv6-device-access-policy
- Restoring and deletion of policy-object feature profile parcels (items under Configuration > Policy Groups > Group of Interest) is now supported.

#### Fixes:
- Fix for security vulnerabilities identified by SonarCloud scan.
- Zone-based firewall policy definitions restore would sometimes fail due to missing dependencies, this is now fixed.


Sastre 1.25 [March 5, 2025]
================================

#### Improvements:
- SD-WAN Manager 20.14 support, including support for the following API endpoints:
  - New SDWAN service profile parcels: ipv4-acl, ipv6-acl
  - New SDWAN transport profile parcels: ipv4-acl, ipv6-acl
- [#44] Enhancements to show-template references task:
  - In addition to the (existing) feature-template references table, a new device-template references table is output.
  - New --filled-rows option to create tables with all row contents (even if they are the same as in previous row), which facilitates table output filtering with --include/--exclude.
- Show tasks now supports improved filtering capabilities: --device-type flag to select vedge, cedge, vsmart, vbond, vmanage. Also --system-ip option now allows for multiple IPs to be provided.
- The show devices task output now differentiates between vedge and cedge in the Type column.

#### Fixes:
- Advanced inspection profile policy definition restore was failing due to ordering of dependencies. This has been fixed.
- Vsmart policies in 20.15 were always being updated when using "restore --update" even without any diffs. This has been fixed.


Sastre 1.24 [June 21, 2024]
================================

#### Improvements:
- [#12] Starting on SD-WAN Manager 20.12, feature profile api get requests return parcels without data, parcels need to be retrieved individually.
- 20.12/20.13 SD-WAN Manager support, including support for the following API endpoints:
  - New SDWAN service profile parcels: routing ospfv3 ipv4/ipv6, routing eigrp, interface gre, route-policy.
  - New SDWAN transport profile parcels: routing ospfv3 ipv4/ipv6, esimcellular-controller, esimcellular-profile, t1-e1-controller, interface serial, route-policy.
  - New SDWAN other profile parcels: cybervision.
  - New SDWAN system profile parcels: remote-access, ipv4-device-access-policy, ipv6-device-access-policy
  - New SDWAN policy-object profile parcels: security-data-ip-prefix, security-fqdn, security-port, security-localapp, security-localdomain, security-ipssignature, 
                                             security-urllist, security-protocolname, security-geolocation, security-identity, security-scalablegrouptag, security-zone, 
                                             app-list, sla-class, as-path, class, data-ipv6-prefix, data-prefix, expanded-community, ext-community, ipv6-prefix, mirror, 
                                             policer, prefix, standard-community, vpn-group, app-probe, tloc, color, preferred-color-group, unified/advanced-inspection-profile, 
                                             unified/intrusion-prevention, unified/url-filtering, unified/advanced-malware-protection, unified/ssl-decryption-profile, unified/ssl-decryption
  - SDWAN dns-security profile and dns parcel.
  - SDWAN sig-security profile and sig parcel.
  - SDWAN application-priority profile and qos-policy, traffic-policy parcels.
  - SDWAN embedded-security profile and policy, unified/ngfirewall parcels.
  - Topology groups
  - Policy groups
- 20.12 SD-WAN Manager support, updated rest api logout to use POST with 20.12+ releases.

#### Changes:
- Disabled automated tag rules processing until SD-WAN Manager apis for config-association via tag rules become stable and are documented.

#### Known Limitations:
- Restore of policy-object feature profile is not supported yet.


Sastre 1.23.1 [March 22, 2024]
================================

- Bumped up minimum Python version requirement to 3.9. As Python 3.8 is going end-of-support in October-2024.


Sastre 1.23 [March 8, 2024]
================================

#### Improvements:
- Handling of templates with encrypted fields (e.g. SNMP feature template community value)
  - New encrypt values and encrypt recipe tasks.
  - New transform build-recipe task.
  - Added support for new crypt_updates keyword in transform recipe files.
- Migration to Pydantic 2.x
- 20.11 SD-WAN Manager support, including support for the following API endpoints:
  - New SDWAN system profile parcels: mrf, security
  - New SDWAN service profile parcels: routing multicast, tracker, trackergroup, appqoe
  - New SDWAN transport profile parcels: routing ospf, trackergroup, ipv6-tracker, ipv6-trackergroup, interface gre, gps
  - New SDWAN other profile parcels: ucse
- Installation options expanded to include installers for Mac and Windows, with compatibility for both Podman and Docker.

#### Fixes:
- [#16] Fixed config group attachment error with SD-WAN Manager 20.12


Sastre 1.22 [November 27, 2023]
================================

#### Improvements:
- Sastre and Sastre-Pro now contain the same tasks. There is no functional differences between the two.


Sastre 1.21.3 [July 27, 2023]
================================

#### Fixes:
- Fixed pydantic.errors.PydanticUserError traceback errors found with new installations. This was due to incompatible changes on new pydantic 2.x release.


Sastre 1.21.2 [May 23, 2023]
================================

#### Enhancements:
- Enhanced REST API rate-limit backoff/retry mechanism. It is now also triggered by 503 service unavailable response code, in addition to 429 response code.
- Added a --debug option which saves additional API call details to the log files.


Sastre 1.21.1 [March 03, 2023]
================================

#### Enhancements:
- [#181] 20.10 SD-WAN Manager support, adding support to API endpoints undocumented in the apidocs:
  - SDWAN policy-object profile and parcels

#### Fixes:
- [#180] VPN QoS maps fail to be restored due to dependency resolution issues, this has been fixed.


Sastre 1.21 [December 19, 2022]
================================

#### Enhancements:
- [#170] 20.10 SD-WAN Manager support, including support for the following API endpoints:
  - Identity policy list, scalable group tag list
  - New SDWAN system profile parcels: perfmonitor
  - New SDWAN service profile parcels: interface ipsec
  - New SDWAN transport profile parcels: interface ipsec


Sastre 1.20 [November 10, 2022]
================================

#### Enhancements:
- [#42] Option --archive added to backup and restore tasks. Allowing backups to be saved as a zip file, and restore to read from a zip file.
- [#164] Implemented adaptive mechanism in the REST API client, to backoff and retry when rate-limit signal (429) is received from SD-WAN Manager. 
- [#157] 20.9 SD-WAN Manager support, including support for the following API endpoints:
  - Preferred color group policy list
  - SDWAN other profile and ThousandEyes parcel
  - New SDWAN system profile parcels: SNMP
  - New SDWAN service profile parcels: interface SVI, dhcp-server, switchport, wirelesslan
  - New SDWAN transport profile parcels: interface cellular, routing bgp
- [#160] Migrated Python packaging to use pyproject.toml instead of setup.py 

#### Fixes:
- [#165] CustomApp policies failed to be restored due to dependency resolution issues, this has been fixed.


Sastre 1.19 [August 16, 2022]
================================

#### Enhancements:
- [#145] 20.8 SD-WAN Manager support, including support for the following API endpoints:
  - Config-group, Config-group tag rules
  - SDWAN system, SDWAN service, SDWAN transport and SDWAN cli feature profiles and parcels
- Attach vSmart task has new --activate option to activate the centralized policy after vSmart template is attached.
- Detach vSmart task now automatically deactivates the active centralized policy (if any) before detaching vSmart templates.

  
Sastre 1.18.4 [July 12, 2022]
================================

#### Fixes:
- [#148] 20.9 EFT release numbering scheme (20.9.0.02-li) causes traceback, this has been fixed.


Sastre 1.18.3 [April 21, 2022]
================================

#### Enhancements:
- [#133] 20.7 SD-WAN Manager support, including support for the following API endpoints:
  - Policy lists: Region list


Sastre 1.18.2 [April 13, 2022]
================================

#### Enhancements:
- [#21] Restore task has now an improved handling of factory-default items. If a factory-default item in the backup is a dependency (referenced by other items) that is missing on the target SD-WAN Manager, it is converted to a non-default item and pushed to SD-WAN Manager. A warning message is logged when this condition happens.


Sastre 1.18.1 [April 11, 2022]
================================

#### Enhancements:
- New 'show realtime system statistics' command.

#### Behavior changes:
- 'show statistics system' command now uses 'cpu_user_new' field for the data under 'CPU User(%)' column.
- 'show realtime interface info' command was split into 'show realtime interface vedge' and 'show realtime interface cedge'. Each sub-command returns only the columns supported by the corresponding device type. Command 'show realtime interface' can be used to return interface information from both device types.


Sastre 1.18 [March 25, 2022]
================================

#### Enhancements:
- All tasks containing table output now allow table row filtering via --include and --exclude regular expressions. 

#### Behavior changes:
- On list configuration and list certificate tasks, --regex / --not-regex functionality was replaced with the new --include and --exclude options.
- With show-template values and show-template references tasks, --regex option was replaced with --templates, --not-regex was removed. And --include / --exclude options added.


Sastre 1.17 [February 18, 2022]
================================

#### Enhancements:
- New transform task, allowing renaming and copying of configuration items.
- New show alarms and show events tasks, allowing retrieval of SD-WAN Manager alarms and events.
- 20.5/20.6 SD-WAN Manager support, including support for the following API endpoints:
  - Policy definitions: Advanced inspection profile, Security group, VPNQoSMap.

#### Behavior changes:
- The default TCP port used to connect to SD-WAN Manager is now 443, the default port for HTTPS. Originally it was 8443. TCP port can still be modified using the same options as before.


Sastre 1.16.8 [December 13, 2021]
================================

#### Enhancements:
- On all tasks providing table output, the tables are now sorted to ensure consistency across multiple executions of the command.


Sastre 1.16.7 [December 7, 2021]
================================

#### Fixes:
- Restore task, vBond configuration validation failed with multi-tenant SD-WAN Manager and tenant accounts. This has been fixed.


Sastre 1.16 [November 12, 2021]
================================

#### Enhancements
- Attach/detach tasks now on both Sastre and Sastre-Pro.
- Infra changes related to the report task, not user-facing.
- Report task diff option now allow specific sections to not be considered for diff comparison. Via skip_diff option in the report specification.
- [#105] Tasks with --dryrun option, when executed without --verbose, now display a dryrun action preview at the end.
- Task 'restore --force' payload diff comparison improved to allow pre-20.x backups to be restored on post-20.x SD-WAN Manager 
  with minimal updates when --force is used.
- New --simple option added to show tasks. In contrast with --detail, this option generates shorter versions of the output tables.

#### Behavior changes:
- Restore task --force option has been renamed as --update. Additionally, if template re-attach is required, template 
  values are now always obtained from the existing attachment on SD-WAN Manager. Previously, re-attach template values would be 
  sourced differently depending on whether the re-attach was triggered by device template changes (values from backup) or 
  feature template changes (values from SD-WAN Manager).


Sastre 1.15 [September 27, 2021]
================================

#### Enhancements:
- [#83] Initial support for the SD-WAN Manager 20.5.x, including the following API endpoints:
  - Policy lists: Expanded community, Geo location
- [#94] Support for multi-tenant SD-WAN Manager deployment.
- [#45] All tasks that provide table output (i.e. show, list, show-template) have been enhanced to allow exporting those 
  tables as JSON encoded files. This is done via --save-json option added to each task.
- Show task was expanded with new realtime commands:
  - orchestrator connections, orchestrator local-properties, orchestrator valid-vedges, orchestrator valid-vsmarts
  - arp vedge, arp cedge
  - hardware inventory
- Report task has been significantly expanded:
  - Diff option added to report task, allowing comparison between reports. Diff can be exported as HTML or text.
  - Option to customize which tasks/commands to include in the report. Via YAML file or JSON-formatted string.
  - Default report now also include show state and show devices tasks.
  
#### Behavior changes:
- Backup task on prior versions would include saving the running configuration from all nodes whenever tag 'all' was
  used (i.e. backup all ...). Since this can be time-consuming in a large network and is not needed by the restore task,
  it is now made an optional flag for the backup task: --save-running. By default, a 'backup all' will not include 
  saving the running configs.
- CSV export option in show, list and show-template tasks is now --save-csv (previously --csv).

Sastre 1.14 [July 13, 2021]
============================

#### Enhancements:
- [#55] Support for SD-WAN Manager 20.4.x and including new API endpoints:
    - Policy lists: Protocol, Port, App-Probe
    - Policy definitions: Rule Set
- [#22] Most tasks with a --regex option now also include a --not-regex option. While --regex is used to select items to 
  include (i.e. perform task operation), --not-regex is used to define items not to include. That is, include all items, 
  except the ones matching --not-regex.
- [#79] "show-template values" now have --regex and --not-regex matching on template name or ID, which is similar to the
  behavior of the "list config" task. The individual --name and --id options became redundant and were removed.
  
#### Fixes:
- [#84] Version validator used by migrate task was violating Dlint DUO138. This has been fixed.

Sastre 1.13 [April 30, 2021]
============================

#### Enhancements:
- [#67] Performance improvements to show realtime commands. Thread pool is now used to send multiple requests in parallel. 
  Pool size is fixed at 10.
- [#68] Added show realtime omp adv-routes command, displaying advertised OMP routes from one or more WAN edges / vSmarts.
- [#71] Validation of template attach/detach, in a testbed with 200 devices. Action timeout increased to 20 minutes.
- [#72] Show-template values now by default display values for all templates with attachments when no match criteria is
  provided (i.e. no --name, --id or --regex).
- [#70] All show command output can now be exported as CSV files.
- [#60] Show task has been expanded with state and statistics subcommands.

Sastre 1.12 [March 10, 2021]
============================

#### Enhancements:
- [#59] Template attach requests used in restore task (--attach and --force options) are improved to split attachment 
  requests in chunks of up to 10 devices. Dry-run mode is now supported with --attach option.
- [#63] Template detach requests used in delete task (--detach option) are improved to split detach requests in chunks of
  up to 10 devices. Dry-run mode is now supported with --detach option.
- [#64] (Sastre-Pro) New attach task providing further customization on device template attach operations. Templates and 
  devices can be filtered by regular expressions and device properties (reachability, system-ip, etc.). Also, the maximum 
  number of devices per SD-WAN Manager template attach request can be customized. By default, Sastre will split attach 
  requests in chunks of up to 10 devices.
- [#65] (Sastre-Pro) New detach task providing further customization on device template detach operations. Templates and 
  devices can be filtered by regular expressions and device properties (reachability, system-ip, etc.). Also, the maximum 
  number of devices per SD-WAN Manager template detach request can be customized. By default, Sastre will split detach 
  requests in chunks of up to 10 devices.
  
In this version we are also bumping up the minimal Python requirements to 3.8.

Sastre 1.11 [November 25, 2020]
============================

#### Enhancements:
- [#20] Validated support for SD-WAN Manager 20.3.x and including new API endpoints:
    - Policy lists: fax protocol, modem passthrough, trunk group
    - Policy definitions: PRI ISDN port
- [#47] The data store location can now be customized via the SASTRE_ROOT_DIR environment variable. When SASTRE_ROOT_DIR is not set, the data store is data/ under the directory where Sastre is run. This is the default behavior, as in all previous releases. When SASTRE_ROOT_DIR is set, the data store becomes $SASTRE_ROOT_DIR/data/.
- [#48] Updated Dockerfile and container run instructions for better integration with CX CAT tool

#### Fixes:
- [#40] User not prompted for cx pid when it was not provided via cli or environment variable, if the task didn't require api. This has been fixed.

Sastre 1.10 [November 2, 2020]
============================

#### Enhancements:
- [#29] Support for VMANAGE_PORT environment variable as an option to set TCP port for target SD-WAN Manager.
- [#25] Python 3.9 support verified.

#### Fixes:
- [#10] A traceback would be generated on API authorization issues. E.g. read-only account used for a backup task (which requires POST calls). This has been fixed and a clear error message is now displayed.
- [#35] vBond configuration check on restore task not working on multi-tenant mode. This has been fixed.
- [#36] Migrate task would fail migration of cli-based device templates and feature templates containing a mix of vmanage and cEdge devices. This has been fixed.

Sastre 1.9 [October 13, 2020]
============================

#### Fixes:
- [#27] CustomApp Policy restore failure in 20.3.1. 

Sastre 1.8 [October 2, 2020]
============================

#### Enhancements:
- Added Dockerfile and instructions to build and run the container (in the readme file).

Sastre 1.7 [September 16, 2020]
============================

#### Enhancements:
- (Sastre-Pro) Including per-task time savings to AIDE metric collection. Also added support for CX project ID parameter.
- (Sastre-Pro) Added show dpi summary realtime command

Sastre 1.6 [September 2, 2020]
============================

#### Enhancements:
- Show software added to show task (Sastre-Pro feature).

#### Fixes:
- Improved show task to gracefully handle cases where older SD-WAN Manager/device releases may not have all queried table fields available. Whenever a particular device doesn't have a table field, "N/A" is returned.
- Report task would fail with no report generated if any of its subtasks fail. This has been fixed, a report is still created containing the output of all non-failed subtasks. 

Sastre 1.5 [September 2, 2020]
============================

#### New features:
- New Show task available only on Sastre-Pro. Enable execution of select real-time commands across multiple devices and easy visualization in tables.

Sastre 1.4 [August 12, 2020]
============================

#### New features:
- New Report task, which creates a report file consolidating the output of list configuration, list certificate, show-template values and show-template references.

#### Fixes:
- CustomApp policies were causing an exception during backup. This has been fixed.

Sastre 1.3 [July 23, 2020]
============================

#### Enhancements:
- Split into Sastre and Sastre-Pro. Sastre-Pro will contain additional features. Current plan is to maintain release numbers in sync between the two variants.

Sastre 1.2 [June 22, 2020]
============================

#### New features:
- Migrate task, allowing migration of feature templates and device templates to be compatible with SD-WAN Manager 20.1.
- Transform option added to list task, allowing user to test name-regex transforms against existing item names.
- References option added to show-template task, providing information on which device-templates reference a particular
  feature template.

#### Enhancements:
- SD-WAN Manager information (address, user and password) is no longer required when a task uses local workdir as
  source. For instance, list or show-template tasks when --workdir is provided.
- Backup task now allows disabling of the automatic workdir rollover mechanism using the --no-rollover option. This
  is useful when the backup directory is being managed by an external version control tool (e.g. git).
- Backup task now also include device configurations when tag 'all' is used. This includes WAN edges and controllers,
  also RFS and CFS configurations.


Sastre 0.37 [April 21, 2020]
============================

#### Fixes:
- Restore task with --attach option when one or more WAN Edges or vSmarts are offline would show a warning that the
  template attach failed, even though it was successfully attached (with sync pending for offline devices).
  Similarly, if one or more vSmarts are offline vSmart policy would not be activated (with sync pending).
  This has been fixed.


Sastre 0.36 [April 10, 2020]
============================

#### Enhancements:
- Validated support for SD-WAN Manager 20.1 and including new API endpoints:
    - Policy lists: media profile, translation profile, translation rules, supervisory disconnect, FQDN
    - Policy definitions: Dial peer, SRST phone profile, FXS port, FXO port, FXS-DID port, SSL decryption, SSL UTD profile
    - Voice policies, custom application policies
- New API model versioning scheme to restrict REST API queries to only the endpoints supported by the target SD-WAN Manager.
- User is now prompted for SD-WAN Manager address, username or password if they are not provided via command line or environment variables.


Sastre 0.35 [Mar 3, 2020]
==========================

#### Enhancements:
- Backup task now also backup device certificates when the 'all' tag is used. The restore task does not restore
  certificates.
- New certificate task, allowing device certificate validity status to be restored from a backup or set to a
  desired value (i.e. valid, invalid or staging).
- List task now contains two sub-modes: configuration or certificate. List configuration works the same way as on
  previous releases by listing configuration items (e.g. device templates, feature templates, policies, etc.).
  The new certificate sub-mode allows listing of device certificate information from SD-WAN Manager or from a backup.
- Restore task now verifies whether vBond is configured (Administration > Settings > vBond). If vBond is not
  configured, device templates are skipped from the restore as it would otherwise fail. A warning message notifies
  when this happens.


Sastre 0.34 [Jan 9, 2020]
==========================

#### Enhancements:
- Validated support for SD-WAN Manager 19.3 and included new API endpoints supporting device access policies.
- Included SD-WAN Manager version check. A warning is displayed during restore task if the SD-WAN Manager version on backup is
  newer than the version on target SD-WAN Manager. Maintenance releases (i.e. 3rd digit in the version number) are ignored
  for the purpose of this verification.


Sastre 0.33 [Dec 6, 2019]
==========================

#### Enhancements:
- Sastre is now published to PyPI as cisco-sdwan package. When installed via pip, sdwan or sastre can be used to
  run the application.
- When installed via source on GitHub, the application can now be called using sdwan.py or sastre.py.


Sastre 0.31 [Nov 18, 2019]
==========================

#### Enhancements:
- Template attach and reattach functions now support CLI templates. This means that restore --attach and --force
  options now support CLI templates in addition to feature-based device templates.
- Added --regex option to backup task, allowing finner granularity into items included in the backup.


Sastre 0.30 [Oct 25, 2019]
==========================

#### Enhancements:
- Backups now always create a new workdir. If the target workdir is already present, Sastre will save it with a
  number extension. For instance, if the target workdir is 'backup_production_20191022' and there is already a
  backup under this directory, this existing backup is moved to 'backup_production_20191022_1'. The number extension
  can go up to 99. At this point Sastre starts deleting the previous backup.

#### Non-backwards compatible enhancements:
- Backup database is changed in release 0.30. Individual items (e.g. device templates, feature templates, etc.) are
  now stored with a filename containing the actual item name, as opposed to the item uuid. The directories where
  items are saved were also changed.
  In order to guarantee a filesystem safe filename, item name characters other than a-z, A-Z, ' ', '-' or '_' are
  replaced with an underscore '_' in the filename. In case of name collision, Sastre falls back to using filenames
  in the format <item name>_<item id>. For instance, if there is one device template named VEDGE_1K_v1 and another
  VEDGE/1K/v1, both will have the same filename-safe name (i.e. VEDGE_1K_v1). Sastre will save them as
  VEDGE_1K_v1_<uuid item 1>.json and VEDGE_1K_v1_<uuid item 2>.json.
  The latest release using the old backup format was tagged as 'v0.2'. If there is a need to use older backups,
  just git checkout this tag (git checkout v0.2).


Sastre 0.22 [Oct 10, 2019]
==========================

#### Enhancements:
- Improved error handling for malformed JSON files in the backup. When backup JSON files fail to be loaded
  (i.e. parsed) additional details are now provided in the log message.


Sastre 0.21 [Oct 5, 2019]
==========================

#### Enhancements:
- Added --force option to restore task. SD-WAN Manager items with the same name as backup items but with differences in
  their contents are updated with data from the backup. README file contains additional details.


