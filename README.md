# Hi, I'm Adam Fan

## Education

- NCKU CSIE, Junior · Purdue ECE–NCKU CSIE Dual Degree Program candidate
- GPA 3.85/4.0
- TOEIC 980/990

## Experience

- Summer intern, Network and System Laboratory, Academia Sinica — Jul 2026 — Sep 2026
- Research Assistant, Network and System Laboratory, Academia Sinica — Sep 2026–
- Undergraduate Researcher, Computer & Internet Architecture Lab, NCKU — Jul 2026–

## Research

- Performance measurement of bmv2, the reference P4 software switch: *How bmv2 Performance Numbers Depend on Build and Runtime Options*,
  accepted as a short paper at [PAM 2027](https://pam2027.furg.br/), the Passive and Active Measurement Conference (Mar 2027).
- Learned index structures for packet classification (capstone, NCKU CIAL, advised by Prof. Yen-Kuang Chang).
  Patches and an exhaustive certifier: [nuevomatch-error-bound-fixes](https://github.com/Adam010341/nuevomatch-error-bound-fixes)
- Post-quantum TLS negotiation measurement (course project): a research of how public HTTPS servers negotiate hybrid ML-KEM key exchange in TLS 1.3 [tls-pq-negotiation-scan](https://github.com/Adam010341/tls-pq-negotiation-scan).
  Found and reported bug in rustls: ([GHSA-w44r-93j7-qv28](https://github.com/rustls/rustls/security/advisories/GHSA-w44r-93j7-qv28)/CVE-2026-123611, fixed in 0.23.46).

## [NDTwin](https://ndtwin.org): open-source network digital twin

🏆 One of the five winning projects of the [2026 A\* Awards (金仝獎)](https://www.iii.org.tw/zh-TW/news/newsroom/iii-news/9e3ec417-242e-4657-bc54-95424cced572), Institute for Information Industry, Taiwan, for smart networking (Dec 2026).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/p4-packet-walk-dark.svg">
  <img alt="Animated NDTwin architecture: NDTwin apps (traffic-engineering, energy-saving, simulation / AI-driven) talk to the NDTwin kernel, which talks REST to two interchangeable backends. In the P4 backend (my addition), the P4 proxy agent drives BMv2 simple_switch_grpc in Mininet over P4Runtime (gRPC); a packet crosses h1, s1, s2, h2, each switch lights the ndtwin_switch.p4 table it matched (flow_5tuple first, ipv4_lpm on a miss), and a 1-in-256 sampled copy goes to the proxy, which sends synthesised sFlow v5 to the kernel. In the upstream OpenFlow backend, the Ryu controller drives Open vSwitch in Mininet over OpenFlow, and OVS sends sFlow to the kernel." src="assets/p4-packet-walk-light.svg" width="800">
</picture>

### Tech stack

<a href="https://skillicons.dev"><img alt="Skills" src="https://skillicons.dev/icons?i=c,cpp,py,java,verilog,matlab,bash,cmake,latex,linux,ubuntu,git,githubactions" height="32"></a>
