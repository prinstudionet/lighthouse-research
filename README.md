# PrinStudio Lighthouse Research

Independent, ongoing research into Lighthouse measurement repeatability, version changes, and the interpretation of web performance metrics.

**Research update: 27 December 2026** · [PrinStudio](https://prinstudio.net)

## Lighthouse source archive

Lighthouse is developed by [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) and its contributors, not by PrinStudio. The versioned archives are unchanged upstream GitHub source snapshots, including their original Apache-2.0 license and notices. This repository is independent and is not endorsed by Google.

| Version | Official release | Original source | PrinStudio test coverage |
|---|---|---|---|
| 13.6.0 | [Release notes](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.6.0) | [Source](https://github.com/GoogleChrome/lighthouse/tree/v13.6.0) · [tar.gz](https://codeload.github.com/GoogleChrome/lighthouse/tar.gz/refs/tags/v13.6.0) | Windows, Linux VM, macOS ARM64 VM |
| 13.7.0 | [Release notes](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.7.0) | [Source](https://github.com/GoogleChrome/lighthouse/tree/v13.7.0) · [tar.gz](https://codeload.github.com/GoogleChrome/lighthouse/tar.gz/refs/tags/v13.7.0) | Windows |
| 13.8.0 | [Release notes](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.8.0) | [Source](https://github.com/GoogleChrome/lighthouse/tree/v13.8.0) · [tar.gz](https://codeload.github.com/GoogleChrome/lighthouse/tar.gz/refs/tags/v13.8.0) | Linux VM |
| 13.9.0 | [Release notes](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.0) | [Source](https://github.com/GoogleChrome/lighthouse/tree/v13.9.0) · [tar.gz](https://codeload.github.com/GoogleChrome/lighthouse/tar.gz/refs/tags/v13.9.0) | Windows; PSI reference |
| 13.9.1 | [Release notes](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.1) | [Source](https://github.com/GoogleChrome/lighthouse/tree/v13.9.1) · [tar.gz](https://codeload.github.com/GoogleChrome/lighthouse/tar.gz/refs/tags/v13.9.1) | Windows, Linux VM |

The [Releases](https://github.com/prinstudionet/lighthouse-research/releases) section is intended for downloadable source snapshots. Upstream remains the authoritative source for current releases, security advisories and installation documentation.

## Research question

How repeatable are Lighthouse lab measurements when an unchanged page is audited repeatedly, and how do results vary across Lighthouse versions and execution environments? A stable test is valuable to developers because measurement noise can obscure the impact of a real optimization.

Our controlled local navigation tests use mobile simulated throttling, the same test page within each comparison, Brotli compression, warm-up, and Chromium 159.0.8147.0 builds specific to the tested OS. Windows runs on a physical PC (Intel Core i5-14400F, 32 GB RAM); Linux runs in an Ubuntu x64 VM on that host; macOS runs in Apple Silicon cloud VMs. The operating systems, hardware and virtualization environments are not interchangeable. Remote PageSpeed Insights (PSI) is a useful reference, not ground truth for every local run. No measurements were altered or outliers discarded.

## Version-by-version findings

### 13.6.0 — baseline and intermittent simulated LCP behavior

Upstream improvements include bulk CLI auditing, memory management and trace-processing changes. In our experiments, this release showed particularly low TBT variability on Linux. In the final single-VM batch of 20 consecutive audits, FCP, LCP and Speed Index displayed approximately 1.0 s, and all runs scored 100 for performance with CLS 0. The PSI reference displayed 1.1 s for these timing metrics. Low TBT variability does not mean that blocking time is always zero.

A retrospective cross-platform investigation of 60 reports (six ten-run batches) found seven isolated **simulated** LCP increases to around 1.65 s while FCP and Speed Index were largely unchanged. All seven had observed LCP timestamps one microsecond later than observed FCP; the other 53 had equal timestamps. The same behavior was seen on Windows, Linux and macOS, so it is not exclusive to any one OS. The text LCP graph selection in Lantern used an exact timestamp comparison. This is consistent with the upstream discussion in [issue #17622](https://github.com/GoogleChrome/lighthouse/issues/17622); see also [PR #17551](https://github.com/GoogleChrome/lighthouse/pull/17551).

This evidence supports a timestamp/graph-selection hypothesis, not a claim of a new defect discovery or a confirmed root cause for every spike. A later 20-run Linux batch had no LCP spikes; a previous 20-run batch had one. If LCP jumps on an unchanged page, repeat the audit and inspect both observed and simulated metrics before optimizing. Keep the anomalous result.

### 13.7.0 — LCP-related changes

Upstream includes revisions to Lantern's image-LCP dependency graph, simulated LCP breakdown calculation and timestamp-unit handling, alongside trace-engine updates. Our Windows trials had higher and more variable TBT than our 13.6.0 baseline. These batches used earlier fixture revisions and were not randomized, so this is an observation, not evidence that the release itself caused the difference. The upstream changes warrant additional controlled testing of the earlier LCP phenomenon.

### 13.8.0 — measurement and gathering efficiency

Upstream reduces unnecessary waits and work during gathering, improves network cleanup, and introduces an accessibility audit for duplicate frame titles. In a ten-run Linux VM trial, paint timing was closely grouped around 0.94 s; TBT remained variable. The faster timings do not, by themselves, establish greater measurement accuracy or repeatability for every metric.

### 13.9.0 — trace processing improvements

Upstream reduces unnecessary trace work, moves script treemap processing into the trace engine, and improves several audits and source-map handling. Our ten-run Windows trial had lower TBT variability than the earlier 13.7.0 trials. A PSI report sampled on 27 December used Lighthouse 13.9.0 and Headless Chrome 159.0.8154.58 on Linux; it returned approximately 1.1 s for FCP/LCP/Speed Index and 0 ms TBT for the deployed reference page. Browser build, hosting and execution environment differ from the local tests.

### 13.9.1 — patch release

Upstream improves recognition of WAF/rate-limit navigation responses, updates dependencies, and makes report and localization refinements. In our Linux VM tests, paint timing remained closely grouped, around 0.94 s, but TBT had a wider distribution than 13.6.0. In a separate monitored Windows batch, TBT variability was higher than the monitored Linux VM batch. The host monitor consumes resources itself; those observations do not establish an operating-system or antivirus cause.

## Selected quantitative comparison

For the later repeated tests on the same fixture, TBT is particularly useful for studying sensitivity to timing differences. Values below are descriptive sample statistics from Lighthouse JSON, not UI-rounded values. All values in ms; SD is sample standard deviation.

| Lighthouse | Environment and batch | Runs | Mean TBT | Sample SD |
|---|---|---:|---:|---:|
| 13.6.0 | Linux VM, one VM, unmonitored | 20 | 1.38 | 1.78 |
| 13.8.0 | Linux VM, unmonitored | 10 | 5.70 | 4.50 |
| 13.9.1 | Linux VM, unmonitored prior batch | 20 | 2.58 | 5.75 |
| 13.9.1 | Linux VM, one VM, unmonitored | 20 | 6.78 | 10.92 |
| 13.9.1 | Linux VM, host monitored, second VM idle | 20 | 5.05 | 4.59 |
| 13.9.0 | Windows native, unmonitored | 10 | 23.15 | 14.85 |
| 13.9.1 | Windows native, unmonitored | 10 | 23.15 | 15.91 |
| 13.9.1 | Windows native, host monitored, VMs off | 20 | 54.45 | 24.02 |

Earlier Windows 13.6.0 and 13.7.0 runs used earlier page revisions; they are intentionally not pooled into this same-fixture table. On the earlier 13.6.0 macOS test sets (two different cloud VMs, 20 audits total), 18 had raw TBT of 0 ms. Occasional LCP jumps still occurred.

## Interpretation and limitations

- Distinguish the central tendency and dispersion of a metric from a single score. Repeat measurements with the same page, version, browser, throttling and environment.
- TBT is sensitive to long tasks and scheduling, among other factors. Host contention, clock/frequency changes, virtualization and measurement overhead are plausible contributors; monitoring alone does not establish causation.
- Do not treat simulated LCP as identical to observed LCP. Outliers can be informative, rather than grounds for deleting data.
- Cross-platform differences here are exploratory; the Linux VM is not bare-metal Linux. More hardware, pages, versions and randomized matched trials are required to generalize.
- Compare local results with deployed PSI lab measurements, but do not expect numerical identity across all systems or with field Core Web Vitals.
- Historical versions are provided for research and reproducibility, not a recommendation to run outdated software in production. Consult upstream security and release notes.

## Attribution

Source code belongs to the upstream Lighthouse project and contributors, under the applicable licenses included in each archive. Independent observations and analysis are by PrinStudio. This is an educational research archive, not an official Lighthouse distribution or a Google-affiliated project. No proprietary application source, private test pages, or customer data are included.

Visit [prinstudio.net](https://prinstudio.net) for more about PrinStudio's web performance research.
