+++
title = "Statime (formerly: ntpd-rs)"
slug = "statime"
aliases = ["/projects/ntpd-rs/"]
template = "projects/project.html"

[extra]
summary = "<p>Tbd</p>"

links = [
    { name = "GitHub", href = "https://github.com/trifectatechfoundation/statime" },
    { name = "Docs", href = "https://docs.ntpd-rs.pendulum-project.org/" },
    { name = "Roadmap", href = "#roadmap" },
    { name = "News", href = "#news" }
]

funders = [
    "nlnetfoundation",
    "ngi-zero-core",
    "meinberg",
    "canonical"
]

supporters = [
    "sta",
    "prossimo",
    "sidnfonds",
    "ngi-assure",
    "tweedegolf",
    "aws"
]

blogposts = [
    "A new name for ntpd-rs - Statime",
    "Announcing ntpd-rs in Ubuntu",
    "ntpd-rs now supports version 5 of the Network Time Protocol",
    "More Memory Safety for Let’s Encrypt: Deploying ntpd-rs",
    "Providing official Fedora Linux RPM packages for ntpd-rs and sudo-rs",
    "Sovereign Tech Fund invests in Pendulum"
]
+++

Statime is a tool for synchronizing your computer's clock, implementing the Network Time Protocol (NTP), Client Server Precision Time Protocol (CSPTP) and Network Time Security (NTS) protocols. It is written in Rust, with a focus on security and stability, and includes both client and server support.

Statime is part of our [Time synchronization initiative](/initiatives/time-synchronization/).

*<span style="padding: 10px;display: inline-block;font-size: smaller; border: 1px solid rgba( 230, 154, 141, 0.5)">**Notice:** Statime was formerly named ntpd-rs. In December 2026, we announced the name change, as of version 2.0. [This blog post](/blog/new-name-for-ntpd-rs-statime#when-will-this-happen-and-what-are-the-consequences) has the specifics. The 1.9 version and any 1.9.x update versions will remain available under the ntpd-rs name. Also see the [1.9 documentation](https://docs.ntpd-rs.pendulum-project.org/1.9.0/).</span>* 

### What we've done

Statime is stable. It is packaged for, for example, Fedora, Debian and Ubuntu and [deployed at Let's Encrypt](https://letsencrypt.org/2024/06/24/ntpd-rs-deployment).

### What's next

2026 will see major developments for Statime, including support for NTS pooling and CSPTP, resulting in the release of Statime 2.0 at the end of the year.

Additionally, work is in progress to support PTP in Statime as part of our quest to create a single time synchronization utility that supports both NTP and PTP.

### Roadmap

- 2026 Q4: Experimental Client Server PTP with NTS (funded by [Meinberg](https://www.meinbergglobal.com/))
- 2026 Q4: New clock synchronization library (funded by [NLnet](https://nlnet.nl/project/ntpd-rs-NTPv5/))
- 2027 Q1: Release of Statime 2.0

See the [Statime workplan](/initiatives/workplans/statime) for details.

### History

The initial development of Statime (formerly: ntpd-rs) was started and funded by the [Internet Security Research Group](https://www.abetterinternet.org/) as part of the [Prossimo project](https://www.memorysafety.org/).

### Support us

Please [get in touch with us](/support), if you are interested in financially supporting us.
