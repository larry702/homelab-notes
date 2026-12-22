# Lesson learned: the hourly CPU bursts on my Omada switches weren't hourly

**Date:** 22 December 2026
**Status:** Fixed. Confirmed on one switch, and consistent with the graphs for the other eight.

## Summary

Grafana appeared to show all nine of my TP-Link Omada switches hitting roughly 50-90% CPU for several minutes, about once an hour.

The load was real, but the pattern was not. SNMP polling was causing a spike of a few seconds **every minute**. The graph was built from occasional snapshots, which missed most of the spikes and then caught several in a row. That made them look like long hourly bursts.

On the switch I measured, SNMP raised average CPU from about 8% to about 17%. Polling every 4 minutes instead of every minute brought it down to 9%.

**The lesson:** a graph of snapshots can invent a pattern. Check the device itself before believing it.

## Setup

| Item | Detail |
|---|---|
| Switches | SG2008P x4, SG2210XMP, SG2428P, SG3210XHP, SG3218XP-M2, SG3428XPP |
| Controller | OC300, controller version 6.3.0.112, firmware 1.36.30 Build 20261112 Rel.68524 |
| Garage switch (the one measured directly) | SG3218XP-M2, hardware 1.0, firmware 1.0.27 Build 20260804 Rel.4241 |
| SNMP | v3, AuthNoPriv, MD5, enabled for the whole site |
| Monitoring | Prometheus 2.54.1, snmp_exporter 0.26.0, omada_exporter, Grafana 11.4.0 |

Prometheus jobs involved, as they were before the fix:

| Job | Interval | Collects |
|---|---|---|
| `snmp_vlan10` | 1 min | `if_mib`, a walk of the interface tables |
| `snmp_vlan10_slow` | 2 min | `if_mib` |
| `snmp_tplink_hardware` | 1 min | Custom TP-Link module, CPU and memory (Office switch only) |
| `omada_controller` | 2 min | Device data from the controller, including the CPU figure I was graphing |

## What the graph showed

The garage switch normally read 5-11%. About once an hour it read 77-89% for several minutes, then 23-36% for a few more, then went back to normal.

The other switches did the same, each on a slightly different cycle of roughly an hour.

## Test 1: turn SNMP off, then on again

I turned SNMP off for the whole site at 08:14 and watched the same graph. It uses data from the controller, so it kept working.

After one last short burst at about 08:16, there were no more on any switch for nearly an hour. There was no comparable quiet period in the previous 12 hours. When I turned SNMP back on, bursts returned at about 09:14, on three switches at once.

![Switch CPU with SNMP on, off, then on again](snmp-on-off-on.png)
How to read this graph:

| Time | SNMP polling | What it shows |
|---|---|---|
| Before 08:14 | On, every 1 or 2 minutes | Apparent bursts lasting several minutes |
| 08:14 to about 09:14 | Off | One last burst, then quiet |
| About 09:14 to 10:00 | On, every 1 or 2 minutes | The bursts return |
| After about 10:00 | On, every 4 minutes | Spikes remain, but there are fewer polls causing them. From 11:32 to 11:40, Garage (yellow) shows separate spikes 4 minutes apart |

The spikes are still tall because each poll still costs the same. The average is what fell. This graph shows snapshots, so it can't show that average.

**So SNMP was the cause.** But no SNMP job ran hourly, so the timing still made no sense.

## Test 2: ask the switch directly

I ran `show cpu-utilization` on the garage switch.

| SNMP | Five-second | One-minute | Five-minute |
|---|---|---|---|
| Off | 8% | 8% | 8% |
| On | 5-15%, with spikes to 85% | 17-18% | 8%, climbing to 12% |

With SNMP on, I repeated the command about every five seconds. The five-second readings went like this:

```text
9  6  8  8  6  [85  35]  8  6  8  8  11  12  6  9  5  9  [85  34]  6  8  8  8  9  15
```

The spikes were 12 readings apart, or about one minute. The one-minute average stayed at 17-18% after the first spike. The five-minute average was still climbing because the spikes had only just started.

