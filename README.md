# Dedione review: is the $12.99/year VPS usable, which China route should you choose, and why does the refund policy say both 30 days and 12 hours? (full plan tables + test IPs)

Dedione's entry price is $2/month for a 512MB Kansas VPS (that plan currently shows 0 available on the official store page), and the annual specials start at $12.99/year. What you're paying for here is route choice and native US IPs. What you're accepting is weak CPU performance and support that three Trustpilot reviewers describe as missing in action.

The rest of this review is the detail behind that summary: every plan listed on the store, the difference between Global, China Direct Optimized, CMIN2 and CN2 GIA, the June 2026 benchmark numbers from a Kansas sample, and the specific complaints that should change how you buy.

One naming note before the tables: some third-party pages spell the brand "DediOne", and the customer panel is WHMCS. Searching either spelling lands on the same provider.

> **Quick pick**
> - **First VPS, light site, script box, clean IP for AI tools:** KC-KVM-1GB at $3.50/month. Monthly billing keeps your exposure to one month while you test.
> - **Ready to pay for a year up front:** 20250927-KC-Special-20.99 at $20.99/year gets 2GB RAM, 40GB NVMe and 4TB of traffic on a 1Gbps port. The $12.99 plan gives you half the RAM and half the traffic for $8 less.
> - **You need a decent return path to mainland China:** LA China Optimized from $7.99/month, or the $25.99/year LA special if it's in stock.
> - **Mobile or Unicom users are your audience:** the CMIN2 + CUII annual plans from $29.99/year.
>
> 👉 [Check current Kansas City VPS stock and pricing](https://dedione.com/aff.php?aff=786&pid=190)

## Every Dedione plan on the store

Prices below come from two places. The Kansas KVM and annual special figures match the official store pages. The Los Angeles monthly plans, CMIN2/CN2 GIA annual plans and dedicated servers come from a full catalogue published in June 2026 with product IDs and test IPs; treat those as a reference point and confirm on the order page, since six months is long enough for a host to reprice.

### Kansas City KVM (Global network, 1Gbps unmetered)

| Plan | Specs | Network | Price | Order |
| --- | --- | --- | --- | --- |
| KC-KVM-512MB | 1 vCore / 512MB / 10GB NVMe | 1Gbps, unmetered, 1 IPv4 + 2 IPv6 | $2.00/mo | [Order 512MB](https://dedione.com/aff.php?aff=786&pid=189) (0 available) |
| KC-KVM-1GB | 1 vCore / 1GB / 20GB NVMe | 1Gbps, unmetered, 1 IPv4 + 2 IPv6 | $3.50/mo | [Order 1GB](https://dedione.com/aff.php?aff=786&pid=190) |
| KC-KVM-2GB | 1 vCore / 2GB / 40GB NVMe | 1Gbps, unmetered, 1 IPv4 + 2 IPv6 | $7.00/mo | [Order 2GB](https://dedione.com/aff.php?aff=786&pid=191) |
| KC-KVM-4GB | 2 vCores / 4GB / 80GB NVMe | 1Gbps, unmetered, 1 IPv4 + 2 IPv6 | $15.00/mo | [Order 4GB](https://dedione.com/aff.php?aff=786&pid=192) |
| KC-KVM-8GB | 4 vCores / 8GB / 160GB NVMe | 1Gbps, unmetered, 2 IPv4 + 2 IPv6 | $30.00/mo | [Order 8GB](https://dedione.com/aff.php?aff=786&pid=193) |
| KC-KVM-12GB | 6 vCores / 12GB / 240GB NVMe | 1Gbps, unmetered, 2 IPv4 + 2 IPv6 | $45.00/mo | [Order 12GB](https://dedione.com/aff.php?aff=786&pid=194) |

Test IP for this group: **185.34.144.8**.

### Kansas City HDD RAID10 (large storage, 1Gbps unmetered)

| Plan | Specs | Storage | Price | Order |
| --- | --- | --- | --- | --- |
| KC-HDD-1TB | 1 vCore / 1GB | 1TB HDD RAID10 | $5.00/mo | [Order 1TB](https://dedione.com/aff.php?aff=786&pid=195) |
| KC-HDD-2TB | 1 vCore / 2GB | 2TB HDD RAID10 | $10.00/mo | [Order 2TB](https://dedione.com/aff.php?aff=786&pid=196) |
| KC-HDD-3TB | 1 vCore / 3GB | 3TB HDD RAID10 | $15.00/mo | [Order 3TB](https://dedione.com/aff.php?aff=786&pid=197) |
| KC-HDD-4TB | 2 vCores / 4GB | 4TB HDD RAID10 | $20.00/mo | [Order 4TB](https://dedione.com/aff.php?aff=786&pid=198) |
| KC-HDD-5TB | 2 vCores / 4GB | 5TB HDD RAID10 | $25.00/mo | [Order 5TB](https://dedione.com/aff.php?aff=786&pid=199) |
| KC-HDD-6TB | 4 vCores / 8GB | 6TB HDD RAID10 | $30.00/mo | [Order 6TB](https://dedione.com/aff.php?aff=786&pid=200) |
| KC-HDD-7TB | 4 vCores / 8GB | 7TB HDD RAID10 | $35.00/mo | [Order 7TB](https://dedione.com/aff.php?aff=786&pid=201) |
| KC-HDD-8TB | 8 vCores / 16GB | 8TB HDD RAID10 | $40.00/mo | [Order 8TB](https://dedione.com/aff.php?aff=786&pid=202) |

These are the plans to look at if you need backup space or a media archive. The CPU on the 1TB and 2TB tiers is the same weak single core as the cheapest KVM, so don't plan to transcode anything on them.

### Annual specials (cheapest way in, limited stock)

| Plan | Specs | Network | Price | Order |
| --- | --- | --- | --- | --- |
| 20250927-KC-Special-12.99 | 1 vCore / 1GB / 20GB NVMe | 1Gbps, 2TB traffic, 1 IPv4 | $12.99/yr | [Order $12.99 KC annual](https://dedione.com/aff.php?aff=786&pid=203) |
| 20250927-KC-Special-20.99 | 1 vCore / 2GB / 40GB NVMe | 1Gbps, 4TB traffic, 1 IPv4 + 2 IPv6 | $20.99/yr | [Order $20.99 KC annual](https://dedione.com/aff.php?aff=786&pid=204) |
| 20250927-KC-Special-40.99 | 2 vCores / 4GB / 80GB NVMe | 1Gbps, 8TB traffic, 1 IPv4 + 2 IPv6 | $40.99/yr | [Order $40.99 KC annual](https://dedione.com/aff.php?aff=786&pid=205) |
| 20260616-KC.VPS.CN.1C1G30G-Special-12.99 | 1 vCore / 1GB / 30GB NVMe | 100Mbps unmetered, China Direct Optimized | $12.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (0 available) |
| 20260616-KC.VPS.CN.2C2G50G-Special-25.99 | 2 vCores / 2GB / 50GB NVMe | 200Mbps unmetered, China Direct Optimized | $25.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (28 available) |
| 20260520-LAX.VPS.INTL.1C1G20G-Special-12.99 | 1 vCore / 1GB / 20GB SSD | 1Gbps, 1TB traffic | $12.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (0 available) |
| 20260520-LAX.VPS.CN.1C1G20G-Special-12.99 | 1 vCore / 1GB / 20GB SSD | 100Mbps unmetered, China Direct Optimized | $12.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (0 available) |
| 20260520-LAX.VPS.CN.2C2G40G-Special-25.99 | 2 vCores / 2GB / 40GB SSD | 200Mbps unmetered, China Direct Optimized | $25.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (21 available) |
| 20260606-LAX.VPS.CMIN2.1C1G10G-Special-19.99 | 1 vCore / 1GB / 10GB SSD | 5Mbps, unmetered, CMIN2 + CUII | $19.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (0 available) |
| 20261204-LAX.VPS.CMIN2.1C2G10G-Special-39.99 | 1 vCore / 2GB / 10GB SSD | 10Mbps, unmetered, CMIN2 + CUII | $39.99/yr | [Check availability](https://dedione.com/aff.php?aff=786) (209 available) |

Two things about this table. Stock moves fast: five of these showed zero available at the time of writing, so the honest advice is to check before you plan around a specific SKU. And the $12.99 Kansas plan has two published descriptions. One source lists 20GB NVMe with 2TB of traffic on a 1Gbps port; another lists 30GB NVMe with unmetered traffic at 100Mbps. Verify the specs on the checkout page before paying, because they describe very different machines.

The cost math is worth doing out loud. KC-KVM-1GB on monthly billing runs $3.50 × 12 = **$42 a year** for unmetered traffic and a 1Gbps port. The $20.99 annual special is half that price and doubles the RAM to 2GB, with traffic capped at 4TB. For most small sites 4TB is plenty, so the annual special wins on value; if you expect sustained transfer above that, the monthly 1GB plan is the cheaper mistake.

### Los Angeles monthly: Global vs China Optimized

| Plan | Specs | Network | Price | Order |
| --- | --- | --- | --- | --- |
| LAX.VPS.INTL.2C1G20G | 2 vCores / 1GB / 20GB SSD | Global, 1TB traffic | $3.99/mo | [Order LA Global 1GB](https://dedione.com/aff.php?aff=786&pid=221) |
| LAX.VPS.INTL.2C4G80G | 2 vCores / 4GB / 80GB SSD | Global, 3TB traffic | $15.99/mo | [Order LA Global 4GB](https://dedione.com/aff.php?aff=786&pid=223) |
| LAX.VPS.INTL.UM.2C4G40G | 2 vCores / 4GB / 40GB SSD | Global, unmetered at 200Mbps | $39.00/mo | [Order LA Global unmetered](https://dedione.com/aff.php?aff=786&pid=225) |
| LAX.VPS.CN.2C1G20G | 2 vCores / 1GB / 20GB SSD | China Direct Optimized (AS4134 / 4837 / 58453), 1TB | $7.99/mo | [Order LA CN 1GB](https://dedione.com/aff.php?aff=786&pid=45) |
| LAX.VPS.CN.2C4G80G | 2 vCores / 4GB / 80GB SSD | China Direct Optimized, 3TB | $24.99/mo | [Order LA CN 4GB](https://dedione.com/aff.php?aff=786&pid=47) |
| LAX.VPS.CN.4C8G160G | 4 vCores / 8GB / 160GB SSD | China Direct Optimized, 4TB | $34.99/mo | [Order LA CN 8GB](https://dedione.com/aff.php?aff=786&pid=48) |
| LAX.VPS.CN.UM.1C2G20G | 1 vCore / 2GB / 20GB SSD | China Direct Optimized, unmetered at 30Mbps | $17.99/mo | [Order LA CN unmetered](https://dedione.com/aff.php?aff=786&pid=230) |

Test IPs: **77.73.14.1** (Global), **195.242.178.1** (China Direct Optimized).

Note the port speed on the unmetered China plan: 30Mbps. "Unmetered" on a 30Mbps port is a very different product from unmetered on 1Gbps, and it's the kind of line item people miss when comparing on price alone.

### Los Angeles annual: CMIN2+CUII and CN2 GIA

| Plan | Specs | Route | Price | Order |
| --- | --- | --- | --- | --- |
| LAX.VPS.CMIN2.1C1G10G-Annual | 1 vCore / 1GB / 10GB NVMe / 500GB | CMIN2 (Mobile) + CUII/AS9929 (Unicom) | $29.99/yr | [Order CMIN2 1GB annual](https://dedione.com/aff.php?aff=786&pid=243) |
| LAX.VPS.CMIN2.2C2G20G-Annual | 2 vCores / 2GB / 20GB NVMe / 1TB | CMIN2 + CUII | $59.99/yr | [Order CMIN2 2GB annual](https://dedione.com/aff.php?aff=786&pid=244) |
| LAX.VPS.CMIN2.4C4G50G-Annual | 4 vCores / 4GB / 50GB NVMe / 2TB | CMIN2 + CUII | $119.99/yr | [Order CMIN2 4GB annual](https://dedione.com/aff.php?aff=786&pid=246) |
| LAX.VPS.CN2.1C1G10G-Annual | 1 vCore / 1GB / 10GB NVMe / 500GB | CN2 GIA (Telecom) + CMIN2 + CUII | $59.00/yr | [Order CN2 GIA 1GB annual](https://dedione.com/aff.php?aff=786&pid=239) |
| LAX.VPS.CN2.2C2G20G-Annual | 2 vCores / 2GB / 20GB NVMe / 1TB | CN2 GIA + CMIN2 + CUII | $118.00/yr | [Order CN2 GIA 2GB annual](https://dedione.com/aff.php?aff=786&pid=240) |
| LAX.VPS.CN2.4C4G50G-Annual | 4 vCores / 4GB / 50GB NVMe / 2TB | CN2 GIA + CMIN2 + CUII | $236.00/yr | [Order CN2 GIA 4GB annual](https://dedione.com/aff.php?aff=786&pid=242) |

Test IPs: **188.255.157.1** for the CMIN2 group (newer LA specials list 188.255.157.8), **77.73.8.1** for CN2 GIA.

### Dedicated servers and multi-IP machines

| Plan | Specs | Location / network | Price | Order |
| --- | --- | --- | --- | --- |
| SV1-E3 | E3 series, entry dedicated | Silicon Valley, China Optimized (AS4134 + 4837 + 58453), 100Mbps or 1Gbps unmetered | $45.00/mo | [Order SV1-E3](https://dedione.com/aff.php?aff=786&pid=145) |
| SV2-E5 | Dual E5 | Silicon Valley, China Optimized | $80.00/mo | [Order SV2-E5](https://dedione.com/aff.php?aff=786&pid=152) |
| SV5-E5 | Dual E5 / 64GB RAM | Silicon Valley, China Optimized | $120.00/mo | [Order SV5-E5](https://dedione.com/aff.php?aff=786&pid=155) |
| HK1-E3 | 4C8T / 8GB / 240GB SSD | Hong Kong, 15Mbps | $59.00/mo | [Order HK1-E3](https://dedione.com/aff.php?aff=786&pid=181) |
| HK3-E5 | 6C12T / 16GB / 480GB SSD | Hong Kong, 30Mbps China Premium Network | $79.00/mo | [Order HK3-E5](https://dedione.com/aff.php?aff=786&pid=183) |
| HK5-Gold | Gold 6138, 20C40T / 1TB SSD | Hong Kong | $149.00/mo | [Order HK5-Gold](https://dedione.com/aff.php?aff=786&pid=185) |
| Hong Kong E5-2630L | 32GB / 1TB HDD, 5 + 4×61 usable IPs | Hong Kong, 10Mbps unmetered | $230.00/mo | [Order HK multi-IP](https://dedione.com/aff.php?aff=786&pid=138) |
| KR1-E3 | 4C8T / 16GB / 240GB SSD | Seoul, 10Mbps pure CN2 | $59.00/mo | [Order KR1-E3](https://dedione.com/aff.php?aff=786&pid=175) |
| KR2-E5 | Dual E5-2630L / 32GB / 480GB SSD | Seoul | $79.00/mo | [Order KR2-E5](https://dedione.com/aff.php?aff=786&pid=176) |
| KR4-E3 | 4C8T / 32GB, 30Mbps | Seoul, includes CN2 | $138.00/mo | [Order KR4-E3](https://dedione.com/aff.php?aff=786&pid=178) |
| San Jose E5-2690v2 / 2697v2 | 2TB SSD, 5 + 4×61 usable IPs | San Jose, China Optimized | $410.00/mo | [Order San Jose multi-IP](https://dedione.com/aff.php?aff=786&pid=131) |
| Japan E5-2630L | 16GB / 1TB HDD, 5 + 4×61 usable IPs | Japan, 10Mbps unmetered | $220.00/mo | [Order Japan multi-IP](https://dedione.com/aff.php?aff=786&pid=80) |

The multi-IP boxes exist for one purpose: a /26-ish block of clean addresses with China-optimized routing. At $220 to $410 a month they're aimed at agencies and mail or proxy operations, not at someone comparing $3 VPS plans.

## Which network route do you actually need?

Route names only matter if you have users in mainland China. If your visitors are in Europe or the US, buy the cheapest Global plan and stop reading this section.

**Global** is the unoptimized default. The June 2026 Kansas sample, tested from five mainland nodes (Xi'an Telecom, Chengdu Telecom, Meishan Unicom, Changsha Mobile, Jiangmen Mobile), averaged around **215ms**. Traceroutes showed Telecom and Unicom heading to Los Angeles first and then crossing back inland to Kansas; Mobile hit a Mobile LA node with largely internal hops after that. Return traffic left the US through Los Angeles on all three carriers. 215ms is workable for a website and fine for SSH with keepalives, and bad for anything interactive.

**China Direct Optimized**, labeled with AS4134, AS4837 and AS58453, is the China Telecom, China Unicom and China Mobile backbone mix. It's the default choice for a small site with mainland readers, and it's what most of the cheap LA annual specials run on. Port speeds on the budget plans are capped at 100 or 200Mbps with unmetered transfer.

**CMIN2 + CUII** targets Mobile via CMIN2 (AS58807) and Unicom via CUII (AS10099 / AS9929). Pick this when your audience skews toward Mobile or Unicom mobile data rather than Telecom home broadband.

**CN2 GIA** adds the premium Telecom path on top of CMIN2 and CUII. It costs roughly double the CMIN2 equivalent: $59/year versus $29.99/year for the same 1GB configuration. That premium is worth it only if Telecom latency is the thing your users complain about.

## What performance to expect (June 2026 Kansas sample)

A third-party test published in June 2026 ran on a Kansas machine at 144.225.6.1, which is also the test IP listed for the Kansas China-optimized specials. The setup was KVM, an unidentified CPU at roughly 2.1GHz, BBR enabled, IPv4 and IPv6 both live, network on AS7488.

- **UnixBench:** 681 single-core, 1310 dual-core. The reviewer's own verdict was that CPU performance is weak, and the numbers back that up.
- **FIO 4K:** 226.68MB/s read and 227.28MB/s write, about 56.6K and 56.8K IOPS. Disk performance is genuinely good for this price bracket.
- **Latency:** roughly 215ms average across mainland nodes, with download speeds varying by time of day and province.

Translated into buying advice: static sites, small WordPress installs, Docker containers, bots, tunnels and cron jobs all run fine on this. Long compiles, video transcoding, game servers, heavy single-threaded applications and anything that bills by CPU second will disappoint you. If that's your workload, the $45/month SV1-E3 dedicated box is the honest entry point in this catalogue, or you look at a different provider entirely.

## Native IP and what it unlocks (ping these before you buy)

The Kansas sample's IPv4 was a native US address. TikTok, ChatGPT, Claude, Gemini, Disney+, Netflix, Reddit and Steam currency checks all passed. The IPv6 address was also native US and cleared ChatGPT, Disney+, Netflix, Claude and Gemini, but TikTok did not work reliably over IPv6. If TikTok matters, force IPv4.

Dedione publishes test IPs for most locations, which is more than most budget hosts do. Ping them from your own connection before ordering, ideally at the hour you actually expect traffic:

- Kansas City Global: **185.34.144.8**
- Kansas City China-optimized: **144.225.6.1**
- Los Angeles Global: **77.73.14.1**
- Los Angeles China Direct Optimized: **195.242.178.1**
- Los Angeles CMIN2 + CUII: **188.255.157.1**
- Los Angeles CN2 GIA: **77.73.8.1**

A traceroute will tell you more than a ping here. You're looking for whether your own carrier takes a clean path or detours, and that answer changes by province and by ISP.

## The complaints, the refund contradiction and the unanswered ticket

Dedione scores **2.8 out of 5 on Trustpilot from three reviews**, all posted in the last twelve months. Three reviews is a tiny sample, and Trustpilot states that it does not fact-check the claims in them. That context cuts both ways: you can't conclude the host is broken from three posts, and you can't dismiss them either, because all three describe the same failure mode.

**The provisioning and support complaints.** A December 2026 review describes a 40GB VPS where Ubuntu 24.04 showed only 2.92GB of usable space after repeated reinstalls. Support suggested trying a different Linux distribution. The customer fixed it by expanding the root partition and resizing the filesystem, then got no reply on a PTR record request for a mail server. An October 2026 review of a dedicated server says 24/7 IPMI was advertised, but the panel delivered a Toplink DCIM VNC console with no native IPMI and no custom ISO mounting. The console menus were Chinese-only with no English switch. Debian was ordered and AlmaLinux was installed. The account was later closed, and the payment was eventually refunded.

**The security complaint.** A customer on the $12.99/year plan reported a root-level compromise on 7 December 2026, a clean reinstall on 10 December, and the same day unauthorized virtual-console activity plus a forced reboot, with a malicious service written to disk roughly 7.7 seconds before the kernel booted. That timing points at the panel, VNC or host layer rather than the guest OS. Ticket #292185 on 12 December included a full timeline and a 21-point audit list, asking for log preservation, termination and a $7.72 pro-rata refund. The reply on 13 December was two sentences: the VPS is self-managed, and "our host has no problem". None of the 21 points were answered and the refund was not addressed.

Read those together and the pattern is support depth, not hardware. Automated provisioning and WHMCS billing appear to work; human response is where it falls apart.

**The refund policy contradicts itself across four documents.** The homepage advertises a 30-Day Money-Back Guarantee. A KVM product page states a 12 Hours Money Back Guarantee. A third-party directory lists 24 hours, with 12 hours for Silicon Valley VPS. And the terms page states that funds are not refunded once received, except where the paid service was not fully provided. Whatever you're promised in a chat window, the checkout terms are what bind you. Screenshot the order page before paying, and start monthly if the refund window is the thing you're relying on.

**No DDoS protection is advertised anywhere**, which an independent directory flags explicitly. If your service is the kind that attracts attacks, confirm mitigation with the provider in writing before you commit to a year.

For scale on the review sample: Trustpilot's own comparison strip shows RackNerd at 4.0 from 405 reviews, serv.host at 3.8 from 17, ServerHosh at 3.3 from 64, RakSmart at 2.6 from 7 and Linveo at 2.6 from 7. Only one of those numbers rests on a meaningful sample. A 2.8 from three reviews and a 2.6 from seven are not the same kind of evidence as a 4.0 from 405.

An editorial directory scores Dedione **8.4/10 with a "Low Risk" label**, broken into route quality 9.0, value 7.6, reliability 8.5 and datacenter coverage 7.2. That same page states plainly that it ran no first-hand benchmarks, that public information is limited, and that buyers should start monthly and test before any annual commitment. Weigh it as one editor's reading of public data, not as a measured result. The same directory also lists the company as China-based while Trustpilot's contact block says United States; there's no official statement to settle it, and it doesn't change what you're buying.

👉 [Start with a monthly Kansas VPS and test it yourself](https://dedione.com/aff.php?aff=786&pid=190)

## Picking by scenario, and three things to confirm at checkout

Match your situation to one line and move on:

- **A personal site, a few containers, a tunnel endpoint:** KC-KVM-1GB monthly at $3.50. Upgrade to the 2GB plan only when you actually hit memory limits, which the $7/month tier handles.
- **You want the lowest annual price and accept the trade-offs:** 20250927-KC-Special-20.99 at $20.99/year. Skip the $12.99 plan unless you've confirmed its specs on the order page, since the published descriptions disagree.
- **Mainland readers, Telecom-heavy:** LA China Optimized at $7.99/month, or CN2 GIA annual at $59/year if latency complaints justify double the price.
- **Mainland readers, Mobile or Unicom-heavy:** CMIN2 + CUII annual, $29.99 for 1GB or $59.99 for 2GB.
- **Backups and archives:** KC-HDD-4TB at $20/month gives 4TB on RAID10 with 4GB RAM.
- **Bulk IPs with China routing:** Hong Kong or Japan multi-IP at $220 to $230/month.

Three things to verify on the order page, because they're where the published information is weakest:

1. **Stock.** Five annual specials showed zero available at the time of writing, including the $2 monthly plan. The catalogue is real; availability is not guaranteed.
2. **Refund terms.** The 30-day, 24-hour, 12-hour and no-refund statements all exist in public. The checkout page is the only one that counts.
3. **Specs on the cheapest annual SKU.** 20GB with 2TB at 1Gbps and 30GB unmetered at 100Mbps are both attached to the $12.99 Kansas plan in different places.

If you want the version of this that carries the least risk, buy one month of the Kansas 1GB plan, run your own latency test from the network your users actually use, and only then decide whether an annual plan deserves your money. The routes and the IP quality are worth paying for. The CPU and the support are what you're accepting in exchange, and now you know exactly what that looks like.

👉 [See all Dedione VPS plans and current stock](https://dedione.com/aff.php?aff=786)

## FAQ

**How long is the refund window?**
Four different answers exist in public: 30 days on the homepage, 12 hours on a KVM product page, 24 hours (12 for Silicon Valley VPS) on a third-party listing, and a no-refund clause in the terms except where the service wasn't fully provided. Treat the checkout page as authoritative and keep a screenshot.

**Is support available in Chinese?**
The control panels and remote consoles described in user reviews are Chinese-language, and one reviewer specifically complained that the console had no English switch. Tickets and email appear to be answered in either language, when they're answered at all.

**Can it unlock ChatGPT and TikTok?**
On the Kansas sample, native US IPv4 unlocked TikTok, ChatGPT, Claude, Gemini, Disney+, Netflix and Reddit. Native US IPv6 unlocked the AI and streaming services but not TikTok. Results vary by IP and by the day, so test after delivery rather than assuming.

**Los Angeles or Kansas City?**
Los Angeles if mainland China latency matters, since the China-optimized routes live there. Kansas City if you want the cheapest unmetered 1Gbps box, big HDD storage, or a US-central location for a non-China audience. The Kansas China-optimized specials close the gap at $25.99/year, but the port is 200Mbps there rather than 1Gbps.

**Is the $2/month plan actually orderable?**
It's listed at $2.00 for 512MB, 10GB NVMe and unmetered 1Gbps, and the store page showed 0 available at the time of writing. The $3.50 1GB plan is the practical entry point.
