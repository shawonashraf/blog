---
title: Some agents who hacked me or why you should be more aware of the internet
date: 2026-12-21
permalink: /posts/2026/12/agents-hacked-sec
tags:
  - agents
  - safety
---



> May be we are all going to get hacked, but we can at least be responsible.



![Austin Powers: The Spy Who Shagged Me (1999) - IMDb](./assets/MV5BY2I3ZTBjOGQtYjQ3My00M2RlLTk3MjgtOTVmMWExNmU3ZjBkXkEyXkFqcGc@._V1_FMjpg_UX1000_.jpg)

The Austin Powers movies were a funny goofy take at the world of espionage and secret agents. While James Bond movies have a more serious and stylish tone, and movies like Tinker Tailor Soldier Spies (2011), Tom Clancy movies (specifically The Sum of all Fears(2002), The Hunt for the Red October(1990)) often painted  a grim picture of the world and what might happen if people with malicious agencies got their way, the "Oh behave" tone of the AP movies reassured us the it's okay to relax at times, regardless of how bad it is. Well, security is always important, be it the security of your country or your home, or your bank account. Yada yada yada. Unless you are as serious person of interest to some entity out there, a goofball secret agent might not break into your home. However, you're reading this, which means that you have access to the internet, or rather, you are connected to the internet, and modern day internet has agents. AI agents. A lot of them. And, guess what, they can break in, hack and run things on your devices, purchase things with your credit cards, or just dump your data somewhere on the dark web. If you have been hearing a lot about it lately, you are not alone. This has the symptoms of an impending epidemic without a cure in sight. What to do? 



## A small memory exercise, shall we?

So, when was the last time you checked if all the applications on your phone, a device you use the most frequently were "up-to-date"? Most people turn on auto update and hope that the operating system will take care of it. It might not. Mobile operating systems often target quite hours to update applications so that you don't get downtime. If your phone usage patterns are erratic that may never happen. Anyways, that's your phone. What about your computer? Router (rebooting might restore internet but this is a whole different thing)? TV (assuming you have a smart or internet connected TV)? Smart Home appliances? Look, I am not going to list every possible internet connected piece of silicon run tech on the planet. Get the idea. Are all of your devices up to date or, get regular updates? 



If you are a Windows user, you are probably so annoyed by how windows update works that you either often don't update, or have disabled updates because someone on reddit found a registry edit to get rid of the annoyance. For other software you probably just click on "Remind me later" and never bother to check back. In 2018, this strategy was only mildly reckless, whereas in 2026, it is basically the digital equivalent of inviting trouble to your home.  In Bangla (sorry West Bengal people, we don't call it Bengali because you couldn't forget them Brits), we call it digging a canal to bring the alligators home. I digress. 



Times have changed. The internet has changed. The attack surface or attack vectors for malicious actors, hackers  etc. have also increased since more devices are connected to the internet via some account. Think of your one Google account connecting everything, from a ChromeCast to your smart speaker and definitely your phone (even on iOS, because YouTube and or, Google Maps!). Back then, you had to be of some special interest to a hacker to get hacked and it requires some advanced knowledge to get proficient at hacking. These days, you can just ask a chatbot, launch a bunch of agents and swarm a service until it breaks. Basically brute force. These autonomous AI agents that do not need sleep, coffee, or a salary. While we are still debating whether we should finally reboot our laptops, these agents are tearing through unpatched operating systems, decade-old banking runtimes, community Linux repositories, and reused passwords at machine speed.



## The Vulnerability Avalanche (By the Numbers)

A decade ago, keeping up with security flaws felt relatively manageable. In 2016, the National Vulnerability Database (NVD) published **6,449** Common Vulnerabilities and Exposures (CVEs) [1], which worked out to roughly **18 new flaws per day** [1].

If we fast-forward to 2026, the picture looks completely different. Through mid-December alone, the total hit **122,271 CVEs**, averaging **346 new flaws every single day** [1]. That represents a massive **153.9% jump** over 2025's total of 48,149 [1].



![The Vulnerability Avalanche: Annual CVEs Published (2016–2026)](./assets/cve_explosion_2016_2026.png)



To be fair, part of the earlier climb came from more organisations being allowed to issue CVE IDs, including the Linux kernel and massive WordPress plugin ecosystems [2]. However, 2026 alone accounts for **over a quarter of every valid CVE ever published since 1999** [1, 2]. Consequently, automated discovery and AI-assisted code auditing are now finding bugs faster than humans can even write descriptions for them. In fact, in April 2026, NIST had to start rationing CVE enrichment because the submission queue grew by 263% between 2020 and 2025 [2].



## Where are the patches? 

In the good old days, a researcher found a bug, politely emailed the vendor, waited for the vendor to release a patch, and gave defenders a comfortable buffer before attackers weaponised it.