**The graph missed all of this.** After SNMP came back on, it showed the garage switch flat at under 10% right up to 09:40, while the switch itself was reporting spikes to 85%.

## Why it looked hourly

The CPU figure on the graph is a snapshot, not an average. My best explanation is that two timers were drifting slowly past each other:

- For most of the hour, the snapshots landed between spikes and read 5-11%.
- For a few minutes, they landed on the spike and read 77-89%.
- Then they landed on the tail of the spike and read 23-36%.

The two levels on the graph match the 85% and 35% readings from the switch. This effect is called **aliasing**. It is the same reason a wheel can seem to turn slowly backwards on film.

I have not measured the controller's own sampling interval, so the drift is inferred.

## Wrong turns

| Idea | What was wrong with it |
|---|---|
| The garage switch is faulty | All nine switches showed the same pattern |
| Something runs once an hour | Nothing did. The hour came from the sampling |
| It can't be a sampling effect, because the bursts last minutes | Repeated snapshots can catch repeated short spikes |
| DHCP renewals | Also roughly hourly, but the times did not line up |
| My old Home Assistant SNMP sensors | They polled only two of the nine switches |

## Does it matter?

Not much. Traffic is switched in hardware, and I noticed no network problems. The devices I was already pinging, including two of the switches, answered every ping that morning. The real cost on this switch was about 9 percentage points of average CPU.

## The fix

I kept SNMP on, but polled every 4 minutes instead of every 1 or 2.

| Garage switch | Average CPU |
|---|---|
| Polling every minute | about 17% |
| **Polling every 4 minutes** | **9%** |
| SNMP off | 8% |

The 9% is the switch's own five-minute average, taken over one hour. The 17% is its one-minute average.

**Why not turn SNMP off?** Home Assistant uses the Prometheus targets to check that my equipment is responding. With SNMP off, those checks would fail. I would also lose port error and traffic data.

**Why 4 minutes and not 5?** Prometheus treats a reading as out of date after 5 minutes by default, so polling every 5 can leave gaps in graphs.

**What this doesn't fix:** each poll still causes a spike of about the same height. There are just fewer of them.

## What else had to change

Slowing the polling down affected more than one file:

| What | Change | Why |
|---|---|---|
| Port error and traffic rules | `rate()` windows from `[5m]` to `[16m]` | `rate()` needs at least two readings in its window. At 4-minute polling, `[5m]` usually held only one |
| Online checks | Added a ping check for every switch | SNMP can now take about 4 minutes to notice an outage. Ping takes about one |
| CPU graph | Now uses the switch's own five-minute average | The controller's figure is a snapshot, which caused the confusion |
| Home Assistant target list | Registered the eight new checks | It flags any check it doesn't recognise |

The queries I use now:

```promql
# CPU: the switch's own five-minute average
tplink_cpu_usage_5m

# Online status: 1 = answered the ping, 0 = did not
probe_success{job="blackbox_icmp_core"}
```

For ping checks, don't use `up`. It only shows that the ping tool ran, not that the device answered.

## Lessons

1. **Know whether a number is a snapshot or an average.** It changes what the graph means.
2. **Be suspicious of a regular pattern that matches no known timer.** It may come from the sampling.
3. **Check the device directly.** Two minutes at the command line explained what a 30-day graph could not.
4. **Compare similar devices early.** It showed this was not one faulty switch.
5. **Go back to ideas you ruled out** when new evidence turns up.
6. **Monitoring has a cost.** Poll only as often as you need, and don't collect the same data twice.
7. **Changing how often you poll has knock-on effects.** Check rules, alerts and dashboards for time windows that are now too short.
8. **Slower is better only up to a point.** Going from 1 minute to 4 cut average CPU from about 17% to 9%. Going to 5 would have saved perhaps another half a point, but Prometheus treats readings as out of date after 5 minutes by default, so graphs and rules could have had gaps. Find the tool's limit, then stay safely inside it.
