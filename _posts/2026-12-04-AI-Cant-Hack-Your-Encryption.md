---
layout: post
title: "AI Can't Hack Your Encryption"
subtitle: "(If you don't use encryption)"
disclaimer: |
  **A note on terms.** Superintelligence is a specific subset of artificial intelligence, not another name for it. Nick Bostrom's book [*Superintelligence: Paths, Dangers, Strategies*](https://en.wikipedia.org/wiki/Superintelligence:_Paths,_Dangers,_Strategies) is the standard reference. The Trump Administration can fuck the hell off.
description: "The NSA told national security system owners to speed up the move to post-quantum cryptography. Here is what changed, what the advisory asks for, and what to do first."
keywords: "post-quantum cryptography, NSA, CNSA 2.0, ML-KEM, ML-DSA, harvest now decrypt later, firmware root of trust, TLS 1.3, cryptographic agility, PQC migration"
audio: /audio/posts/AI-Cant-Hack-Your-Encryption.mp3
---

On December 2, 2026, the National Security Agency (NSA) posted a short [press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) with an urgent word in it. It tells the owners, operators, and vendors of National Security Systems to "immediately accelerate" the move to post-quantum cryptography [1]. The release gives no new deadline. It says to hurry on work that already had deadlines.

> **NSS** means National Security Systems, the government systems that carry sensitive or classified work.

> **Post-quantum cryptography**, or PQC, is encryption and signing math built to hold up even against a large quantum computer. It runs on the computers we have now.

I build software, and I write security tools that read logs. Encryption is the floor those tools stand on. So I read the release, the seven-page advisory it links, and the NSA's own timeline FAQ, a page of common questions and answers [1][2][3]. The FAQ is dated October 2026, before the release [3]. I also checked the NIST standards page [4]. Numbers in brackets point to the sources at the end.

## Why the word "immediately"

I see two reasons in the release. The first is the better-known one.

> A **quantum computer** is a machine that uses quantum physics to solve a few kinds of math much faster than a normal computer. A big enough one could break much of the public-key math we use today [4].

> **CNSA 2.0** is the list of algorithms the NSA approves for NSS. It uses ML-KEM for key establishment and ML-DSA for signatures, along with AES and SHA [2][3].

> **Key establishment** is how two machines agree on a shared secret. A **signature** proves a file came from who says it did.

> **FIPS** is short for Federal Information Processing Standards, the rule books NIST writes for government cryptography. **NIST** is the National Institute of Standards and Technology.

NIST published its first three PQC standards in August 2024: FIPS 203 for ML-KEM, FIPS 204 for ML-DSA, and FIPS 205 for SLH-DSA [4]. FIPS 205 is a NIST standard, but it is not on the CNSA 2.0 list [3]. The NSA's list uses ML-KEM-1024 and ML-DSA-87 [2][3].

The second reason is the one that changed recently. "Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use" [1]. That is the release's own label, so I am leaving it as a quote. The advisory mentions its own "super intelligence" mission work [2]. It does not define the phrase "frontier SI companies". The release does not name the companies. It does not name the discoveries. I am not going to guess. What it does say is that this new problem sits beside the older quantum problem [1].

Then there is the part that makes waiting expensive.

> **Harvest now, decrypt later** means an attacker saves encrypted files today and waits for a tool that can read them later.

"Adversaries are already collecting encrypted information to decrypt once the capabilities become available" [1]. That is harvest now, decrypt later. A secret that must stay secret for a long time is at risk today. Someone can copy the file and wait.

The release says the same thing in plain cost terms: "Delaying modernization exposes sensitive information, increases costs, and disrupts critical mission systems" [1].

## The dates were already on the books

The October 2026 FAQ came before the release. It lists four dates [3]:

- January 1, 2027 for new purchases. The FAQ credits that date to a policy called CNSSP 15.
- December 31, 2030 for phasing out equipment that cannot support CNSA 2.0, unless a system gets a waiver.
- December 31, 2031 for full quantum resistance in NSS.
- A 2035 goal from a national security memorandum.

Those dates are for NSS owners and their vendors. Other organizations get guidance, not a legal deadline [3]. The FAQ also says the NSA "does not anticipate any changes at this time" [3]. That line answers a question about quantum computer timelines. It is not a response to the new discoveries [3].

So "immediately" is not a new date. It is a change in tone, and a change in the reason. The agency is telling people to start the work now instead of waiting for the calendar to force them.

## The part you cannot patch

> A **root of trust** is the small piece of hardware or code a device trusts to check that its software is real. It is often baked in at the factory.

The release points at firmware signatures and hardware roots of trust [1]. These are hard to update over a device's life. If the algorithm that checks a firmware update is baked into a chip, you may not be able to change it after you buy the box.

