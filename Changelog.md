# Amazon 2023 CIS - 26th June 2023

## CIS Benchmark 1.0.0
## December 2026 - QA fixes

- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: Dependabot update target set to the 1.0.0 benchmark line
- README: pipeline badges read the published results

## 1.3.2 based on v1.0.0

- benchmark_version uses the v1.0.0 form so the matching audit content is cloned
- amzn2023cis_system_is_log_server default false
- prelim: interactive user filters anchored, nologin, false and /dev/null shells excluded
- 1.1.x.1: partition warning only when the partition is absent
- 1.1.1.x, 1.1.9, 3.1.x: module install lines use /bin/false
- 1.2.2: dnf.conf gpgcheck set, repo gpgcheck 0, false or no corrected
- 1.2.4: dnf.conf repo_gpgcheck set, repo files only with amzn2023cis_enable_repogpg on supported releases
- 1.4.1: all grub2 files secured without touch, EFI mount options appended
- 1.5.1, 1.5.2: conflicting sysctl entries commented out
- 1.6.1.2: selinux=0 and enforcing=0 removed from grub defaults and BLS entries, ignore_errors removed
- 1.7.1: update-motd regeneration disabled
- 1.8: package cache refreshed before updates
- 2.1.2: -u chrony added to the existing chronyd OPTIONS
- 2.2.8: nginx-plus removed with nginx
- 4.2.x: sshd settings inserted before Include and Match, active lines only, Banner validated
- 4.3.2: Defaults !use_pty replaced
- 4.3.5: timestamp_timeout discovery anchored, negative values matched
- 4.4.1: authselect profile check order fixed
- 4.4.2: authselect select keeps enabled features, runs only when the profile or features differ
- 4.6.1.1: stricter max days kept
- 4.6.1.1-4.6.1.3: interactive users matched exactly
- 4.6.1.4: INACTIVE default grep anchored, user list uses the lock days value
- 4.6.1.5: current date calculated, only accounts with a password hash checked
- 4.6.2: nologin and lock selection fixed, nobody included
- 4.6.x, 4.6.1.x: user tasks no longer create home directories
- 4.6.5: compliant symbolic umask kept
- 4.6.6: root password check locale neutral
- 5.1.1.2: rsyslog started
- 5.1.1.4: $FileCreateMode set in an rsyslog.d drop-in, permissive modes commented out
- 5.1.2.1.x: journal upload on clients only, remote units handled when the package is absent
- 5.1.2.7: journald tmpfiles override written to /etc/tmpfiles.d
- 5.1.3: log files removed during the run no longer fail it
- 5.1.3: lastlog-* rotations no longer kept at 0664
- 5.2.1.1: audit package names fixed
- 5.2.4.3: auditd.conf log_group set
- auditd: exception rules no longer inverted, immutable reboot flag fires, discovery runs in check mode
- auditd: handlers run when the rules template was not rendered
- 6.1.11: world-writable files found on every local mount, sticky bit set without touch
- 6.1.12: ungrouped files message lists the right files
- 6.2.2: locked accounts reported as changed
- 6.2.4-6.2.6: unused pwck pipes removed
- 6.2.8: current directory and empty root PATH entries warned, not changed
- 6.2.9: UID 0 accounts locked with the user module
- 6.2.10: ACLs only on existing home directories
- 6.2.11: .netrc, .rhost, .rhosts and .forward removal fixed
- 6.2.11: dot file owner and mode with amzn2023cis_dotperm_ansiblemanaged
- sysctl: route flush handlers added, initrd rebuilt when its sysctl files differ
- reboot runs on tag-limited runs
- /tmp remount: only a busy mount tolerated
- audit: previous content removed before copy, pre-audit errors reported, check mode summary
- audit bridge: sudo log, sudo timeout, repogpg and dotperm values passed
- automated and manual tags on every control
- GitHub Actions pinned, actions.lock and dependabot added
- comments removed from task files
- 1.1.1.x, 1.1.9, 3.1.2-3.1.5: module in use sets the reboot flag
- 1.1.2.x-1.1.8.x, 3.3.x: task names fixed
- 1.2.2: any gpgcheck value other than 1 corrected
- 1.2.4: gpg key update moved out of prelim
- 1.3.2, 4.1.1, 4.1.2: skipped in check mode without cronie
- 1.5.4: coredump check runs when 1.5.3 is off
- 2.2.16-2.2.18: masked services stopped
- 2.4: socket units listed
- 3.1.2-3.1.5: loaded modules unloaded
- 3.2.x, 3.3.x: conflicting sysctl entries commented out
- 3.2.x, 3.3.x: IPv6 settings skipped when the kernel has no IPv6
- 3.4.1.2: selected firewall unmasked, firewalld stopped on the nftables path
- 3.4.2.x: nftables output policy left at accept, tables and chains created only when missing, ruleset persisted
- 4.1.1: crond started
- 4.2.11, 4.2.14, 4.2.15: sshd drop-ins included
- 4.2.x: sshd drop-in touch idempotent, mode 0600
- 4.4.2, 4.5.x: faillock lines no longer duplicated
- 4.4.2, 4.5.x: authselect select forced, custom profile edited and applied
- 5.1.2.1.2: journal-upload restarted on change
- 5.1.3: log file owner and group set
- 5.2.3.17: chacl audit rule key perm_chng
- 6.2.10: home / skipped, interactive users only
- journald keep-free defaults 500M and 50M
- audit_bin_url_username and audit_bin_url_password declared
- molecule localhost and wsl scenarios run the audit
- README and defaults comments corrected
- mount option handlers keep the fstab source, type, dump and passno
- 1.2.1: GPG key matched by key ID
- 1.3.2: cronie installed and crond started for the AIDE job, gated on amzn2023cis_config_aide
- 1.3.3: skipped when AIDE is not installed
- 1.5.4: any non-zero ProcessSizeMax replaced
- 1.6.1.x: relabel scheduled and reboot flagged when SELinux was disabled
- tmp.mount: nodev and nosuid always kept
- 2.1.2: chronyd restarted on change, stale ntp-pool.sources link removed first
- 2.2.16-2.2.18: service masks skipped in containers
- 3.2.x, 3.3.x: IPv6 settings written whenever the kernel has IPv6
- 3.4.1.2: nftables stopped on the firewalld path, firewalld restarted when nftables was running
- 3.4.2.x: skipped with a warning when the selected firewall is not installed
- 3.4.2.1: default zone matched exactly
- 3.4.2.5: firewalld path only
- 3.4.2.6: IPv6 established, neighbour discovery and DHCPv6 replies accepted
- 3.4.2.6: runs whenever 3.4.2.7 sets the input policy to drop
- 3.4.2.7: SSH allowed on the ports sshd listens on
- 4.1.2: skipped without cronie
- 4.1.5, 4.1.6: cron tag added
- 4.2.5-4.2.20: non-compliant global sshd entries commented out, Match blocks left alone
- 4.3.5: stricter timestamp_timeout values kept
- 4.5.x: PAM file discovery runs on every tag, warning for a non-custom authselect profile
- 4.5.2: non-compliant faillock deny values commented out
- 4.6.3: other TMOUT values above the limit corrected
- 4.6.5: weak umask anywhere on a line corrected in all profile files
- 5.1.1.5, 5.1.1.7: skipped in check mode without rsyslog
- 5.1.1.7: imtcp lines in rsyslog.d commented out
- 5.2.1.3: larger audit_backlog_limit kept
- 5.2.2: extra auditd.conf keys follow the 5.2.2 rules and skip containers
- 5.2.3.x: stock task,never rule commented out
- 5.2.4.5: u-x removed from audit configuration files
- 5.2.4.8: audit tools only lose group and other write
- 6.1.11: benchmark path exclusions on the sticky-bit search
- 6.2.2, 6.2.9: boolean conditions
- 6.2.9: warning for other UID 0 accounts
- auditd: stale exceptions file removed when exclusions are off
- Reload sysctl skipped in containers, Restart rsyslog skipped in check mode without rsyslog
- audit bridge: sshd allow and deny lists and banner quoted

