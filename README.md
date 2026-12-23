# Free DNS Hosting Checklist

Before pointing a domain at a free DNS provider, check:

- [ ] Record types: A, AAAA, CNAME, MX, TXT, SRV, CAA
- [ ] TTL minimums low enough for a fast rollback
- [ ] DNSSEC support and key rollover
- [ ] Anycast / region coverage near your users
- [ ] Monthly query caps and how they are counted
- [ ] API / automation for records as code
- [ ] Propagation speed, measured in practice
- [ ] Zone export / backup you can restore elsewhere
- [ ] Quota end: pause, bill, or delete the zone?

One free-tier checklist like this every day: https://t.me/day_method
