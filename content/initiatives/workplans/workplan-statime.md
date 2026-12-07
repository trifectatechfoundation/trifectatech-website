+++
title = "Statime"
slug = "statime"
template = "initiatives/workplans/workplan.html"

[extra]
backLink = "projects/ntpd-rs"
backTitle = "Back to project: Statime"
+++

*<span style="padding: 10px;display: inline-block;font-size: smaller; border: 1px solid rgba( 230, 154, 141, 0.5)">**Notice:** Statime was formerly named ntpd-rs. In December 2026, we announced the name change, as of version 2.0. [This blog post](/blog/new-name-for-ntpd-rs-statime#when-will-this-happen-and-what-are-the-consequences) has the specifics. The 1.9 version and any 1.9.x update versions will remain available under the ntpd-rs name. Also see the [1.9 documentation](https://docs.ntpd-rs.pendulum-project.org/1.9.0/).</span>* 

## Roadmap

- 2026 Q3: [Experimental Client Server PTP with NTS in ntpd-rs](#milestone-4-client-server-ptp) (funded by Meinberg)
- 2026 Q4: [Clock synchronization library](#milestone-5-clock-synchronization-library) (funded by [NLnet](https://nlnet.nl/project/ntpd-rs-NTPv5/))
- 2027 Q1: [Features for Mainstream Adoption by Linux Distributions](#milestone-6-features-for-mainstream-adoption-by-linux-distributions) (funded by [Canonical](https://canonical.com))
- 2027: [Automotive profile](#milestone-7-automotive-profile) (pending funding)

---

## In progress milestones

### Milestone 4: Client Server PTP

This milestone will add experimental Client Server PTP with NTS to Statime (formerly: ntpd-rs).
During 2026, as the IEEE spec evolves, the implementation will be updated.

* Experimental implementation for Client Server PTP in Statime
* Updates to the implementation as the spec evolves

This work is supported by [Meinberg](https://www.meinbergglobal.com/).

### Milestone 5: Clock synchronization library

This milestone will extract shared clock synchronization functionality in ntpd-rs and and Statime. 

* Improved clock synchronization performance used for both NTP and PTP
* Released as part of Statime 2.x (formerly: ntpd-rs)

This work is supported by [NLnet](https://nlnet.nl/project/ntpd-rs-NTPv5/).

### Milestone 6: Features for Mainstream Adoption by Linux Distributions

This milestone will ship improvements and features to prepare Statime (formerly: ntpd-rs) for use in major Linux distributions. 

This work is supported by [Canonical](https://canonical.com/), see [Ntpd-rs: it’s about time!](https://discourse.ubuntu.com/t/ntpd-rs-its-about-time/79154).

--- 

## Future work

### Milestone 7: Automotive profile

This milestone adds the automotive profile to the statime library and deamon, according to Automotive Ethernet AVB.

- **Implementation:** Support for Generalized Precision Time Protocol (gPTP)
- **Improvements:** Automotive specific fixes for Automotive Ethernet AVB
- **Documentation:** Documentation of automotive profile options and example configuration

Status: *Pending funding*. Requested funding €25.000.