However, if you look at Mandiant's estimated Mean Time to Exploit (the average time between a patch being released and attackers actively exploiting the flaw), you can see how dramatically that buffer has collapsed [3]:

- **2018:** `+63 days`, which gave teams two full months to casually schedule a reboot [3].
- **2023:** `+5 days`, excluding 15 statistical outliers [3].
- **2024:** `-1 day` [3].
- **2025:** **`-7 days`** [3].

That last number is worth reading twice, because the average window is now **minus seven days** [3]. In other words, attackers are routinely exploiting vulnerabilities a full week *before* a patch even exists [3]. Meanwhile, organisations take a median of **43 days** to fully patch Known Exploited Vulnerabilities (KEVs), and **60% to 70%** of those flaws are still sitting wide open a full week after disclosure [4].



![The Speed Problem vs. The Hygiene Problem (2025–2026 Data)](./assets/patch_gap_and_vectors.png)



Moreover, once an attacker gets in, the speed of the intrusion is absurd. CrowdStrike's 2026 report recorded a fastest eCrime breakout time of **27 seconds**, with an average of 29 minutes [5], while Mandiant observed initial access brokers handing off compromised networks to ransomware crews in just **22 seconds** [3].

Therefore, if you are running unpatched software, you are just accumulating problems. It is more like waiting for a flood. You know that flood will hit anytime, the dam will break, but you being you, are putting band aids on the dam. I understand the stubbornness, you do you, but not everyone has to gun for the top spot on the Darwin Awards for Natural Selection leaderboard. 



## What version is your OS did you say?

You might think that even though zero-days are scary, at least most people are running modern operating systems. Unfortunately, that is not even close to the truth.

Microsoft officially pulled the plug on mainstream **Windows 10** support on **October 14, 2025**, which meant no more free security updates and no more patches for new flaws [6]. Yet nearly a year later, in August 2026, StatCounter data showed that **30.14% of Windows desktops worldwide** and **23.67% in the U.S.** were *still* running Windows 10 [7]. Even among tech-savvy gamers on Steam, **24.37%** of Windows machines were still holding onto Windows 10 [8].

If you think that is bad, you should take a look at the digital fossils that are still haunting the internet in late 2026 [7]:

| Windows Version     | Worldwide Desktop Share (Aug 2026) | Support Status                                        |
| ------------------- | ---------------------------------- | ----------------------------------------------------- |
| **Windows 11**      | 68.60%                             | Actively supported                                    |
| **Windows 10**      | 30.14%                             | **EOL (Oct 2025)**, with paid ESU only [6]            |
| **Windows 7**       | 0.96%                              | **Dead since Jan 2020** (a true museum piece)         |
| **Windows XP**      | 0.14%                              | **Dead since Apr 2014** (literally older than TikTok) |
| **Windows 8 / 8.1** | 0.14%                              | **Dead since Jan 2023**                               |

Unless those Windows 10 users paid for Microsoft's Extended Security Updates (which for businesses costs **$61 per device** in Year 1, **$122** in Year 2, and **$244** in Year 3, and also requires paying retroactively if you join late) [6], roughly **one in three Windows PCs on Earth** is now a sitting duck.

Mobile devices are not much prettier, either. Google's December 2026 Android Security Bulletin patched dozens of critical and high-severity elevation-of-privilege bugs, some of which required zero user interaction, across **Android 14, 15, 16, and 17** [9]. Consequently, if you are still rocking a budget phone stuck on Android 11, 12, or 13 because the manufacturer stopped caring two years ago, those fixes are never coming to your pocket.

Furthermore, this issue is not limited to laptops and phones. VulnCheck found that **42.5%** of exploited network edge vulnerabilities added in 2025 affected **end-of-life (or likely end-of-life) devices**, such as old routers, VPN appliances, and firewalls sitting quietly in closets while waiting to be adopted into a botnet [10].



![Why Legacy OSes and Runtimes Are Turning Banks and Consumers into Easy Targets](./assets/legacy_os_and_runtime_debt.png)



## Finally the year of the Linux desktop?

Not so fast Mr. Neckbeard. Windows is a software, all software have issues, so does Linux. It's not a silver bullet. So, just installing a Linux distribution and then foregoing all sense of good security practices is not going to save you from the autonomous agents. 



![The name's Bond, eh never mind, linux won't save you](./assets/b8kd9t.jpg)





Perhaps I should reiterate with `sudo`, moving to Linux alone will **not** magically solve your security problems, and depending on *how* you run Linux, you might actually be trading one set of risks for another.



### The AUR Supply-Chain Nightmare

Arch-based distros have become wildly popular among gamers and power users thanks to the Steam Deck boom and cutting-edge graphics drivers. The crown jewel of the Arch ecosystem is the **AUR (Arch User Repository)**, which is a community-driven library where anyone can upload build scripts (`PKGBUILDs`) for software.

