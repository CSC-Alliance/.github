![CSC Alliance — Warframe Speed. Engineering for competitive Warframe.](./atlas.svg)

![WS reference architecture. Leaderboards, Arbi and EELOG share WS Core with the connected Item, Relic and Price sites. The run archive, Asset Registry, Relic Data and Price Data supply the underlying records.](./systems.svg)

## WS Reference Architecture

<p align="center">
  <a href="https://wfspeed.run/"><img src="./sites/leaderboards.svg" alt="Leaderboards — Propagate a rule change through a differential dataflow graph and recompute only the affected ranks. Reference stack — Feldera, DBSP, Datalog." /></a>
  <a href="https://arbi.wfspeed.run/"><img src="./sites/arbi.svg" alt="Arbi — Traverse a virtualized meshlet DAG on the GPU and cull hidden terrain before issuing indirect draws. Reference stack — WebGPU, WGSL, Hi-Z." /></a>
  <a href="https://eelog.wfspeed.run/"><img src="./sites/eelog.svg" alt="EELOG Analysis — Align drifting squad clocks with a factor graph, then reconstruct the causal order of each encounter. Reference stack — Wasm SIMD, iSAM2, DAG." /></a>
  <a href="https://item.wfspeed.run/"><img src="./sites/item.svg" alt="Item Search — Fuse multilingual token embeddings with graph reranking to recover an item from a fragment of a name. Reference stack — ColBERTv2, PLAID, RRF." /></a>
  <a href="https://relic.wfspeed.run/"><img src="./sites/relic.svg" alt="Void Relics — Compile squad rewards into a probabilistic circuit and revalue its branches as market quotes move. Reference stack — d-DNNF, Semiring WMC." /></a>
  <a href="https://price.wfspeed.run/"><img src="./sites/price.svg" alt="Price Trends — Infer a continuous price path from irregular quotes and calibrate its uncertainty as liquidity shifts. Reference stack — Neural CDE, Conformal PI." /></a>
</p>

<details>
<summary><strong>Inside the architecture</strong> · How a market tick reaches a relic squad</summary>

A new quote in <strong>Price</strong> updates a latent liquidity state through a neural controlled differential equation. Adaptive conformal prediction turns the estimate into a price interval. <strong>Item</strong> binds that interval to a canonical reward identity, so a localized alias never splits the same asset into separate price histories.

<strong>Relic</strong> compiles squad loadouts into deterministic, decomposable circuits. A quote change invalidates only the affected reward leaves and their ancestors. Weighted model counting then reprices the best selectable drop across the squad without enumerating every reward combination.

</details>

## Public Repositories

<p align="center">
  <a href="https://github.com/AdminRoc/Ws-Web-assets"><img src="./repositories/assets.svg" alt="Asset Registry — Item identities, artwork and drop sources · AdminRoc/Ws-Web-assets" /></a>
  <a href="https://github.com/AdminRoc/Ws-Web-relic-data"><img src="./repositories/relic-data.svg" alt="Relic Data — Reward distributions and vault history · AdminRoc/Ws-Web-relic-data" /></a>
  <a href="https://github.com/AdminRoc/Ws-Web-price-data"><img src="./repositories/price-data.svg" alt="Price Data — Rank-specific orders and indexed price histories · AdminRoc/Ws-Web-price-data" /></a>
  <a href="https://github.com/CSC-Alliance/Ws-Web-dashboard"><img src="./repositories/dashboard.svg" alt="Engineering Dashboard — Releases and engineering milestones · CSC-Alliance/Ws-Web-dashboard" /></a>
</p>
