# Automating Z-Wave controller backups without relying on the internal scheduler

**Revision:** P01  
**Revision date:** 2026-12-23  
**Status:** Preliminary — unattended execution and replication verification pending

## 1.0 Background

I installed a separate Z-Wave JS UI instance in Docker on a Synology NAS to manage an additional Z-Wave network for Home Assistant. The controller is a Home Assistant Connect ZWA-2 connected through an AUX-2 device.

My existing infrastructure already uses Synology Task Scheduler to run backups, with a second NAS providing another copy. I wanted the new Z-Wave network to fit into that arrangement rather than introduce another independent backup system.

There are two distinct things to protect:

- **Controller NVM (non-volatile memory):** the controller's persistent network information, important when recovering or replacing a controller.
- **Z-Wave JS UI Store:** application configuration, security keys, user information and other persistent application data.

A controller NVM backup is not a substitute for backing up the application Store, and neither replaces a Home Assistant backup.

## 2.0 The problem

I was running Z-Wave JS UI 11.28.1 and had configured its internal Store backup for midnight and its scheduled controller NVM backup for 00:30. Both were intended to run before my central Docker backup at 02:00.

The central backup completed successfully. However, inspecting its contents revealed that the expected overnight NVM backup was missing. The NVM directory contained only the two backups I had created manually during a controller firmware upgrade.

The midnight Store archive was present. The central backup had copied the available files correctly, but it could not copy an NVM backup that had not been created.

This was an important distinction: a successful file-copy operation did not demonstrate that every expected recovery artifact was current.

## 3.0 Investigation

I checked the live application Store as well as the central backup destination to establish whether the problem was with backup creation or file copying.

| Check | Observation |
|---|---|
| Scheduled NVM backup setting | Enabled |
| NVM schedule | 00:30 |
| Store schedule | Midnight |
| Host and container clocks | Consistent |
| Midnight Store archive | Present |
| Expected overnight NVM archive | Missing from both source and destination |
| Manual controller NVM backup | Successful |

The application logs showed the successful midnight Store backup, but I did not find corresponding evidence of the expected scheduled NVM backup.

A further manual NVM backup completed successfully and produced a 40 KiB binary file. This demonstrated that the controller could produce a backup on demand.

I did not establish why the scheduled NVM backup had not run. These observations describe my installation and do not establish a general defect in Z-Wave JS UI.

## 4.0 Engineering decision

Rather than continue investigating the internal scheduler, I decided to use the existing Synology Task Scheduler as the authority for scheduled backups.

The requirements were straightforward:

- Create a fresh controller NVM backup and application Store archive before copying persistent data.
- Verify that the expected artifacts exist and are non-empty.
- Obtain a stable copy of the persistent Store.
- Restart the application if a failure occurs after it has been stopped.
- Preserve the previous successful snapshot if a new backup fails.
- Prevent the central Docker backup from silently accepting an old or incomplete snapshot.
- Retain the existing infrastructure's logging and retention conventions.

This was a design choice to make the backup sequence observable and easier to manage, not a claim that every installation needs an external scheduler.

## 5.0 Implemented solution

The solution uses a small JavaScript client and a shell script, with an additional integration into the existing central Docker backup script.

| Script | Responsibility |
|---|---|
| `zwave-backup.mjs` (R01) | Request application-managed NVM and Store backups |
| `zwave_js_ui_backup.sh` (R05) | Coordinate backup creation, validation, container stop/restart, snapshot publication, logging and retention |
| `docker_config_backup.sh` (R22) | Collect the verified snapshot into the central Docker backup |

The JavaScript client was developed with a family member's assistance. It uses authenticated application interfaces available in the installed Z-Wave JS UI version. These interfaces should be checked when upgrading the application; their continued compatibility should not be assumed.

### 5.1 Hybrid backup sequence

The controller must be accessible to create a fresh NVM backup. Conversely, stopping the application briefly provides a more stable filesystem copy of its persistent Store.

The resulting sequence combines both approaches:

1. Check that the application is running and the Z-Wave controller is ready.
2. Request fresh Store and controller NVM backups while the application is running.
3. Validate the resulting backup artifacts.
4. Gracefully stop the Z-Wave JS UI container.
5. Copy and verify the persistent Store, excluding runtime logs and sessions.
6. Restart the container and check controller readiness.
7. Publish the verified snapshot for the central backup to collect.

The central backup uses the current day's verified snapshot rather than copying the live Store again. It shares a coordination lock with the Z-Wave backup process and rejects missing, stale or incomplete snapshots.

