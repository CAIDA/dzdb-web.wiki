
| dns.coffee | dzdb |
| ---------- | ---- |
| None | `/root` |
| None | `/zones` |
| None | `/counts` (limit 300 weeks) |
| None | `/counts/all` (limit 300*1200, arbitrary) |
| None | `/counts/root` (limit 5 years) |
| None | `/counts/zone/{zone}` (limit 5 years) |
| `/zones/{zone}` | `/zones/{zone}` (includes nameservers, limit 100) |
| `/zones/{zone}/nameservers/archive` (configurable limit) | included above |
| `/zones/{zone}/nameservers/current` (configurable limit) | included above |
| `/random` | `/random` |
| `/domains/{domain}` | `/domains/{domain}` (includes nameservers, limit 100) |
| `/domains/{domain}/nameservers/archive` (configurable limit) | included above |
| `/domains/{domain}/nameservers/current` (configurable limit) | included above |
| `/nameservers/{nameserver}` | `/nameservers/{nameserver}` (includes domains and IPs, limit 100) |
| `/nameservers/{nameserver}/domains/archive` (configurable limit) | included above |
| `/nameservers/{nameserver}/domains/current` (configurable limit) | included above |
| `/nameservers/{nameserver}/ipv4/archive` (configurable limit) | included above |
| `/nameservers/{nameserver}/ipv4/current` (configurable limit) | included above |
| `/nameservers/{nameserver}/ipv6/archive` (configurable limit) | included above |
| `/nameservers/{nameserver}/ipv6/current` (configurable limit) | included above |
| None | `/ip` (query prefix, limit 100 for small mask lengths) |
| `/ip/{ip}` | `/ip/{ip}` (includes domains and nameservers, limit 100) |
| `/ip/{ip}/nameservers/archive` (configurable limit) | included above |
| `/ip/{ip}/nameservers/current` (configurable limit) | included above |
| `/feeds/domains/new/date/{date}` (no limit or pagination) | `/feeds/new/date/{date}` (no limit or pagination) |
| `/feeds/domains/old/date/{date}` (no limit or pagination) | `/feeds/old/date/{date}` (no limit or pagination) |
| `/feeds/domains/moved/date/{date}` (no limit or pagination) | `/feeds/moved/date/{date}` (no limit or pagination) |
| `/feeds/nameservers/new/date/{date}` (no limit or pagination) | `/feeds/ns/new/date/{date}` (no limit or pagination) |
| `/feeds/nameservers/old/date/{date}` (no limit or pagination) | `/feeds/ns/old/date/{date}` (no limit or pagination) |
| `/feeds/nameservers/moved/date/{date}` (no limit or pagination) | `/feeds/ns/moved/date/{date}` (no limit or pagination) |
| None | `/feeds/new/search/{search}` (no limit or pagination) |
| None | `/feeds/old/search/{search}` (no limit or pagination) |
| None | `/feeds/moved/search/{search}` (no limit or pagination) |
| None | `/research/active_ips/{date}` |
| None | `/research/ipnszonecount/{ip}` |