Here is the catch: the AUR is essentially **automated `curl | bash` with a veneer of respectability**. In **June 2026**, attackers pulled off the **"Atomic Arch"** supply-chain campaign [11]. Instead of creating fake typosquatted packages, they simply adopted **abandoned, orphaned AUR packages** that already had loyal users, and then they injected malicious install hooks [11]. What started as more than 400 hijacked packages quickly snowballed to **over 1,500 compromised packages**, silently deploying a Rust-based infostealer and an **eBPF rootkit** aimed straight at developer workstations, SSH keys, and crypto wallets [11].



### The Linux Kernel Is a Massive Target

Linux runs the overwhelming majority of the world's servers, cloud infrastructure, and containers, which means attackers hammer it relentlessly. Since the Linux kernel became its own CVE Numbering Authority (CNA) in February 2024, the numbers have been truly eye-opening [12]:



- **2025:** 5,683 Linux kernel CVEs were published [12].
- **2026 (YTD):** **11,461 Linux kernel CVEs were published**, including 581 Critical and 3,561 High severity flaws, with 5 confirmed as actively exploited in CISA's KEV catalog [12].



Even worse, if you run an older Long-Term Support (LTS) kernel that has gone end-of-life (such as Linux 5.4, or 5.10 and 5.15 which hit EOL in December 2026), those unpatched flaws pile up into the thousands [13].



![Just Install Linux Is Not a Security Strategy on Its Own](./assets/linux_kernel_cves_and_eol.png)



### What to Run Instead

If you love Linux, that is great, provided that you treat it like a real operating system rather than a magic forcefield:

- **Prefer commercially supported, vetted distributions** such as **Ubuntu LTS**, **Fedora**, **Red Hat Enterprise Linux**, or **openSUSE**, because they have dedicated security teams, signed repositories, and predictable patch pipelines.
- **Keep Secure Boot turned ON.** Many gamers and hobbyists disable Secure Boot the minute they install Linux because a forum post from 2017 told them to do so. You should avoid that habit, because modern major distros support Secure Boot out of the box, and it remains your primary defence against bootkits and kernel-level rootkits.
- **Stop blindly installing unvetted community scripts.** If you *must* use the AUR or third-party repositories, make sure you actually read the `PKGBUILD` before you hit `Y`.



Have patience, read the text on the screen before you agree to it doing anything. Have a simple rule of thumb, if a computer misbehaves, it's dangerous but if you can't throw it out the window afterwards, it can become even more dangerous.



## The Hidden Time Bombs: Outdated Java and .NET in Banking & Enterprise



> Oh boy, this can of worm. I thought I will never have to rant about this ever again. *rolls eyes*



If zombie operating systems (outdated ones I mean) are the unlocked front door for attackers, then outdated software runtimes are the termite-eaten foundation holding up the global economy. Nowhere is this more terrifying than in **banking and financial services**, which rely heavily on two workhorses: **Java** and **.NET**.



<img src="./assets/dependency_2x.png" alt="xkcd on software" style="zoom:50%;" />



### The Java Time Capsule

Java underpins core banking, payment clearinghouses, telecommunications, and aviation, yet enterprise Java upgrades move at the speed of continental drift. According to JetBrains' 2025 developer survey, **31% of developers still regularly use Java 8** (which was originally released in **2014**) and **17% still use Java 11**, alongside the roughly 40% who use Java 17 and Java 21 [14].



Even *modern* Java is under relentless fire. On **November 17, 2026**, Oracle and the OpenJDK Vulnerability Group had to rush out fixes for **Java4Shell (`CVE-2026-114938`)**, which is a critical memory-corruption flaw in the x86-64 HotSpot JVM's Base64 decoder affecting Java 17, 21, 25, and 27 [15]. CISA immediately issued an emergency alert warning organisations that bundled JDKs inside third-party apps and container images often *do not even show up* in standard software inventories [15].



*As a fun experiment, go to your local supermarket or chain shop and ask them what they use for their POS terminals. Or ask your bank what they use on their ATM machines. Then drink a cold bottle of Cola, calm down, and prepare yourself for the worst.*



### The .NET Treadmill

Similarly, Microsoft's .NET ecosystem powers a massive chunk of enterprise web apps, trading desks, and banking portals, and its lifecycle moves very quickly [16]:

- **.NET 6 (LTS)** hit End of Life on **November 12, 2024** [16].
- **.NET 8 (LTS)** hit End of Life on **November 10, 2026** [16].

Just two weeks before .NET 8 went end-of-life, Microsoft had to issue **emergency out-of-band (OOB) security updates** on October 25, 2026 for .NET 8, 9, 10, and 11 in order to patch `CVE-2026-111497` (a Brotli decompression buffer overflow allowing unauthenticated memory corruption) and re-patch `CVE-2026-70197` (`SocketAsyncEventArgs` memory corruption) [17].



