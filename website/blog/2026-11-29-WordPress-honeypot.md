---
title: "Still here, still scanning: web bots never get a break"
description: "Same old, same old: bots keep crawling and scanning for vulnerabilities. But this time, the vulnerabilities are bigger and scarier."
slug: wordpress-honeypots-findings
tags: [SOCcare, security, threat intelligence sharing, WordPress, web honeypot]

hide_table_of_contents: false
---

import SOCcareWordmark from './assets/soccare-wordmark.png';
import SOCcarePartners from './assets/soccare-partners-strip.png';
import EUCofunded from './assets/eu-cofunded.png';
import ECCCLogo from './assets/eccc-logo.png';

import WPIoC from './assets/wordpress-honeypot/soccare-wp-honeypot-shares-of-ips-per-country.png';
import WPDash1 from './assets/wordpress-honeypot/soccare-wp-honeypot-dash1.png';
import WPDash2 from './assets/wordpress-honeypot/soccare-wp-honeypot-dash2.png';

You're not gonna belive it, I know, but this month's blog post is about, yep, you guessed it, our beloved CMS software, WordPress. Rest assured, we did not have to investigate yet again a compromised WordPress instance. This blog post is about our findings regarding the web scanning activity, particularly what we saw in our WordPress-based web honeypot this month.


<!-- truncate -->

