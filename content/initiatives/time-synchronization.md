+++
title = "Time synchronization"
slug = "time-synchronization"
template = "initiatives/initiative.html"

[taxonomies]
category = ["infrastructure"]

[extra]
summary = "<p>Reliable, securely synchronized time is a building block for the Internet and other critical infrastructure.</p>"

projects = [
    "statime",
    "sectime"
]

custom_menu_links = [
    { name = "ntpd-rs", href = "/projects/statime" }
]

funders = [
    "nlnetfoundation",
    "ngi-zero-core",
    "canonical",
    "icann"
]

supporters = [
    "sta",
    "prossimo",
    "sidnfonds",
    "ngi-zero-entrust",
    "ngi-assure",
    "tweedegolf",
    "aws"
]

blogposts = [
    "A new name for ntpd-rs - Statime",
    "Introducing sectime",
    "Announcing ntpd-rs in Ubuntu",
    "Video: Securing time with NTS (FOSDEM26)",
    "ntpd-rs now supports version 5 of the Network Time Protocol",
    "Enabling pools in NTS",
    "ISPCS paper: Estimating noise for clock-synchronizing Kalman filters",
    "More Memory Safety for Let’s Encrypt: Deploying ntpd-rs",
    "A safe Internet requires secure time",
    "Providing official Fedora Linux RPM packages for ntpd-rs and sudo-rs",
    "Sovereign Tech Fund invests in Pendulum"
]
+++

Reliable, securely synchronized time is a building block for the Internet and other critical infrastructure.

This initiative provides modern, memory-safe implementations of the Network Time Protocol and Precision Time Protocol and creates open services that boost secure time synchronization.

### What We've Done

Our Network Time Protocol implementation, Statime (formerly: ntpd-rs), is stable. It is packaged for, for example, Fedora, Debian and Ubuntu and [deployed at Let's Encrypt](https://letsencrypt.org/2024/06/24/ntpd-rs-deployment).

In 2025, we started work on a pool management system for NTS servers to facilitate the adoption of Network Time Security (NTS). This project completes in early 2027, see the [Sectime.org](/projects/sectime) project page.

In July of 2026, work started to prepare Statime to become [the default time synchronization utility on Ubuntu](/blog/announcing-ntpd-rs-as-default-on-ubuntu/).

In November 2026, we announced [sectime.org](https://sectime.org), the service that offers secure time to the Internet, see our blog post [Introducing sectime.org: a pool of secure time servers](/blog/sectime-org-a-pool-of-secure-time-servers).

In December 2026, [we announced version 2.0](/blog/new-name-for-ntpd-rs-statime) and the name change from ntpd-rs to its new name: Statime. The new version is a multi-protocol time utility offering NTP, NTS and CSPTP support.

*<span style="padding: 10px;display: inline-block;font-size: smaller; border: 1px solid rgba( 230, 154, 141, 0.5)">Notice: The original, previously separate project, Statime PTP, is now part of the new Statime. The old Statime PTP project page can be found [here](/projects/statime-ptp).</span>* 

### Roadmap

See the [Statime](/projects/ntpd-rs) and [Sectime.org](/projects/sectime) project pages.




        
