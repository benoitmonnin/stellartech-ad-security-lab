# Recovery incident — DC1 restart

## Context and impact
Initial replication was healthy. The controlled DC1 shutdown was followed by successful DC2 discovery and a domain-user PowerShell process with a newly timestamped Kerberos ticket. DC1 was then restarted. Its network reachability and five core Windows services were confirmed, but replication recovery was not confirmed.

## Observed findings
- DC2 reported RPC error 1722 when querying replication after DC1 restarted.
- DC1 reported DNS lookup error 8524 for inbound replication from DC2. Both directions had failures in the summary.
- DC1 resolved DC2's host record via both its local resolver and DC2's DNS service; this does not prove all replication-specific records resolve.
- DC1 used loopback DNS only; DC2 had its own loopback resolvers and DC1. This is a redundancy concern, not a confirmed root cause.
- The displayed clocks differed by approximately one hour even though both reported Romance Standard Time (UTC+01:00). The source of time synchronization and true offset were not further investigated; clock skew is a plausible contributor, not a proven explanation for the DNS/RPC errors.

## Open items / acceptance criteria
If the lab is resumed, verify Windows Time status and actual offset, validate AD-specific DNS records, verify RPC connectivity and retry replication after resolving the underlying issue. Accept failback only after both controllers show successful recent replication across all partitions without errors. A full fresh interactive logon and direct KDC attribution would strengthen the failover evidence.

## Lessons
- Distinguish failover success from failback success.
- Validate identity, DNS, directory replication and time synchronization independently.
- Preserve evidence of unresolved faults instead of reporting an unverified success.
- No remediation was performed after the timezone comparison; the exercise was stopped intentionally.
