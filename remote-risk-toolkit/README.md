# Remote work risk toolkit

Helps security leaders see where a remote team sits on cybersecurity risk and which fixes matter most.

- **[Use the Risk Check](https://dr-arielluna.github.io/remote-risk-check.html)**, a self-assessment that runs in your browser
- **[Executive summary](executive-summary.pdf)**, one page for leadership
- **Scoring guide**, below

Based on my dissertation, *Empirical Assessment of Remote Workers' Cyberslacking and Computer Security Posture to Assess Organizational Cybersecurity Risks* (Nova Southeastern University, 2024).

## The four risk groups

| | Weaker device security (below 50) | Stronger device security (50 or above) |
|---|---|---|
| **More untracked time (above 50)** | **Very high risk:** fix devices first, then ask how the work really happens | **Moderate risk:** find out what the time is before acting |
| **Less untracked time (50 or below)** | **High risk:** the devices are the problem, not the people | **Low risk:** keep it up and recheck quarterly |

## Device security score (CSP)

Multiply each rating by its weight, add them up, divide by the highest possible total (185.4), then multiply by 100. The weights are the average importance ratings from 53 cybersecurity and IT experts, on a 7-point scale.

| Control | Weight | Rating | Experts rating it important |
|---|---|---|---|
| Operating system patches | 6.53 | 1 to 4 | 100% |
| Endpoint protection | 6.32 | 1 to 2 | 98.1% |
| Antivirus updates | 6.30 | 1 to 4 | 96.2% |
| Software updates | 6.30 | 1 to 4 | 100% |
| Antivirus and malware detection | 6.16 | 1 to 4 | 96.2% |
| Security log collection | 6.12 | 1 to 2 | 92.5% |
| Firewall | 6.08 | 1 to 2 | 94.3% |
| Disk encryption | 6.06 | 1 to 2 | 90.6% |
| Operating system version | 6.03 | 1 to 4 | 92.5% |
| VPN use | 5.48 | 1 to 2 | 90.6% |

The lowest possible score is 33, not 0, because every rating starts at 1.

**Ratings in this toolkit:** 1 is under 50% of devices, 2 is 50 to 79%, 3 is 80 to 94% and 4 is 95% or more. For yes-or-no controls, 1 is "not on every device" and 2 is "on every device."

## Untracked time score (CySI)

`100 / 7.5 × (8 − (0.5 + hours in work apps))`, kept between 0 and 100.

It assumes an 8-hour day with a 30-minute break. Hours in work apps means browser, email, Microsoft 365 apps and Microsoft Teams. The study calls this score cyberslacking. Here it's called untracked time, because that's what the data can show.

## What the study found

138 remote workers at one US college:

| Risk group | People | Share |
|---|---|---|
| Low | 117 | 85% |
| Moderate | 13 | 9% |
| High | 5 | 4% |
| Very high | 3 | 2% |

Device security scores showed no statistically significant difference by age, gender, education, job role, job level or experience. Untracked time scores differed only by job level (p = .048).

## Limits

- **This is an adaptation.** The study scored one person and device at a time. The team version and its coverage ranges haven't been validated.
- **Untracked time isn't proof of cyberslacking.** It misses other software, in-person work and web versions of apps. It can't separate personal from work browsing, and multitasking can distort it.
- **The study covered one college**, mostly on Windows. Results may differ elsewhere.
- **The score measures exposure.** The study didn't track whether higher scores led to more incidents.

## Use it fairly

- Score teams, not individuals.
- Don't use results to rate, rank or discipline anyone.
- Don't target people by age, gender or other personal characteristics. The study doesn't support it.
- Talk to HR, legal and privacy advisers before collecting activity data, and tell employees what you collect.

## Cite it

Luna, A. (2024). *Empirical Assessment of Remote Workers' Cyberslacking and Computer Security Posture to Assess Organizational Cybersecurity Risks* (Doctoral dissertation, Nova Southeastern University).