The FAQ is blunt about the cost. It says that starting in 2027, no new NSS product should ship with a burned-in root of trust that uses old math [3]. It also says customers should make sure those services are quantum-resistant at the time of purchase, "or risk being required to purchase new products in 2030" [3]. So the risk for hardware is not a software release. It is a purchase order.

## Six steps, in this order

> **TLS** is the protocol that protects a web connection. TLS 1.3 is the current version.

> A **certificate authority** is a service that vouches for a digital identity.

The advisory lists six actions, ordered so the quick wins come first [2]. It is a starting list, not a full migration plan [2].

1. **Write down where you use crypto.** List internet-facing and internal systems: web traffic, private network links, remote login, certificates, code signing, Wi-Fi, and logins. Record the algorithm each one uses. Flag systems that hold data needing long-term protection [2].
2. **Move web servers to TLS 1.3.** The advisory says this is a configuration change that does not need a major redesign or big vendor work [2]. Turn on PQC settings where they exist. Remove weak options. Where TLS 1.3 is not possible, keep TLS 1.2 with the older approved list of algorithms [2].
3. **Stand up new certificate authorities and roots of trust.** New algorithms need new trust infrastructure [2].
4. **Replace or reissue certificates and re-sign software.** Update trust chains, code signing, and firmware packages [2].
5. **Update software and firmware to turn on PQC features.** Many products already have the feature behind an update. Test in a test environment first. Then turn off the old defaults [2].
6. **Triage what cannot be fixed.** Isolate those systems. Watch live traffic for weak algorithms still in use. Write a mitigation plan with the product, the affected algorithm, and a path forward [2].

The release has its own shorter list.

> **Cryptographic agility** means a system can swap its algorithms without being rebuilt.

It tells organizations to put CNSA 2.0 requirements in purchases and to make sure systems support cryptographic agility [1]. It ends with three steps: inventory, assess risk, triage and implement [1]. The advisory is the longer version.

The advisory says the work should line up with Executive Order 14412 [2]. The FAQ says that order sets a 2031 date for high value assets and high impact systems in federal civilian agencies [3].

## What "immediate" does not mean

It does not mean rip everything out by Friday. The advisory itself says to test updates before production, to use TLS 1.2 where 1.3 is not possible, and to contain systems that cannot be fixed yet [2]. It asks for live detection of weak crypto, not one big switch [2].

It also does not mean only government systems. The FAQ says its guidance is "useful for those seeking to interoperate with NSS, or for any organization seeking similar robust security and interoperability requirements" [3]. In plain words, the NSA says other organizations can use the same guidance [3]. A small team can borrow the same order, even though the rules were written for NSS.

## What I would ask a vendor

The release's Next Steps section says: "Verify vendor PQC readiness and implement mitigations now" [1]. The advisory points to a joint guide called "Post-quantum questions to ask your vendors" [2]. Three questions I would ask:

- Can this product be updated to CNSA 2.0 algorithms, and by when?
- Is the firmware signature check itself quantum-resistant, or burned into hardware that cannot change?
- If it cannot be updated, what is the replacement plan and who pays for it?

A product you buy today with a fixed root of trust may be a product you buy again in 2030 [3].

## Where to start

Write the inventory. One sheet. Product, owner, algorithm, and where it is used. You cannot fix what you have not listed [2].

Then do the TLS work, because it is a configuration change with broad reach and no major redesign [2]. Then ask your vendors the three questions.

My verdict: the useful part of this release is not the alarm. It is the order of operations. The NSA gave a list, put the quick wins first, and admitted that some systems will need a plan instead of a patch. Take the list. Skip the panic.

## Sources

- NSA, [*NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems*](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), press release, December 2, 2026. Source for [1]: the "immediately accelerate" language, the Frontier SI sentence, harvest now decrypt later, and the cost framing. It also covers firmware, roots of trust, the shorter action list, and the Next Steps section.
- NSA, [*Immediate Actions to Push Toward Post-Quantum*](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), Cybersecurity Advisory PP-26-4956, December 2026, version 1.0. Source for [2]: the six ordered actions, TLS 1.3, roots of trust, vendor questions, and the appendix of CNSA 2.0 algorithms.
- NSA, [*CNSA Suite 2.0 and Quantum Computing FAQ*](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF), version 2.2, October 2026. Source for [3]: the 2027, 2030, 2031, and 2035 dates, Executive Order 14412, and the warning about buying hardware again in 2030.
- NIST, [*Post-Quantum Cryptography*](https://csrc.nist.gov/projects/post-quantum-cryptography), accessed December 4, 2026. Source for [4]: FIPS 203, 204, and 205 released in August 2024.
