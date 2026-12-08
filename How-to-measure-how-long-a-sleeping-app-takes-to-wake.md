---
title: "How to measure how long a sleeping app takes to wake"
description: "Time one request to an app you know is asleep, on a fresh connection; subtract the same request to the awake app; repeat about 30 times and report the median and p90. What distorts the number, how to read the result, and an example comparing two sandbox runtimes."
category: How-to
tags: [hosting]
order: 19
checked: 2026-12-07
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [hosting](Tag-hosting.md)
<!-- NAV:END -->

# How to measure how long a sleeping app takes to wake

**Send one request to an app you have confirmed is asleep, on a brand-new connection, and time it to the first byte. Then send the same request while the app is awake and subtract.** The difference is what waking costs. Repeat about 30 times and report the median and the 90th percentile, not the average.

Many [hosts](Glossary.md#host) stop an idle app's [container](Glossary.md#container) to save money and start it again on the next request. The person who sends that request waits for the wake, so it is worth knowing how long that takes. A single test request gives you a number but not a reliable one: network distance, caches and luck all get mixed in.

## What you are measuring

**The wake is the extra time an asleep app takes to answer, compared with the same app awake.** A wake request includes everything a normal request does (DNS lookup, TCP connect, TLS handshake, the app's response), plus starting the container and waiting until the app accepts connections. Measuring both and subtracting separates the wake from the network:

- **Wake:** time to first byte of the first request after the app fell asleep.
- **Warm:** the same request, sent right after, while the app is running.
- **Wake cost:** wake − warm.

There are two kinds of wake, and it is worth telling them apart. If the machine that starts the app already has its container image, the wake is only a start. If it does not, the machine must download (pull) the image first. In Kubernetes, which many hosts run on, an image with any tag other than `:latest` is by default pulled only if it is not already on the node ([Kubernetes, Images](https://kubernetes.io/docs/concepts/containers/images/), checked 2026-12-04). So "image already downloaded" is the fast case, and a pull is the slow one.

## The recipe

**For each trial: confirm the app is asleep, send one timed request on a new connection, then send a few warm ones.**

1. **Deploy a tiny app** that answers `GET /` with a fixed body. A tiny app measures the host, not your code's startup time. Your real app's startup comes on top.
2. **Set the shortest sleep the host allows**, so each trial takes a minute or two rather than half an hour.
3. **Wait until the host says the app is asleep.** Do not just wait a fixed time and hope. Use the host's status API or dashboard. If a request arrives a second too early, you measure a warm app.
4. **Send one request on a fresh connection** and record the timings. With `curl`, every run opens a new connection, and `-w` prints the phases. `time_namelookup`, `time_connect` and `time_appconnect` are the times until DNS, TCP and TLS finished, and `time_starttransfer` is the time until the first byte arrived ([curl man page](https://curl.se/docs/manpage.html), checked 2026-12-04):

   ```bash
   curl -s -o /dev/null -H 'Cache-Control: no-cache' \
     -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} code=%{http_code}\n' \
     https://your-app.example.com/
   ```

5. **Check the answer.** A 200 with the right body is a wake. A 502, a 503 or a timeout is a failed wake: record it, don't throw it away.
6. **Send three more requests** the same way. Their median is the warm baseline for this trial.
7. **Note where the app woke and whether the image was pulled**, if the host shows that (see below).
8. **Repeat.**

## What distorts the number

**Most bad wake numbers come from measuring something other than a wake.** Watch for these:

- **A reused connection.** A browser or a script that keeps connections open skips TCP and TLS, so its numbers aren't comparable to a real first visitor's. Open a new connection every time.
- **An app that wasn't asleep.** Check the host's status before each trial rather than assuming.
- **Testing right after a deploy.** The first wakes after a deploy may land on a machine that has never seen the image. That's a real case, but it shouldn't be mixed in unlabelled.
- **Comparing hosts at different times.** If you compare two hosts or regions, run them side by side from the same machine, so that time of day and your own network affect both equally.
- **Too few trials.** See the next section.

## How many trials

**30 trials per setup is the useful minimum. Three only tells you whether a difference exists.**

- With **3 trials**, the median is just the middle value, and the "90th percentile" is just the slowest trial. One unlucky wake decides it.
- With **30**, the 90th percentile is the 27th value, a real number you can publish. You also get a usable rate for rare events such as image pulls.
- A **99th percentile** needs well over 100 trials to mean anything.

Report the median (p50) and p90, plus the slowest wake. An average hides the tail, and the slow wakes are the ones users notice.

## Reading the result

**Look at the spread, not only the median.** Two useful patterns:

- **Times that come in steps.** If wakes cluster at, say, 0.9, 1.4 and 1.9 seconds with nothing in between, something checks whether the app is ready on a fixed interval. The wake can only end at a check. That interval is often the easiest thing to shorten.
- **A separate slow group.** Wakes far slower than the rest usually had to pull the image. If the host shows events from the container platform, the pull is visible there: in Kubernetes, the node's kubelet records whether the image was already present or had to be pulled, and how long the pull took.

**A long sleep can be slower than a short one.** On a cluster whose nodes scale with demand, the node that held the image may be gone after a quiet period. Kubernetes also deletes unused images, starting with the least recently used, when a node's disk usage passes a set threshold. It can also be configured to delete images that have gone unused for a set time ([Kubernetes, Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/), checked 2026-12-04). If long sleeps matter to your users, include a few long-sleep trials.

## Example: two datacenters of one host

As a disclosed example, Cloudish (the host made by Hal9, which started this wiki) lets an app sleep after a set number of minutes without requests. The setting is `sleepAfterMinutes`, with a default of 15 ([Cloudish OpenAPI](https://cloudish.ai/api/openapi.json?ref=cc-wiki), checked 2026-12-04). Its guide says "the next request wakes it in seconds" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-04).

A test on 2026-11-30 ran the recipe above in two of its datacenters at the same time. One is a managed cloud Kubernetes cluster whose nodes scale with demand. The other is a fixed set of bare-metal servers. The app was a one-file Node.js server in a 61 MB image, with a one-minute sleep and 30 trials per datacenter:

| | Fixed bare metal | Managed, autoscaling |
|---|---|---|
| Wake, median | 1.35 s | 1.47 s |
| Wake, p90 | 1.41 s | 1.93 s |
| Wake, slowest | 2.36 s | 2.00 s |
| Warm request, median | 0.29 s | 0.31 s |
| Wakes under 1 s | 11 of 30 | 0 of 30 |
| Image pulls | 0 | 0 |

What the test showed about the method:

- **Three trials misled.** A 3-trial pilot earlier that day put the bare-metal median at 0.87 s against 1.49 s, nearly twice as fast. Two of its three wakes happened to fall in the fast group, which turned out to be about a third of wakes.
- **The warm baseline mattered.** Warm requests took about 0.3 s in both, so the network explained none of the difference.
- **The times came in steps** about 0.5 s apart in both datacenters, which points to a fixed readiness-check interval rather than to either datacenter.
- **Pulls were rare but real.** In 33 wakes on the autoscaling cluster (pilot included), one landed right after the deploy on a node without the image. That node pulled the image in 0.61 s, and the wake took 2.46 s.
- **One long sleep:** an app on the bare-metal servers that had been asleep for 19 days still found its image on the node and answered in 1.44 s.

### A second test: two sandboxes on one server

The bare-metal datacenter can run an app in one of two sandboxes, chosen per app. In Kubernetes, a pod picks its container runtime through a RuntimeClass, named in the pod spec's `runtimeClassName` ([Kubernetes, Runtime Class](https://kubernetes.io/docs/concepts/containers/runtime-class/), checked 2026-12-07). The two runtimes isolate an app differently:

- **gVisor** is an application kernel that runs in user space: it intercepts the app's system calls itself, without virtualized hardware ([gVisor docs](https://gvisor.dev/docs/), checked 2026-12-07).
- **Kata Containers** runs containers inside lightweight virtual machines, each with its own kernel ([Kata Containers](https://katacontainers.io/), checked 2026-12-07).

On 2026-12-08 the same app was deployed twice to the same server, once per runtime, and the recipe ran on both side by side, 30 trials each:

| | gVisor | Kata |
|---|---|---|
| Wake, median | 1.42 s | 1.86 s |
| Wake, p90 | 1.92 s | 2.37 s |
| Wake, slowest | 2.37 s | 2.48 s |
| Warm request, median | 0.30 s | 0.30 s |
| Failed wakes | 1 of 30 | 0 of 30 |

What it showed:

- **The steps stayed, shifted by one.** Kata's wakes fell in the same 0.5 s steps as gVisor's, one step later: 17 of Kata's 30 wakes took 1.83–2.00 s, where 17 of gVisor's took 1.34–1.47 s. A runtime that takes longer to start costs a whole readiness-check interval once it misses a check.
- **The runtime only mattered for the wake.** Warm requests took the same 0.30 s in both.
- **Failed wakes count.** One gVisor wake got a 503 after 8.3 s, while the next request succeeded. It stays in the results as a failure, not dropped.

When you compare runtimes, keep everything else the same: same app, same server, same time window. Otherwise you can't tell the runtime's cost from the machine's.

### Putting the two tests together

**Side by side, the three setups rank gVisor first, the unsandboxed managed cluster close behind, and Kata about half a second slower, but that ranking crosses two separate tests.** The bare metal ran gVisor in both tests. In the first test, the managed cluster ran apps with the standard container runtime, without a sandbox.

| | Managed, standard runtime | Bare metal, gVisor | Bare metal, Kata |
|---|---|---|---|
| Wake, median | 1.47 s (2026-11-30) | 1.35 s (2026-11-30), 1.42 s (2026-12-08) | 1.86 s (2026-12-08) |
| Wake, p90 | 1.93 s | 1.41 s, 1.92 s | 2.37 s |
| Warm request, median | 0.31 s | 0.29 s, 0.30 s | 0.30 s |

gVisor ran in both tests, so it links them. Its median moved only 0.07 s between the two, which suggests the tests are comparable. Its p90 moved by half a second, though, because fewer of its wakes landed in the fast step the second time. So read the gap between Kata and the managed cluster (about 0.4 s) as an estimate. To measure it, run all three side by side in one test.

In both tests, the host's project API returned the pod's Kubernetes events. That is how each trial was labelled with its node and with whether the image was present or pulled.

## Related pages

- [How to shrink a container image](Container-image-size.md)
- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)
- [The cloud, for AI apps](Cloud-for-AI-apps.md)
- [Serve one domain from more than one datacenter](Serve-one-domain-from-more-than-one-datacenter.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api), [Cloud](Glossary.md#cloud), [Container](Glossary.md#container), [Deploy](Glossary.md#deploy), [Host](Glossary.md#host).
<!-- SEEALSO:END -->

## Sources

Checked on 2026-12-04 unless marked otherwise.

- curl, [man page](https://curl.se/docs/manpage.html) (`-w` / `--write-out` variables)
- Kubernetes, [Images](https://kubernetes.io/docs/concepts/containers/images/) (image pull policy); [Garbage collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/) (unused image cleanup); [Runtime Class](https://kubernetes.io/docs/concepts/containers/runtime-class/) (choosing a container runtime per pod), checked 2026-12-07
- gVisor, [docs](https://gvisor.dev/docs/), checked 2026-12-07
- Kata Containers, [home page](https://katacontainers.io/), checked 2026-12-07
- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki); [OpenAPI](https://cloudish.ai/api/openapi.json?ref=cc-wiki)
- Wake measurements: a test on 2026-11-30 using Cloudish's public API, 30 trials per datacenter plus a 3-trial pilot, from one client running both datacenters at once; and a test on 2026-12-08, 30 trials per runtime (gVisor, Kata) on one bare-metal server, both apps at once. The three-way table combines these two tests; no single test ran all three.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-04. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
