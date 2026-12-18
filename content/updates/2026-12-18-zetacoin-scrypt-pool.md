+++
title = "Zetacoin keeps a standalone Scrypt pool"
date = "2026-12-18"
draft = false
summary = "ARQOP paused Mydogecoin and Worldcoin AuxPoW under Zetacoin after finding incompatible coinbase parsing; Zetacoin mining remains available on TCP 8890."
updateType = "Mining pool"
chains = ["zetacoin"]
+++

ARQOP has paused Mydogecoin (MYDOGE) and Worldcoin (WDC) AuxPoW under Zetacoin after reviewing the live pool and submission path. The parent coinbase serialization did not parse compatibly in the child AuxPoW path: a MYDOGE candidate returned a `ReadCompactSize(): size too large` error, and source review found a corresponding parsing incompatibility for Worldcoin.

The Zetacoin pool remains enabled as a standalone Scrypt pool on TCP port 8890. After the configuration change and MiningCore restart, the Zetacoin worker reconnected and submitted accepted shares. The port remains configured; this check confirmed the worker session, not public reachability from every network.

The Zetacoin merged-mining links were removed, and the MYDOGE and Worldcoin auxiliary pool entries were disabled. Their daemons and wallets remain available while compatibility with another Scrypt parent or AuxPoW arrangement is evaluated. For now, Zetacoin miners receive Zetacoin pool work only; no MYDOGE or WDC child work or payouts are routed through Zetacoin.

The separate Bitcoin SHA-256d AuxPoW setup, including Coiledcoin2 (CLC2), was not changed.