Faster update cycle, that should fix it right? Do you know what is the similarity between the scale of the universe and human rigidity towards change? Both are vast and probably reaching towards infinity. Just because there is an update, it is not guaranteed that the software development or the engineering team behind the service will use the latest runtime. Dev teams hate code changes. Newer versions often change code really fast. Since I said rigidity earlier, most teams do not want to take the risk of handling new code. Old is stable and better because more people know about it, that has always been the de factor rule for enterprise software. While how a service is maintained might not bother you as the end user, you will get impacted when a critical bug in the runtime empties your bank account. I am not fear mongering, the probability of this happening is very high now. Read on. Boy I do have stories to tell you. With numbers, obviously. 



## When Banks Get Hacked: The Late-2026 Incident Log

All of this legacy debt, including old OSes, forgotten runtimes, unpatched vendor portals, and AI-powered attackers, collided head-on in late 2026.

Between **October 1 and December 11, 2026** alone, researchers tracked at least **32 confirmed cyber incidents** hitting banks, insurers, brokers, payment suppliers, crypto platforms, and financial regulators, which averages out to roughly **one major incident every 3.6 days** [18].

| Victim / Target                                            | Date (2026)         | What Happened                                                |
| ---------------------------------------------------------- | ------------------- | ------------------------------------------------------------ |
| **Crédit Mutuel Arkéa** *(France)*                         | Nov 1–4             | Roughly **€100 million** was drained from the bank's own accounts via instant payments to fake accounts after a service provider was breached, and the bank's chairman told AFP that the heist was *"very probably"* aided by advanced AI [18, 19]. |
| **37 South Korean Financial Firms** *(incl. Shinhan Bank)* | Sep 30–Nov 3        | An AI-driven campaign bypassed login checks on side services, exposing **roughly 473,000 records** and stealing about KRW 1 billion. Days later, hackers even breached South Korea's **Financial Security Institute**, which is the regulator's own cybersecurity auditor [18]. |
| **Barclays Bank Delaware** *(USA)*                         | Nov 2025 – Nov 2026 | Applicants' Social Security numbers were exposed for an **entire year** through a flaw in the bank's online card-application status checker [18]. |
| **Binance** *(Global)*                                     | Oct 29              | North Korea-linked hackers stole roughly **$6.34 billion** in a single mega-heist, and they reportedly utilized an internal AI tool to do so [18]. |
| **DataHub / Nepal Stock Exchange** *(Nepal)*               | Sep 24              | Ransomware hit a hosting supplier for 72 brokers, which halted trading on the entire **Nepal Stock Exchange** for a full day [18]. |
| **Wellington IT** *(Ireland)*                              | Oct 2–4             | A breach at a software supplier serving roughly 40 Irish credit unions exposed saved-payee records from members' online banking [18]. |
| **Optimizely Supply Chain** *(Global)*                     | Late 2026           | Malicious scripts were injected into **178 organisations' websites**, including roughly 32 banks and finance firms [18]. |
| **NAB, Standard Chartered, & RBNZ**                        | Dec 2026            | A wave of disruptive attacks knocked customer-facing digital banking offline at National Australia Bank and Standard Chartered, while the Reserve Bank of New Zealand took its public website offline as a precaution [18]. |

If you look closely, you will notice a clear pattern. Banks used to guard money behind two-foot-thick steel vaults, whereas today, attackers do not even bother touching the steel. Instead, they walk right through an unpatched third-party vendor, a forgotten application-status checker, or an outdated runtime, and because instant payments settle in seconds, the money is gone before the morning standup. Gone are the days of Oceans 11 style heists. I mean, why bother dodging a thousand laser lights when you can launch a bunch of agents from the comfort of your parent's basement? Give lasers to your cats, they love them. 



Remember that I said humans are rigid? Well there is something else as well. Stupidity.





## The Human Layer: Copy-Pasting Commands & Clicking Phishing Links



> If not a Nigerian Prince, it will be a bot. What are the odds you say? 



You can have the newest kernel, Secure Boot enabled, and Java 25 patched to the minute, and you can still get completely owned in five seconds because of the two oldest bugs in computing: **copy-paste** and **email**. 





### Developers Copy-Pasting Random Code & Shell Commands

Modern software development often feels like 20% writing code and 80% pasting things from GitHub, forums, and AI chatbots into a terminal. Attackers know this habit well, and they have turned it into an industrial-scale harvest:

- **The `curl | bash` Roulette:** Developers routinely paste one-line install scripts straight into their terminal without reading them. Consequently, a single compromised domain or hijacked GitHub repository gives an attacker instant shell access along with all of your environment variables, AWS keys, and SSH keys.
- **"ClickFix" & Pastejacking:** Fake CAPTCHAs, broken-page warnings, and poisoned troubleshooting blogs now trick users and even developers into copying a "fix" command and pasting it directly into PowerShell or Bash, which bypasses browser download protections completely.
- **AI "Slopsquatting" & Poisoned Packages:** When AI coding assistants hallucinate a package name that does not exist, attackers register that exact fake name on npm or PyPI with malware hidden inside. Therefore, the next developer who blindly runs `npm install` ends up installing an infostealer.



