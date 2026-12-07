+++
title = "Statime PTP (archived)"
slug = "statime-ptp"
template = "projects/project.html"

[extra]
summary = "<p>Tbd</p>"

links = [
    { name = "GitHub", href = "https://github.com/pendulum-project/statime" },
    { name = "Docs", href = "https://docs.statime.pendulum-project.org/" },
    { name = "Roadmap", href = "#roadmap" },
    { name = "News", href = "#news" }
]

funders = [
    "nlnetfoundation", 
    "meinberg"
]

supporters = [
    "sta",
    "ngi-assure",
    "sidnfonds"
]

blogposts = [
    "A new name for ntpd-rs - Statime",
    "Announcing ntpd-rs in Ubuntu",
    "ISPCS paper: Estimating noise for clock-synchronizing Kalman filters",
    "Statime vs Linux PTP - Comparison of precision",
    "Sovereign Tech Fund invests in Pendulum"
]
+++

*<span style="padding: 10px;display: inline-block;font-size: smaller; border: 1px solid rgba( 230, 154, 141, 0.5)">Notice: The original Statime PTP project is part of the new Statime that offers NTP, NTS, CSPTP and PTP support. See [the new Statime page](/projects/ntpd-rs)</span>* 

Statime is a library providing an implementation of the Precision Time Protocol, version 2.1 (IEEE1588-2019). It provides all the building blocks to setup PTP ordinary and boundary clocks. On modern Linux kernels, the `statime-linux` crate provides a ready to use PTP daemon.

Statime is part of our [Time synchronization initiative](/initiatives/time-synchronization/).

### What we've done

The development of Statime PTP started in 2022 with funding from [NLnet Foundation](https://nlnet.nl), resulting in the initial release supporting a slave-only PTP ordinary clock. 

Over the next two years Statime evolved towards a feature-complete PTP implementation, supporting the Default and Data Centre profiles. We achieved [on-par clock stability with Linux PTP](https://tweedegolf.nl/en/blog/129/statime-vs-linux-ptp-comparison-of-precision).

Statime PTP now provides strong synchronization performance and accurate synchronization error estimates without manual tuning. See the paper [Estimating noise for clock-synchronizing Kalman filters](https://tweedegolf.nl/en/blog/138/ispcs-paper-estimating-noise-for-clock-synchronizing-kalman-filters).

In late 2025, we started the experimental implementation of the novel [Client Server PTP](https://standards.ieee.org/ieee/1588.1/11644/) (CSPTP); see [the new Statime page](/projects/ntpd-rs), using the Statime PTP library.

In December 2026, Statime PTP became part of the new Statime, that offers support for multiple time synchronization protocols, not just PTP.

### Roadmap

- 2026 Q3: Experimental Client Server PTP with NTS in ntpd-rs (funded by [Meinberg](https://www.meinbergglobal.com/))
- 2026 Q3: Clock synchronization library (funded by [NLnet](https://nlnet.nl/project/ntpd-rs-NTPv5/))
- 2026 Q4: Merge Statime PTP into the new Statime

For future work see [the new Statime project page](/projects/ntpd-rs/).

### Support us

Please [get in touch with us](/support), if you are interested in financially supporting us.