This year was hell in terms of vulnerabilities. The number of published [CVEs](https://www.cve.org/about/Metrics) kept climbing compared to previous years. According to [this report from the Google Threat Intelligence Group, published in September 2026](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era), monthly vulnerability disclosures roughly doubled between January and August 2026. The high-risk ones went from 131 to 350 per month over the same period.

What is worse, things didn't even slow down after the summer. We ended up with a whole "\*Shell" family: PHP2Shell ([CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) and [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619)), Broccoli2Shell/Node2Shell ([CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497)), Java4Shell ([CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938)) and so on. Basically, "hey, did you see last night's game?" became "hey, did you see [insert new critical vulnerability here]?", and patching became the new trend among security teams.

But what about WordPress? The most popular CMS, loved for how easy it is to deploy and configure, was not only indirectly affected by PHP2Shell, but also got its own "\*Shell" vulnerability, [wp2shell](https://www.wordfence.com/blog/2026/07/wp2shell-aftermath-the-first-critical-unauthenticated-wordpress-core-rce-in-nearly-a-decade/), back in July 2026. Two more serious vulnerabilities, one critical and one high, appeared in the WordPress core after that: [a path traversal in September 2026](https://www.wordfence.com/blog/2026/09/psa-critical-unauthenticated-path-traversal-vulnerability-patched-in-wordpress-core/) and [an unauthenticated remote code execution during core upgrades](https://www.wordfence.com/blog/2026/10/wordpress-7-1-4-security-release-rce/), patched at the end of October 2026.

As anyone can see, the internet is a scary place these days, especially if you are a poor security engineer trying to keep up with everything. New vulnerabilities keep appearing, more of them are serious, and exploits now show up within hours of a patch being released (especially for open-source code), partly thanks to the capabilities of AI models.

So, what is left when everything is on fire? Proactive measures: besides keeping an eye on security news, announced patches and so on, we still have to look at the data we have, especially from honeypots. This blog post shows what we found in our web honeypot infrastructure, which runs a simple WordPress instance.

We looked at the data from 14 to 28 November 2026. Some of our findings are below.

Although our honeypot is a bit hidden (it has no domain name in DNS, only an IP address), we still get a lot of traffic. Below are the most targeted technologies in these two weeks of logs.

| Technology | Requests | Share | IPs |
| --- | ---: | ---: | ---: |
| Sensitive files | 2697 | 23.7% | 48 |
| Site root and common files | 1634 | 14.4% | 580 |
| WordPress (other) | 494 | 4.3% | 223 |
| WordPress plugins and themes | 347 | 3.0% | 21 |
| WordPress login and XML-RPC | 119 | 1.0% | 97 |
| Network devices and appliances | 116 | 1.0% | 79 |
| Java, Spring and Log4Shell | 101 | 0.9% | 24 |
| PHP frameworks and tools | 76 | 0.7% | 16 |
| Database admin tools | 19 | 0.2% | 3 |
| Other | 5781 | 50.8% | 348 |


The top requests are still the ones looking for exposed sensitive files or common files. However, the next ones are targeting WordPress: 960 requests in total (8.4%), spread across WordPress login and XML-RPC, plugins and themes, and other WordPress paths. The most common paths (top 20) are shown in the following table:

| count | path |
| ---: | --- |
| 1409 | `/` |
| 765 | *(empty)* |
| 229 | `/favicon.ico/` |
| 150 | `/.git/config` |
| 125 | `/.env` |
| 108 | `/wp-json/` |
| 79 | `/wp-content/mysql.sql` |
| 63 | `/xmlrpc.php` |
| 56 | `/wp-login.php` |
| 49 | `/wp-includes/js/dist/script-modules/block-library/navigation/view.min.js` |
| 46 | `/wp-json/wp/v2/users` |
| 46 | `/wp-json/wp/v2/users/` |
| 35 | `/boaform/adminformLogout//boaform/admin/login.asp` |
| 33 | `/.well-known/security.txt` |
| 33 | `/stripe.js` |
| 33 | `/wp-content/plugins/modular-connector/readme.txt/` |
| 33 | `/wp-content/plugins/contact-form-by-supsystic/readme.txt/` |
| 32 | `/config.js` |
| 29 | `/phpinfo.php` |
| 27 | `/config.json` |

Based on the top 20 paths that were probed, we can see what attackers are looking for. For example, `/wp-content/plugins/modular-connector/readme.txt/` hints at probing for the `modular-connector` plugin, for which a notable vulnerability, [CVE-2026-23550](https://www.cve.org/CVERecord?id=CVE-2026-23550), was found at the beginning of this year. It is an unauthenticated privilege escalation with a CVSS score of 10.0, and it was [exploited in the wild](https://thehackernews.com/2026/01/critical-wordpress-modular-ds-plugin.html). The same goes for `/wp-content/plugins/contact-form-by-supsystic/readme.txt/`, which hints at probing for the `contact-form-by-supsystic` plugin. This plugin has [CVE-2026-4257](https://www.cve.org/CVERecord?id=CVE-2026-4257), an unauthenticated server-side template injection with a CVSS score of 9.8, disclosed in March 2026. While we have no proof that these are the vulnerabilities the attackers were looking for, they are likely candidates given their severity.

We also found requests probing for the wp2shell vulnerability in our logs, as shown in the dashboards below. While the number of requests is low (12 requests from 5 IPs in the period we analyzed), it shows that scanners have added checks for this vulnerability as well.

<img src={WPDash1} width="600"/>

<img src={WPDash2} width="600"/>

When looking at the data, we can see that scanners are probing for known critical and high-severity vulnerabilities. Many of them, like the ones above, can be exploited without authentication, which is why they are attractive targets: a bot can run the exploit without any human intervention, and vulnerable hosts are easy to take over.


### IoCs - IPs per country

<img src={WPIoC} width="600"/>

### IoCs - Most active IPs


| IP | requests | country | paths | misses | agents | first seen | last seen |
| --- | ---: | --- | ---: | ---: | ---: | --- | --- |
| 195.178.110.28 | 1718 | Bulgaria | 502 | 47% | 4 | 2026-11-16T16:07:31.195Z | 2026-11-28T10:31:21.832Z |
| 185.177.72.23 | 870 | France | 835 | 90% | 2 | 2026-11-19T02:08:08.523Z | 2026-11-19T02:10:21.687Z |
| 91.92.40.188 | 815 | The Netherlands | 668 | 88% | 15 | 2026-11-20T03:19:30.597Z | 2026-11-20T03:19:44.711Z |
| 34.77.76.113 | 770 | Belgium | 649 | 96% | 2 | 2026-11-24T10:27:18.324Z | 2026-11-27T04:17:01.151Z |
| 195.178.110.159 | 519 | Bulgaria | 297 | 88% | 4 | 2026-11-25T04:35:10.818Z | 2026-11-27T19:09:16.294Z |
| 45.148.10.238 | 465 | The Netherlands | 365 | 94% | 11 | 2026-11-21T02:11:49.384Z | 2026-11-21T02:16:51.997Z |
| 43.228.157.244 | 316 | Pakistan | 162 | 87% | 1 | 2026-11-27T02:13:36.952Z | 2026-11-27T02:14:11.133Z |
| 34.79.46.222 | 309 | Belgium | 309 | 99% | 2 | 2026-11-20T10:08:45.311Z | 2026-11-20T10:09:23.165Z |
| 34.76.86.40 | 309 | Belgium | 309 | 99% | 2 | 2026-11-21T09:27:29.095Z | 2026-11-21T09:28:00.960Z |
| 35.233.44.84 | 282 | Belgium | 282 | 99% | 2 | 2026-11-19T09:22:54.931Z | 2026-11-19T09:23:29.737Z |
| 130.211.87.56 | 269 | Belgium | 269 | 98% | 2 | 2026-11-18T04:43:52.086Z | 2026-11-18T04:44:25.216Z |
| 136.71.167.87 | 250 | United States | 250 | 98% | 2 | 2026-11-17T06:01:52.887Z | 2026-11-17T06:02:23.612Z |
| 34.76.33.44 | 235 | Belgium | 235 | 98% | 2 | 2026-11-16T03:25:46.817Z | 2026-11-16T03:26:23.846Z |
| 91.92.40.4 | 231 | The Netherlands | 2 | 76% | 2 | 2026-11-22T05:44:59.405Z | 2026-11-22T17:14:41.530Z |
| 45.148.10.5 | 174 | The Netherlands | 57 | 98% | 9 | 2026-11-19T02:43:53.747Z | 2026-11-20T17:02:17.965Z |
| 152.233.61.5 | 164 | Germany | 162 | 90% | 1 | 2026-11-22T19:07:53.312Z | 2026-11-22T19:08:19.549Z |
| 195.178.110.101 | 149 | Bulgaria | 127 | 75% | 9 | 2026-11-25T23:06:26.133Z | 2026-11-25T23:06:47.502Z |
| 178.128.179.38 | 130 | United States | 125 | 89% | 1 | 2026-11-18T11:47:14.512Z | 2026-11-18T11:47:29.772Z |
| 93.123.109.214 | 122 | Bulgaria | 100 | 81% | 1 | 2026-11-16T07:21:15.168Z | 2026-11-23T09:40:05.327Z |
| 85.155.14.32 | 100 | Germany | 19 | 62% | 2 | 2026-11-25T18:42:41.167Z | 2026-11-25T18:42:51.272Z |



## Conclusions

As the number of vulnerabilities keeps growing, we have to proactively look at trends, patterns and anomalies, and try to catch exploits even more than before. Bots are scanning everything, and writing a piece of code that searches for a vulnerability is a piece of cake for a powerful AI tool.

Vigilance (a.k.a. monitoring), early patching, network segregation and layered security are still the best ways to protect your infrastructure. Regularly scanning your own premises with well-known open-source vulnerability scanners can catch issues in time. Scan your infrastructure before the attackers do. While we don't know what the future will bring, we have to prepare as best we can and gather as much cyber threat intelligence as possible to protect our assets.

### SOCcare

The SOCcare project is co-funded by the European Union, alongside our collaborators,
NRD Cyber Security and RevelSI, and supported by the
European Cybersecurity Competence Centre (ECCC) Centre (ECCC) under Grant Agreement No. 101145843.
Views and opinions expressed are however those of the author(s) only and do not necessarily
reflect those of the European Union or the European Cybersecurity Competence Centre.
Neither the European Union nor the European Cybersecurity Competence Centre can be held responsible for them.

### SOCcare

The SOCcare project is carried out by POLITEHNICA University of Bucharest together with
our collaborators NRD Cyber Security and RevelSI.

<div className="soccare-partners">
  <img className="soccare-partners__wordmark" src={SOCcareWordmark} alt="SOCcare" />
  <img className="soccare-partners__strip" src={SOCcarePartners} alt="NRD Cyber Security, POLITEHNICA University of Bucharest, Revel SI" />
</div>

<div className="eu-funding">
  <div className="eu-funding__logos">
    <img src={EUCofunded} height="84" alt="Funded by the European Union" />
    <img src={ECCCLogo} height="84" alt="European Cybersecurity Competence Centre (ECCC)" />
  </div>
  <p>SOCcare is co-funded by the European Union and supported by the European Cybersecurity Competence Centre (ECCC) under Grant Agreement No. 101145843. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Cybersecurity Competence Centre. Neither the European Union nor the European Cybersecurity Competence Centre can be held responsible for them.</p>
</div>