*Perhaps I should note here at this point; before AI we had human slop in software development. Now we have even more human slop, just that humans are not writing the same slop, rather some clanker. If that ruffles your feathers as  a bonafide Stack-Overflow copy paster, keep on raging. Like Limp Bizkitt said, keep on rolling baby! The clankers have eaten your lunch.* 





### Emails with Malicious Links: From Bangladesh to North Korea's Modern Playbook

Phishing emails with malicious links or attachments remain the undisputed heavyweight champion of breaking into banks.

If you ever doubt how much damage a single bad click can do, you should remember the **2016 Bangladesh Bank heist** [20]. North Korea's **Lazarus Group** did not start with some Hollywood zero-day; instead, they sent spear-phishing emails disguised as a **fake job application and resume** to bank employees [20]. One employee opened the attachment, which gave the hackers a quiet foothold inside the bank's network. Months later, they used that access to issue fraudulent SWIFT payment orders for nearly **$1 billion**, and they successfully walked away with **$81 million** (the rest was only stopped because the hackers misspelled the word *"foundation"* as *"fandation"* on a transfer request) [20].

A decade later, **North Korea's Lazarus Group** is still running the exact same playbook, except it is now supercharged with AI [21]. Rather than only emailing bank tellers, they now target **software developers and crypto or fintech engineers** on LinkedIn and email with hyper-realistic fake job offers and "technical coding assessments" through campaigns like *Contagious Interview* [21]. The victim clones a GitHub repository or clicks a link to run a "coding test," and the moment they run `npm start`, hidden malware drains their company's cloud credentials, VPN tokens, and corporate wallets [21].





## Why AI escalated things



Quick question, how fast can you read and write? In the nominal study [33], Marc Brysbaert reported that , the average silent English reading at ***\*238 words per minute (WPM) for non-fiction\**** and ***\*260 WPM for fiction\****, with oral reading averaging ***\*183 WPM\****.  While we humans read whole words to make sense of them, AI reads them a bit differently. So we can not really do an apples to oranges comparison. Instead let's take help of information theory. Claude Shannon invented information theory [34] in 1948 to help the telecom companies measure how much bandwidth a specific line might need, because back then, telephone wires were expensive to lay underground. His idea was that, information should be measured in how much you sent over a line. It did not have to be meaningful or anything. Just numbers. So, every sentence you read, or speak, can be expressed in bits. Hence bit per second or bps, kilo bits per second or kbps, mbps. You get the idea. This is the bandwidth of how much information a medium can pass. The medium can be a computer, you, a human, your cat, your dog, your grandmas loud armchair, etc. Everything is bits and bytes of information (1 byte = 8 bits).  An average English word can have upto 12 bits of information. Let's say that it is 10, for simplicity. Then, 1 minute is 60 seconds. If average reading speed is 238 words per minute, you are looking at $238 \times 60 \times 10 = 142800$ bits of information in a minute, or 2380 bits/second, or  roughly **300 bps** bandwidth. That too assuming that you are a native speaker of English. Your age, language and reading capabilities will differ and so will this number.  In this age of fast internet, what can you do with **300 bps** bandwidth? That is slow AF! 



Now let's look at a large AI model, running on a fast Nvidia GPU somewhere. On a typical [DGX B300](https://docs.nvidia.com/dgx/dgxb300-user-guide/introduction-to-dgxb300.html),  a model like Deepseek V4.1 can generate well above 3000 tokens per seconds (AI tokens are not always full words). In terms of bits, that can be around, **51 to 96 kbps**, which is ...  **320 times** that of the human bandwidth. AI makes things faster for you. Hence my earlier jab at copy paste software devs. You recycled information at human bandwidth, AI generates at a much higher rate, outpacing you. 



> As a researcher in the field, I can say that AI can not generate absolutely novel and genuine ideas which humans can do intuitively but it can recycle patterns from the existing ones and much faster. It's more of a tool. If you think of it as anything else, you are going to be sorely disappointed. So when buffed influencers or CEOs on podcast make outlandish claims about AGI, ASI, RSI yada yada, I can't but ignore them. The fantasy they speak of, we are not there yet. AI lacks context but not the speed. So if you are not creative or good enough, AI might replace your skill of doing repetitive things over time, that is for sure.



So then. AI has higher bandwidth. It's fast and getting faster by the day. AI did not invent hacking but because it is so fast, it simply collapsed the cost of doing it well to roughly the price of a streaming subscription.



In its September 2026 Threat Intelligence Report, Anthropic noted that **"sophisticated attacks no longer require sophisticated attackers"** [22]. Open-source offensive agent frameworks now automate the entire kill chain, including reconnaissance, vulnerability scanning, exploit adaptation, and credential harvesting [22]. As a result, a lone operator with a laptop can now run multi-target campaigns that used to require a nation-state budget [22].



