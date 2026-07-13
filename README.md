# Hi, I'm Renato. I fix things.

I have been fixing things since I was a teenager. I started as an electrician, then worked as an electronics technician, building circuits and programming microcontrollers in BASIC and C. In 2003 I moved to software, and the work is still the same: understand how a system really works, find what is wrong, and fix it.

## What I do

**Deep troubleshooting and root cause analysis.** Most of my career was on the hard side of production: live site investigations, forensic debugging, postmortems. I worked for years as a Tier 4 escalation engineer, the last stop before the problem goes unsolved.

**Across runtimes and languages.** I go deep on the JVM (profiling, GC, memory leaks) and .NET (runtime dumps, Large Object Heap issues). I have also built and debugged production systems in Go, C++, Node.js, and Python. The language changes, the method does not.

**Network and protocol debugging.** 12 years in real-time communications (SIP, VoIP, WebRTC, CTI/IVR integrations) taught me to read protocols on the wire, packet by packet, with tools like Wireshark and tcpdump. Today I work with payment protocols: tokenization and device tokens.

**Performance engineering.** Latency hunting, capacity planning, profiling under load. I helped scale a service from 5M to 20M users keeping 99.99% availability, and cut $300K/year by replacing a geolocation service with an offline database and a sync pipeline.

**Building tools that remove manual work.** Serviceability tools, deployment SDKs, automation. One of these ideas became a US patent application for AI-assisted incident resolution (US20220239711, filed 2021).

## Some things I am proud of

- A system that recognized rotary-phone pulses as DTMF, so customers with legacy hardware could use modern IVRs. Signal reverse engineering applied to a business problem.
- Porting a C++/Windows SIP softphone to Objective-C/macOS, rewriting the UI and all device I/O layers. It kept Apple as a customer.
- A TLS-via-tunneling workaround that unblocked an R&D product.
- An Azure Functions blob splitter that unblocked a stuck data migration for several teams.

## Currently

- Working on payments at Google (tokenization, device tokens).
- Studying Linux kernel internals and eBPF, because I like to know what happens under the hood.
- Exploring how LLMs can speed up performance investigations without losing rigor: AI proposes hypotheses, evidence decides.

## Coming to this profile

- `perf-lab`: documented performance investigations, symptom to root cause, including the dead ends.
- An AI-assisted flamegraph analyzer.

## Elsewhere

- [LinkedIn](https://www.linkedin.com/in/renato-r-resende)
- resenderr@gmail.com

*Opinions here are my own.*