This introduces a brief interruption to the affected Z-Wave network. That was acceptable for my installation during the overnight maintenance window, but may not be appropriate for every household.

### 5.2 Scheduling

| Time (local) | Task | Status at P01 |
|---|---|---|
| 01:15 | Create and verify the Z-Wave snapshot | Configured |
| 02:00 | Collect snapshot into central Docker backup | Configured |
| 02:30 | Replicate central backups to secondary NAS | Planned; schedule change pending |

The application's scheduled Store and NVM backups have been disabled. Event-driven NVM backup and the floorplan inclusion setting remain enabled.

The time gaps provide operational margin, not a guaranteed dependency between independent scheduled tasks. The central backup checks its input snapshot explicitly.

## 6.0 Security and logging

The persistent Store contains sensitive material, including Z-Wave security keys and application authentication data. Recovery snapshots must therefore be protected rather than treated as ordinary shareable files.

The backup credentials are held in a separate root-owned file with permissions set to `600`. They are not included in the recovery snapshot. The credentials remain plaintext at rest, so filesystem access controls are important.

Recovery directories are restricted to root. Execution logs have explicit Synology ACL entries allowing administrators to read them without granting general access to recovery data.

Each execution log identifies the script revision, records the start and finish times, and reports the outcome. This makes it possible to distinguish a successful execution from an old backup that merely happens to exist.

The retention policy is 45 copies for the managed snapshots, backup archives and execution logs, consistent with my existing central backup arrangement. This is a count-based policy, not a guarantee of 45 calendar days of history.

## 7.0 Validation results

The following results were obtained during controlled testing on 23 December 2026.

| Test | Result |
|---|---|
| Authenticated on-demand NVM backup | PASS — 40 KiB file created |
| Authenticated on-demand Store backup | PASS — archive created on retry |
| R05 hybrid backup execution | PASS — 19 seconds |
| Container restart and controller health | PASS |
| Home Assistant controller LED operation | PASS |
| R22 central backup execution | PASS — 19 seconds in controlled test |
| Central snapshot comparison | PASS — copied Store matched source snapshot |
| Store archive integrity check | PASS |
| Administrator access to execution logs | PASS |
| Recovery directory access restrictions | PASS — local NAS |
| Isolated retention test | PASS — 50 entries reduced to 45 in each of four categories |

The first authenticated Store backup attempt failed with a general login error; a subsequent attempt succeeded. The cause of that initial failure was not established.

The R05 run stopped and restarted the container approximately two seconds apart. This is not a measurement of the complete period of Z-Wave unavailability. Controller readiness was checked before declaring the backup successful.

The retention test used temporary test data rather than deleting production recovery files. It also checked that unrelated files and symbolic links were preserved.

These tests establish backup creation and collection under controlled conditions. They do not establish that a replacement controller can be successfully restored from the resulting files.

## 8.0 What I learned

- **Check the artifacts, not just the backup job status.** A successful copy can contain old recovery files or omit a file that was never generated.
- **Separate backup creation from backup collection.** Creating the recovery data and copying it elsewhere are different responsibilities, and both need verification.
- **Use existing infrastructure where practical.** Synology Task Scheduler was already responsible for my other scheduled backups. Extending it avoided introducing another scheduling service.
- **Treat controller and application backups as complementary.** Protect both the controller NVM and the persistent application Store.
- **Make failures visible.** A missing or stale snapshot should produce an explicit failure rather than silently fall back to an older copy.
- **Test retention safely.** Temporary test data can verify pruning logic without putting genuine recovery files at risk.
- **Distinguish backup verification from recovery testing.** A readable archive and a successful copy are useful evidence, but not proof of successful restoration.

## 9.0 Remaining verification

At this revision, the following work remains outstanding:

- Verify the first unattended overnight execution with the internal scheduled backups disabled.
- Confirm the secondary NAS replication schedule and successful replication of the new recovery data.
- Verify equivalent access protection on the secondary NAS.
- Perform an actual recovery test when an appropriate test environment is available.

The manually executed backup tests passed. The outstanding checks should not be interpreted as completed tests.

## 10.0 Further reading

- [Z-Wave JS UI project](https://github.com/zwave-js/zwave-js-ui)
- [Z-Wave JS UI socket API documentation for v11.28.1](https://github.com/zwave-js/zwave-js-ui/blob/v11.28.1/docs/guide/socket-api.md)
- [Back to Homelab notes](../README.md)

A separate engineering repository is planned to provide the reusable backup scripts, installation instructions, configuration examples and detailed validation procedures. A link will be added when that repository is published and the necessary code publication permissions and privacy checks are complete.