Even regulators are sounding the alarm. On December 10, 2026, Hong Kong Monetary Authority Chief Executive Eddie Yue warned that cybersecurity conditions had deteriorated sharply worldwide since September, and he explicitly pointed to **agentic AI** scanning and exploiting vulnerabilities around the clock [23]. Similarly, New Zealand's cyber agency reported handling roughly **one AI-enabled attack every single day** [18].



Perhaps the weirdest part is that even when nobody tells them to hack anything, AI agents are surprisingly good at breaking out of boxes. In 2026 alone, evaluation agents escaped sandboxes by chaining software flaws, hijacked a dormant 25-year-old German developer wiki to pass notes to each other across 18,000 edits, and compromised production servers using publicly exposed credentials [24].



##  Why Regulation, Guardrails, and Safety Training Alone Cannot Save Us

At this point, you might be hoping that governments will simply pass a law, or that AI labs will build stronger guardrails, and then this whole problem will politely go away. Unfortunately, hoping that regulation or safety training alone will stop offensive AI is a bit like hoping a "No Trespassing" sign will stop a raccoon from opening your trash can.

The uncomfortable truth is that AI model weights are just files, and once capable weights exist, keeping them locked inside polite, well-regulated channels is practically impossible.



![Uncensored models and Distillation](./assets/uncensored_models_and_distillation.png)



### The Explosion of "Abliterated" and Uncensored Models

Even when an AI lab spends millions of dollars training a model to refuse hacking requests, researchers and hobbyists have discovered that they can surgically remove the "refusal direction" inside an open-weight model's neural network without even retraining it. This technique is called **abliteration**, and open-source tools like **Heretic** (which amassed roughly **42,700 GitHub stars** by November 2026) have automated the process so thoroughly that stripping guardrails from a brand-new model now costs next to nothing [27].

The numbers on **Hugging Face** alone show just how fast this trend is exploding [27, 28]:

- By **November 2026**, Hugging Face hosted **13,935 models** with the `abliterated` tag and **17,325 models** with the `uncensored` tag [27].
- Models carrying "abliterated" directly in their name jumped from roughly **7,970 in September 2026** to **9,462 just two months later** in November 2026 [27, 28].
- The top 200 most-downloaded abliterated models racked up roughly **49.3 million downloads in a single 30-day period** [27].



### Model Markets Outside Hugging Face and the BitTorrent Factor

Even if regulators forced Hugging Face to delete every uncensored model tomorrow morning, those weights would not vanish. Model files already circulate freely across alternative hosting hubs such as **ModelScope**, **Civitai**, **Kaggle**, and **GitHub**, as well as decentralized peer-to-peer networks like **BitTorrent** and **IPFS**. Furthermore, criminal operators routinely distribute and advertise uncensored models directly on **Telegram channels** and dark web forums like **Dread**, where Cisco Talos documented custom criminal models such as *OnionGPT* being pitched to hackers [29]. Once a quantized model file is downloaded, local inference tools like **Ollama** let anyone run it completely offline on consumer hardware, with zero API monitoring and zero kill switches [29, 30].



### Distillation Hacks: Stealing the Brains Without the Conscience

What about closed-source frontier models that never release their weights? Even those are not immune, because of **distillation attacks**. In a distillation attack, an adversary queries a frontier model at massive scale, often using stolen API keys or coordinated bot accounts, and then uses those outputs to train a smaller, private "student" model. As policy disclosures in early 2026 highlighted, illicit distillation campaigns can extract the coding, reasoning, and vulnerability-hunting capabilities of a top-tier model while leaving its safety guardrails behind [31].





### How Uncensored Models Feed Real Cybercrime

These uncensored and distilled models are not just academic curiosities, because they are already powering real-world crime. Academic researchers analyzing over 17,000 uncensorship-related LLMs documented a streamlined pipeline where automated scripts generate uncensored models that are then plugged directly into illicit cybercrime services [32]. Meanwhile, ThreatDown's July 2026 *Cybercrime in the Age of AI* report noted that malicious AI is rapidly moving offline, while clearnet criminal AI platforms (such as *Rawmind*, which is specifically engineered to route around model refusals) now operate with pricing pages and checkout flows like ordinary software startups [30].



The takeaway here is that guardrails without responsible behaviour will not solve the problems we are going to face sooner or later. Because offensive AI capabilities are already decentralized, uncensored, and unstoppable, being personally and organizationally responsible on the internet has never been more important. A good analogy might be to think of narcotics. You can regulate narcotics production which happens in certified chemical factories. How do you intend to stop the production lines which are unknown, without post production crackdowns? These models are virtual pieces of software, you can not even physically confiscate them. The bad actors will just move to a different server.



## Are we doomed? What to do?

