# Aashita Shyam

M.Tech (Research) student in Communication Engineering at IIT Bombay.
I study how much the Bitcoin peer-to-peer network reveals about its users, and how well relay-level defences hold up.

[Website](https://aashitashyam.github.io) · [LinkedIn](https://in.linkedin.com/in/aashita-shyam)

## Research code

My thesis asks one question from three directions: measure the network, simulate attacks on it, and analyse what the chain itself gives away.

**Measure**
- [bitcoin-p2p-crawler](https://github.com/aashitashyam/bitcoin-p2p-crawler): an asynchronous crawler that speaks the Bitcoin wire protocol (including BIP 155 `addrv2`) and records client versions, service flags, latency and gossiped addresses. Strictly passive.

**Simulate**
- [p2p-deanon-sim](https://github.com/aashitashyam/p2p-deanon-sim): a simulator for source-identification attacks under Bitcoin Core's diffusion relay and Dandelion++. With 10% of peers adversarial, a first-spy estimator finds the source in about 33% of trials under diffusion and about 12% under Dandelion++.

**Analyse the chain**
- [bitcoin-address-clustering](https://github.com/aashitashyam/bitcoin-address-clustering): entity clustering with the common-input-ownership heuristic and a conservative change-address heuristic, with CoinJoin exclusion and a per-merge audit log.
- [bitcoin-address-web-collector](https://github.com/aashitashyam/bitcoin-address-web-collector): a crawler that finds Bitcoin addresses published on the web and stores them with their source and context.

## Also

Cryptanalysis of lattice-based post-quantum schemes (LWE, Ring-LWE, Module-LWE), with a focus on concrete security against lattice-reduction attacks.