## 1.3.1 based on v1.0.0

- audit binary: syver 0.16.0
- audit binary: optional signed checksum verification with gpg (audit_bin_verify_signature)
- set -o pipefail and args executable on the remaining 6 shell tasks
- task keys reordered, module before task options
- vars/main.yml: duplicates of defaults removed
- prelim: login.defs UID discovery gated on discover_int_uid
- prelim: unused grub2_path fact removed
- community.crypto removed from requirements and meta
- tmp.mount: no trailing comma when mount options are off
- 2.1.2: chrony drop-in holds only the server lines
- 3.2.1/3.2.2: forwarding and redirect sysctls not written when is_router
- 3.4.2.4: loopback drop rules matched with any counter values
- 5.2.3.x: auditd rules use min_int_uid, no empty -S rules
- 5.3: warning printed once, warn_control_id on the warning count task
- audit bridge: journald, logrotate, chrony and journal upload values passed from defaults
- name/tag kind aligned: 1.1.3.1, 1.2.1, 3.4.2.2, 5.1.2.2, 5.1.2.7, 5.2.3.21
- tags: 3.1.2-3.1.4 protocol tags, 4.2.x ssh typo, 5.2.3.7 NIST tag
- NIST tags from the benchmark added: 1.1.1.2, 1.1.3.1, 1.1.4.1, 4.3.2, 4.3.3
- README: technical dependencies and audit binary updated
- 6.2.8: trailing colon check fixed, PATH issues and missing directories warned
- 5.2.1.2/5.2.1.3: GRUB line templating fixed for ansible-core before 2.19
- 5.1.3: lastlog, wtmp and btmp allowed group write per benchmark, no change after reboot
- 4.6.5: login.defs UMASK anchored, weak umask statements tightened without touching comments, profile.d fallback
- 4.2.x: sshd restarted after every config change
- 6.1.10: rpm -Va gated on the control toggle and tagged
- 5.2.4.1-4: audit log file discovered in prelim, mode/owner/group applied to every log file
- 5.2.4.1: compliant log file modes no longer loosened
- 4.6.1.5: warning lists the correct accounts
- 6.2.7: checks group names, warning now fires
- 2.2.12: snmpd masked instead of net-snmp
- 1.3.3: AIDE audit tool options match benchmark, gated on config_aide
- 1.5.4: gated on coredump.conf existing
- 5.2.1.2/5.2.1.3: GRUB_CMDLINE_LINUX_DEFAULT created when absent, commented lines ignored
- 5.2.1.2/5.2.1.3: kernel args applied with grubby to BLS entries, reboot flagged
- boot type detected before the pre-remediation audit, legacy_boot reaches the audit bridge
- /tmp: management method auto-detected (amzn2023cis_tmp_svc: auto), remount_tmp aligned with RHEL9/SUSE16
- /tmp: busy remount warning now fires (failed_when false hid .failed)
- 1.2.4: named and tagged PATCH
- 4.4.1: gated on amzn2023cis_authselect_custom_profile_create
- defaults split into defaults/main/main.yml and defaults/main/audit.yml, vars/audit.yml removed
- prelim include_vars for audit vars removed
- container discovery uses guarded ansible_facts['virtualization_type']
- ansible_local and ansible_env replaced with ansible_facts bracket notation
- /tmp systemd path: tmp.mount enabled and unmasked
- 4.2.14: sed command replaced with replace module
- 1.1.1.3: tagged level1-server
- check_mode false added to 44 read-only discovery tasks
- sub-task titles aligned to benchmark: 3.4.2.2, 5.2.4.8, 6.1.11
- 1.3.1: register placed after failed_when
- company name updated to Quantum Sky
- README: tracking tags unified, known issues rule IDs, defaults paths
- 5.2.3.6: duplicate privileged command discovery removed, auditd.yml discovery gated on the control
- 6.2.1: stdout_line typo, pwconv remediation added, block retagged PATCH (addresses https://github.com/ansible-lockdown/AMAZON2023-CIS/issues/179) - Thank you @mariot8
- 5.2.3.6: var prefix and empty exclude filter fixed, privileged command rules now generated (addresses https://github.com/ansible-lockdown/AMAZON2023-CIS/issues/181) - Thank you @bjammal
- 5.2.3.6: pipefail line join fixed, script errors (rc above 1) fail the run (addresses https://github.com/ansible-lockdown/AMAZON2023-CIS/issues/189) - Thank you @Nevon
- 5.2.1.3: correct registered var used, audit=1 no longer dropped (addresses https://github.com/ansible-lockdown/AMAZON2023-CIS/issues/182) - Thank you @bjammal
- ipv6 logic fixed (addresses https://github.com/ansible-lockdown/AMAZON2023-CIS/issues/183) - Thank you @bjammal
- 1.3.1: AIDE db build gated on exists/age, async race removed
- 4.4.1: changed_when no longer overrides creates
- Section 1.1: mount options accumulate instead of replacing fstab options
- Section 1.1: prelim mount facts, remount_tmp.yml and paired mount handlers added
- Audit bridge template renamed lockdown_audit.yml.j2
- Added missing audit_bin_validate_certs
- Bridge template: ssh and faillock vars no longer hardcoded
- 1.2.4: yum.conf -> dnf.conf
- ansible_facts bracket notation applied
- tmp.mount.j2: managed-by-Ansible header and typo
- Linting: .yamllint key fixed, .pre-commit-config indentation
- Idempotency verified on host: 147 -> 4 -> 2 changed over three runs
- audit benchmark renamed to 1.0.0, v dropped
- audit goss location moved to krameff
- ansible dot notation replaced
- set -o pipefail and args executable added to all piped shell tasks (110 changes, 51 lint findings -> 1)
- amzn2023cis_shell_executable added to vars, replacing undefined default_shell references
- authselect profile check: rc 2 accepted, authselect exits 2 when no profile is selected and pipefail stopped masking it
- Workflows: actions/checkout v6.0.2 -> v7.0.0
- README: Twitter badge migrated to X
- .gitignore: prompt.md and test_inv added
- 1.4.1: grub file modes octal -> symbolic, when moved above loop
- post.yml: tags added to Update sysctl
- Removed orphans: check_prereqs.yml, aide.cron.j2, crypt_audit_procs.conf.j2, 4 unused handlers
- README updates and updated contributing and contributors

## 2026_MAY_QA2

- 2026 May follow-up QA pass
  - Fixed warn_control_id placement: moved from block level to task level in 19 locations (post.yml, cis_1.1.2-8.x, cis_1.2.x, cis_1.6.1.x, cis_2.4.yml, cis_3.4.2.x, cis_4.6.1.x, cis_5.1.2.x, cis_6.2.x)
  - Fixed 1.1.8.1 subtask title: was "Ensure separate partition exists for /home" (copy-paste from 1.1.7.1), now "Ensure /dev/shm is a separate partition"
  - Fixed 2.2.12 subtask typo: "smpd" -> "snmpd" in two subtask titles
  - Fixed 2.2.18 subtask inconsistency: "rsync service" -> "rsyncd service" in one subtask title
  - Added update_audit_template: false and default_shell: /bin/bash to public AMAZON2023-CIS/vars/main.yml
  - Rule coverage: 243/243 (100%)
  - QA tools: 0 issues (coverage, var_naming, register_order, yamllint)
  - Cross-repo: 14 PASS / 0 FAIL / 3 WARN (no regressions from prior pass)

## 1.3.0 based on v1.0.0

- Full QA pass with automated tooling and molecule testing
- Fixed min_ansible_version: 2.10.1 -> 2.16.1 (meta/main.yml and vars/main.yml)
- Fixed company name casing: MindPoint Group - A Tyto Athene Company (meta, vars, LICENSE)
- Added missing toggle: amzn2023cis_rule_6_1_13 (Ensure SUID and SGID files are reviewed)
- Created vars/is_container.yml with comprehensive container-incompatible rule list
- Fixed container detection: added community.docker.docker connection type
- Fixed SSH handler: added sshd -t validation before restart using listen chain
- Fixed handler register order: register before failed_when/changed_when
- Fixed register order in tasks (cis_1.2.x, cis_1.6.1.x, cis_5.1.1.x)
- Fixed file mode inconsistencies: octal and absolute symbolic modes to relative
- Fixed SSH allowusers when clause for container/root environments
- Added container guard to Restart auditd handler
- Removed export_badges_public.yml from private repo workflows
- Removed duplicate Changelog.md (standardized on CHANGELOG.md)
- Removed incorrect galaxy_tags (stig, disa) from meta/main.yml
- Created molecule scenarios (default, localhost, wsl)
- Molecule converge passing with audit enabled
- Idempotency verified (second run changed=4, audit-related only)
- Audit results: 322 tests, 19 failures (container-skipped rules)
- Fixed handler notify mismatch: added listen: Restart auditd to auditd handler
- Fixed amzn2023cis_pam_faillock dict notation to flat vars in cis_4.4.x.yml
- Fixed hardcoded amzn2023cis_rule_2_4: true in goss template
- Added amzn2023cis_rule_6_1_13 to goss template
- Fixed missing handler "update auditd" notify reference in cis_5.2.3.x.yml
- Fixed rule 5.2.3.18 changed_when -> when clause
- Added crond to molecule prepare service start list
- Fixed 1.7.2/1.7.3: write directly to /etc/issue and /etc/issue.net as regular files (Amazon Linux ships these as symlinks to /usr/lib/ which report mode 777 in goss)
- Fixed 1.7.5/1.7.6: permission tasks now target /etc/ paths per CIS benchmark
- Fixed 6.1.x off-by-one shift: renumbered 6.1.2-12 to 6.1.3-13, added new 6.1.2 for CIS duplicate /etc/passwd entry (addresses #162)
- Rule coverage: 243/243 (100%)
- Cross-repo: 14 PASS / 0 FAIL / 3 WARN
- Audit results: 322 tests, 20 failures (container-skipped rules)
- Fixed 4.6.6 root password check: accepts any encryption method, not just SHA512 (addresses #172) — Thank you @dean-kirby

## 1.2.8 based on v1.0.0

- March26_align branch
  - Version alignment updated
  - Naming and company name updates
  - Titles updated for alignment
  - Default settings added
  - 2.2.18: tidy up legacy var
  - Linting applied
  - Audit: version update, latest versions aligned
  - Audit: separated fails, YAML headers
  - Audit: removed legacy setting and content
  - lint updates
  - title and meta alignment
  - audit sync on vars naming
  - 4 -> 2 spacing
  - var renaming to remove sub options for easier var override
  - initial private release

## 1.2.7 based on v1.0.0

- 2026 Jan Updates
  - QA and linting fixes
  - Fixed spelling errors in README.md, CONTRIBUTING.rst, and task files
  - Updated .ansible-lint config to remove deprecated options
  - Updated .yamllint config to use consistent spacing (matches repo style)
  - YAML lint passing
  - Update ReadMe

## 1.2.4 based on v1.0

- 2025 Oct
  - Improvements and QA Fixes
  - #135 thanks to @gee-mo
  - workflow updates
  - audit updates
  - new files and logic
  - max-concurrency added
  - linting and alignment
  - variable standards updated
  - new readme added
  - addresses #140, Thank you @joffotron

## 1.0.2 based on v1.0

- #13 addressed
- #75
- #82

- audit updated removed jmespath dependency and improved functionality
- workflows updated to improved mechanism
- pre-commit updates

## 1.0.1

- thanks to @DianaMariaDDM
  - #59
  - #60
  - #61
  - #62

- #64 thanks to @tom-henderson

- extended with new options to force changes for 4.6.1.1|2|3 default false
  - amzn2023cis_force_user_maxdays
  - amzn2023cis_force_user_mindays
  - amzn2023cis_force_user_warndays

- pre-commit updates

- general tidy up

## 1.0 Multiple changes

- Audit binary updated goss 0.4.4
- audit_only option now added
  - audit_only: true

- Many Prs and associated issues
  massive thanks to @DianaMariaDDM for all the PRs and Issues and time

## 0.91

- issue #2 thanks to @babinskiy
- moved to self hosted action after forking from arillso

## Initial release 0.9