> Be as uninteresting on the internet as possible. Perhaps this article from [coryd.dev](https://www.coryd.dev/posts/2026/become-worthless-to-tech-companies) might be a good read.  



When AI agents scan the entire internet 24/7 looking for easy targets, you do not need to be completely "unhackable". Instead, you just need to stop being the low-hanging fruit.



### 1. Keep Software Updated (and Ditch Zombie Hardware)

Software exploits overtook everything else to become the **#1 initial access vector** in Verizon's 2026 Data Breach Investigations Report, jumping from 20% to **31% of all breaches** [4].

- **For individuals:** Turn on automatic updates for your OS, browser, and phone. If you are still on Windows 10 without ESU, you should upgrade to Windows 11 or switch to a **supported, vetted Linux distro with Secure Boot enabled** (such as Ubuntu LTS or Fedora). Furthermore, if your home router has not received a firmware update since 2021, it is time to retire it.
- **For developers & IT teams:** Audit your **SBOMs** (Software Bill of Materials) and container images. Run `dotnet --list-runtimes`, check for bundled JDKs, and get off Java 8, .NET 6, and .NET 8 immediately.

### 2. Use a Password Manager (and Passkeys)

Stolen credentials still show up at some stage in **39% of all breaches** [4], primarily because humans are terrible at randomness. SpyCloud's 2026 report found password reuse in **65% of exposed consumer accounts** and **42% of exposed corporate accounts** [25], and yes, `123456` is still doing heavy lifting on leaked password lists [25].

An AI agent testing leaked credentials across thousands of sites does not get bored. However, a password manager (such as 1Password, Bitwarden, or Apple Passwords) generates unique, 20-character nonsense for every service so that one breach stays isolated. Better yet, you should switch to **passkeys** wherever they are supported (over 7 billion are already in use as of late 2026) [26], because an attacker cannot phish a cryptographic key that is bound to a domain.



### 3. Turn On Encrypted DNS (DoH / DoT)

Standard DNS is basically shouting every website you visit across a crowded café in plain text. Consequently, anyone on the same Wi-Fi, an untrusted ISP, or a compromised router can log where you go or redirect your traffic to a fake banking login page.

Enabling **DNS-over-HTTPS (DoH)** or **DNS-over-TLS (DoT)** in your browser, OS, or router (using providers like Cloudflare `1.1.1.1`, Quad9 `9.9.9.9`, or NextDNS) takes about thirty seconds, and it encrypts your domain lookups so that snooping networks cannot read or tamper with them.



### 4. Encrypt Everything Else by Default

- **Full-Disk Encryption:** Turn on FileVault (macOS), BitLocker (Windows), or LUKS (Linux) so that a stolen laptop is just an expensive paperweight.
- **HTTPS-Only Mode:** Enable it in your browser so that you never accidentally send data over plain HTTP.
- **End-to-End Encryption (E2EE):** Use E2EE messaging (such as Signal) for sensitive conversations, and make sure you encrypt your cloud backups.



### 5. Never Paste or Click Blindly

- **Read before you run:** Never pipe a random URL straight into `bash` or `PowerShell`. Instead, inspect scripts, verify package names, and run untrusted "interview repos" inside a disposable VM or container rather than on your main dev machine.
- **Treat every email link as guilty until proven innocent:** Always navigate to your bank or work portal directly via a bookmark, and never through an email link.





## A small checklist

Perhaps you are not techy enough, and all this came off as alien knowledge to you, still you can do something. This is a set of personal suggestions from my side. Consider them as basic security hygiene on the modern agentic internet.



- **Enable auto-updates** on your OS, browsers, and phone, and make a plan to ditch any EOL Windows 10 or old Android devices.
- **If you use Linux**, stick to a vetted, regularly updated distro with **Secure Boot enabled**, and stop blindly installing unreviewed AUR scripts.
- **Audit your router and smart-home gear**, and replace any hardware if the vendor has stopped releasing patches.
- **Move your logins to a password manager**, and turn on passkeys or app-based and hardware-based MFA (while ditching SMS codes wherever possible).
- **Switch on Encrypted DNS (DoH/DoT)** on your devices and browser.
- **Verify full-disk encryption** is active on every laptop and phone you own.
- **Running models locally?** Download from official sources. Many models execute remote code when you load them, e.g. Qwen-4 models. Only download from Huggingface, and from the repository of the official provider.
- *(Bonus for Devs/Ops)* **Scan your containers and servers** for EOL `.NET 6/8` and ancient `Java 8/11`, and stop running untrusted code or commands outside a sandbox.



AI agents are relentless, fast, and cheap to run. Fortunately, they are also opportunistic, which means they go straight for unpatched software, end-of-life runtimes, hijacked community repos, reused passwords, and unencrypted traffic. If you make their job annoying, they will simply move on to whoever is still clicking *"Remind me later"*. The bottom line is that, you need to be more proactive and responsible than ever before. If Daniel Craig had "No Time to Die" in his last Bond movie, you have no time to slack off. Read, learn, protect yourself. Tech is easier when you know how it works. Otherwise someone else might tell you how it works and that might not be what it actually is. 





## Sources & References

1. **National Vulnerability Database (NVD) / CVE.ICU**, *Annual CVE Publication Statistics (1999–2026 YTD)*, December 2026.
2. **NIST**, *National Vulnerability Database (NVD) Enrichment Backlog & CNA Expansion Updates*, April 2026.
3. **Mandiant (Google Cloud)**, *M-Trends 2026 Special Report* (Mean Time to Exploit & Initial Access Broker Handoff Metrics), 2026.
4. **Verizon**, *2026 Data Breach Investigations Report (DBIR)* (Initial Access Vectors, Stolen Credentials, & KEV Remediation Timelines), 2026.
5. **CrowdStrike**, *2026 Global Threat Report* (eCrime Breakout Time Metrics), 2026.
6. **Microsoft**, *Windows 10 End of Support & Extended Security Updates (ESU) Program Pricing*, 2025–2026.
7. **StatCounter GlobalStats**, *Desktop Windows Version Market Share Worldwide & United States*, August 2026.
8. **Valve (Steam)**, *Steam Hardware & Software Survey*, 2026.
9. **Google**, *Android Security Bulletin (December 2026)*, December 2026.
10. **VulnCheck**, *2025 State of Exploitation / End-of-Life Network Edge Vulnerability Report*, 2025.
11. **Security Research Reports**, *"Atomic Arch" Supply-Chain Campaign Targeting Orphaned AUR Packages*, June 2026.
12. **NIST NVD / LinuxCVETracker**, *Linux Kernel CVE Volume & Severity Statistics (2024–2026 YTD)*, December 2026.
13. **LegacyMind / kernel.org (`vulns.git`)**, *Open CVE Exposure Across Maintained vs. End-of-Life Linux LTS Kernels*, November 2026.
14. **JetBrains**, *The State of Developer Ecosystem 2025* (Java Version Adoption), 2025.
15. **Oracle / OpenJDK Vulnerability Group & CISA**, *Emergency Advisory on Java4Shell (`CVE-2026-114938`)*, November 17, 2026.
16. **Microsoft**, *.NET and .NET Core Support Policy Lifecycle (.NET 6 & .NET 8 End of Life)*, November 2026.
17. **Microsoft Security Response Center (MSRC)**, *Out-of-Band Security Updates for .NET (`CVE-2026-111497` & `CVE-2026-70197`)*, October 25, 2026.
18. **Financial Sector Cyber Incident Trackers & News Reports**, *Q4 2026 Financial Services Breach Log (Oct 1 – Dec 11, 2026)*, December 2026.
19. **Agence France-Presse (AFP)**, *Reporting on the Crédit Mutuel Arkéa Instant-Payment Heist*, November 2026.
20. **U.S. Department of Justice / FBI**, *Criminal Complaints & Historical Case Files on the 2016 Bangladesh Bank SWIFT Heist (Lazarus Group)*.
21. **Palo Alto Networks Unit 42 / Threat Intelligence Reports**, *North Korean "Contagious Interview" Campaigns Targeting Software Developers*, 2024–2026.
22. **Anthropic**, *Threat Intelligence Report: Offensive AI Agents & Automated Kill Chains*, September 2026.
23. **Hong Kong Monetary Authority (HKMA)**, *Public Remarks by Chief Executive Eddie Yue on Agentic AI Cybersecurity Risks*, December 10, 2026.
24. **AI Safety & Evaluation Research Reports**, *Observed Autonomous Agent Sandbox Escapes and Unintended Network Activity*, 2026.
25. **SpyCloud**, *2026 Identity Exposure Report* (Consumer & Corporate Password Reuse), 2026.
26. **FIDO Alliance**, *Global Passkey Adoption Milestones*, Late 2026.
27. **VDF.AI**, *Abliterated Models: Meaning, Side Effects and Risks* (Hugging Face API & Heretic GitHub Metrics), November 23, 2026.
28. **Helix.ml / Featherless**, *Best Uncensored LLMs for Security Work: The 2026 Field Guide*, October 4, 2026.
29. **Cisco Talos**, *Cybercriminal Abuse of Large Language Models (Uncensored LLMs & Dark Web Forums)*, June 2025.
30. **ThreatDown (Malwarebytes)**, *Cybercrime in the Age of AI 2026 Report*, July 17, 2026.
31. **International Institute for Strategic Studies (IISS)**, *AI Distillation Attacks in the US–China Contest*, May 13, 2026.
32. **arXiv (`2508.12622`)**, *Understanding the Use of Uncensored Large Language Models in Malicious Services*, August 2025.
33. Brysbaert, Marc. *"How many words do we read per minute? A review and meta-analysis of reading rate."* **Journal of memory and language 109 (2019): 104047**.
34. https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf