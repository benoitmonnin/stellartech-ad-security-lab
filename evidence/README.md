# Evidence index

Curated training screenshots; local lab names and RFC1918 addresses may remain. Screenshots are evidence of observed results, not a production audit. Selected captures are cropped or masked to avoid publishing ticket material or identifiers. Review before publishing.

| Evidence | Observation |
|---|---|
| [01-agdlp-group-membership](./01-agdlp-group-membership.png) | Global and domain-local membership, all three departments |
| [02-ntfs-permissions](./02-ntfs-permissions.png) | Department-specific Modify permissions; SYSTEM and Administrators Full Control |
| [03-smb-permissions](./03-smb-permissions.png) | Department-specific Change permissions and administrator Full Control |
| [04-engineering-write-test](./04-engineering-write-test.png) | Test file created in Engineering share |
| [05-hr-access-denied](./05-hr-access-denied.png) | Engineering user refused HR share access |
| [06-wallpaper-policy](./06-wallpaper-policy.png) | Corporate wallpaper GPO configuration |
| [07-domain-gpo-links](./07-domain-gpo-links.png) | PasswordPolicy link order and departmental GPO links |
| [08-domain-password-policy](./08-domain-password-policy.png) | Effective default domain password and lockout settings (GUID masked) |
| [09-wallpaper-applied](./09-wallpaper-applied.png) | Wallpaper visible in test session |
| [10-control-panel-blocked](./10-control-panel-blocked.png) | Control Panel restriction |
| [11-command-prompt-blocked](./11-command-prompt-blocked.png) | Interactive cmd restriction |
| [12-registry-editor-blocked](./12-registry-editor-blocked.png) | Registry Editor restriction |
| [13-dc2-promotion-options](./13-dc2-promotion-options.png) | Additional writable DC, DNS and GC settings |
| [14-replication-before-failover](./14-replication-before-failover.png) | Both controllers: zero replication failures before outage |
| [15-dns-sysvol-netlogon](./15-dns-sysvol-netlogon.png) | DC2 DNS lookup and SYSVOL/NETLOGON availability |
| [16-dns-srv-records](./16-dns-srv-records.png) | DC2 DNS returns both controller service records |
| [17-dc2-health-check](./17-dc2-health-check.png) | Connectivity and Advertising passed |
| [18-dc-locator-failover](./18-dc-locator-failover.png) | DC1 unreachable; DC2 discovered from SRV1 (GUID masked) |
| [19-kerberos-authentication](./19-kerberos-authentication.png) | Anakin identity and TGT metadata during outage (sensitive sections masked) |
| [20-dc1-services-restored](./20-dc1-services-restored.png) | DC1 essential services running after restart |
| [21-replication-recovery-issue](./21-replication-recovery-issue.png) | Post-restart replication errors 1722 and 8524 |
| [22-timezone-comparison](./22-timezone-comparison.png) | Both controllers configured for the same time zone |
