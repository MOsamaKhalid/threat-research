---
layout: default
title: About
description: Independent malware analysis, reverse engineering and detection engineering research.
---

# About

## Independent malware research

I am a senior threat analyst writing as **Cyb3r_N1nj4**. I take malware apart — from
first triage through recovered payloads and decoded behaviour — and turn every finding
into detection content defenders can deploy the same day.

This site is where that research is published.

## Focus

<ol class="focus">
  <li><span>01</span>Malware analysis and reverse engineering</li>
  <li><span>02</span>Multi-stage delivery chains and payload recovery</li>
  <li><span>03</span>Memory forensics and in-memory implants</li>
  <li><span>04</span>Detection engineering — YARA, Sigma, hunting logic</li>
  <li><span>05</span>Threat intelligence and ATT&CK-mapped reporting</li>
</ol>

## Areas

<div class="areas">
  <div>
    <h3>Malware analysis</h3>
    <ul>
      <li>Multi-stage delivery chains</li>
      <li>Unpacking and payload recovery</li>
      <li>Loaders, RATs and implants</li>
      <li>MSC, CHM, LNK and script delivery</li>
      <li>Android malware</li>
    </ul>
  </div>
  <div>
    <h3>Reverse engineering</h3>
    <ul>
      <li>Static and dynamic analysis</li>
      <li>Obfuscation and string decoding</li>
      <li>Shellcode and reflective loaders</li>
      <li>Anti-analysis and sandbox checks</li>
      <li>Syscall and API-hook evasion</li>
    </ul>
  </div>
  <div>
    <h3>DFIR</h3>
    <ul>
      <li>Memory forensics</li>
      <li>Injection and hollowing detection</li>
      <li>Persistence auditing</li>
      <li>Network capture review</li>
      <li>Scope assessment</li>
    </ul>
  </div>
  <div>
    <h3>Detection engineering</h3>
    <ul>
      <li>YARA signatures</li>
      <li>Sigma and SIEM queries</li>
      <li>Behavioural hunts</li>
      <li>IOC packages</li>
      <li>ATT&CK mapping</li>
    </ul>
  </div>
</div>

## How a case runs

Samples land in an isolated Windows lab I built and automate myself. Every case runs
the same way, in the same order:

- **Triage first** — hashes, packer and entropy checks, PE structure, strings and
  capability extraction. Plenty of samples are answered here without being run at all.
- **Static before dynamic** — read the code before executing it.
- **Detonation under instrumentation** — process, registry, filesystem and network
  capture throughout.
- **Memory last** — injection detection and carving payloads that never touched disk.
- **Detections out the other end** — written from artefacts I recovered, not from
  someone else's reporting.

Conclusions carry a confidence rating, and gaps are stated rather than filled in.

## Background

First-author peer-reviewed research on machine-learning detection of fileless malware
from memory, published in *Sensors* (MDPI) and cited 66 times. MS in Computer Network
and Security. CEH certified.

## Detection content

YARA rules and IOC sets live in the
[Malware_Analysis repository](https://github.com/MOsamaKhalid/Malware_Analysis).

## Contact

Corrections, collaboration, and takedown requests from owners of compromised sites are
welcome — open an issue on
[the repository](https://github.com/MOsamaKhalid/threat-research/issues).

## Disclaimer

All analysis is performed in a controlled, isolated environment. Everything published
here is for defensive and educational use. Indicators are defanged and no runnable
malware is hosted on this site.
