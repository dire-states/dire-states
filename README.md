Tools and open data for the Filecoin network. Website: [dire-states.github.io](https://dire-states.github.io/)

### sector-spiegel

How long do Filecoin sectors live? sector-spiegel tracks every live sector on mainnet and calibnet,
shows when each miner's sectors expire, and estimates when the network runs out of them if nobody
extends.

- **Site:** [mainnet](https://dire-states.github.io/filecoin-sector-spiegel/?net=mainnet) · [calibnet](https://dire-states.github.io/filecoin-sector-spiegel/)
- **Source:** [filecoin-sector-spiegel](https://github.com/dire-states/filecoin-sector-spiegel)
- **Data:** [mainnet](https://github.com/dire-states/filecoin-sector-spiegel-data-main) · [calibnet](https://github.com/dire-states/filecoin-sector-spiegel-data-calibration). These are snapshots of every miner's live sectors, updated once a day.

### message-mix

What is the Filecoin chain doing? message-mix counts every message on mainnet and calibnet by the
receiving actor type and method (`miner.SubmitWindowedPoSt`, `evm.InvokeContract`, `account.Send`, …)
in hourly buckets, and shows the result as a time series you can browse.

- **Site:** [mainnet](https://dire-states.github.io/filecoin-message-mix/?net=mainnet) · [calibnet](https://dire-states.github.io/filecoin-message-mix/)
- **Source:** [filecoin-message-mix](https://github.com/dire-states/filecoin-message-mix)
- **Data:** [mainnet](https://github.com/dire-states/filecoin-message-mix-data-main) · [calibnet](https://github.com/dire-states/filecoin-message-mix-data-calibration). These are daily and hourly CSV files of message counts per method, updated once a day.

### fil-release

When is locked FIL released? fil-release reads every miner's vesting block rewards and the initial
pledge of each live sector on mainnet and calibnet, and shows when they unlock: per miner, per day,
and for the whole network.

- **Site:** [mainnet](https://dire-states.github.io/filecoin-fil-release/) · [calibnet](https://dire-states.github.io/filecoin-fil-release/?net=calibnet)
- **Source:** [filecoin-fil-release](https://github.com/dire-states/filecoin-fil-release)
- **Data:** [mainnet](https://github.com/dire-states/filecoin-fil-release-data-main) · [calibnet](https://github.com/dire-states/filecoin-fil-release-data-calibration). These are snapshots of every miner's vesting schedule and sector pledge release dates, updated once a day.

### public-mpool

What's waiting to get on chain? public-mpool watches the Filecoin mainnet mempool through public RPC
nodes (Glif, Zondax, dRPC, Ankr) while the page is open. It lists pending messages with their fees,
age and full JSON, charts mempool size and premiums, measures how long messages wait before inclusion,
and shows how each node's mempool differs.

- **Site:** [mainnet](https://dire-states.github.io/filecoin-public-mpool/)
- **Source:** [filecoin-public-mpool](https://github.com/dire-states/filecoin-public-mpool)
- **Data:** none stored. The page polls the nodes from your browser and shows only what happened since you opened it.

### filthy

What is on chain right now? filthy is a chain explorer in one page, loaded on demand from Glif's
public nodes. It lists the latest tipsets, opens their messages with params, return values and events
decoded, and shows any actor's state. Built-in actor state is decoded in the browser down to its
collections, such as a miner's sectors and deadlines, market deals or datacap balances.

- **Site:** [mainnet](https://dire-states.github.io/filthy/#ep=glif-main) · [calibnet](https://dire-states.github.io/filthy/#ep=glif-calib)
- **Source:** [filthy](https://github.com/dire-states/filthy)
- **Data:** none stored. Every view is read from the node when you open it.

### filharmony and filosophy

What does it take to run a Filecoin storage miner? filharmony is a miner split into small
independent daemons: Window PoSt, block production, sealing, and an MCP server and a web UI to drive
them. filosophy is its proving half: one small Rust binary per sealing or PoSt step, built on the
Filecoin proofs library. Together they seal sectors, prove them and produce blocks.

- **Status:** experimental. Built for a private test network, not audited, not for mainnet.
- **Source:** [filharmony](https://github.com/dire-states/filharmony) (start here: layout, build, known issues) · [filosophy](https://github.com/dire-states/filosophy)
