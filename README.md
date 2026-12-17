# BitcoinOil Explorer

A self-hosted explorer for BitcoinOil mainnet or testnet. BitcoinOil Core provides
blocks, transactions, mempool and public MWEB data. A separately indexed ElectrumX
instance provides transparent address histories, balances and unspent outputs.

- [BitcoinOil Core v25.3.2](https://github.com/escapeneo/bitcoinoil/releases/tag/v25.3.2)
- [Install the explorer and ElectrumX](DEPLOY.md)
- [ElectrumX BitcoinOil patch](electrumx/bitcoinoil.patch)

The block detail page identifies native and AuxPoW blocks and shows the MWEB
balance when the node reports one. The MWEB page follows the public peg boundary.
MWEB addresses cannot be queried for balances or history.

## Post-quantum upgrade

The explorer shows post-quantum P2MR outputs (`OP_2 <32 bytes>`, bech32m addresses
`btco1z…`, 64 characters) as "Post-quantum (P2MR)", serves their address pages, and
truncates the 7,856-byte SLH-DSA signatures in input witnesses. When the node
reports the `pq` deployments, the home and status pages show the current stage and
the blocks left to the next one; the MWEB page notes the pause. ElectrumX indexes
P2MR outputs by script hash without changes. Run the post-quantum release of
BitcoinOil Core v25.4.0 or later before block 164,280 (guard window; PQHeight is
165,000); see [DEPLOY.md](DEPLOY.md).

The initial deployment uses Docker Compose on Linux with an existing local node.
Each network needs its own ElectrumX database. The explorer is read-only and
serves an initial subset of the upstream Esplora and mempool API.

Based on [LitecoinExplorer.org](https://github.com/Tech1k/litecoinexplorer.org)
by Tech1k. The explorer is licensed under [AGPL-3.0](LICENSE). The ElectrumX
container builds the pinned upstream project under its own license.

## Validation

The initial containers were tested in isolation against RPC responses and raw
blocks captured from BitcoinOil Core on testnet. ElectrumX indexed blocks
0–148, through MWEB activation at 110. The explorer agreed with the node on
the hash and MWEB balance of AuxPoW block 148, displayed a peg-out and served
transparent address history from the index. PHP lint and Compose configuration
validation passed. 

The ElectrumX index was later synced on mainnet through block 157807. In 187 sampled
blocks, including those around 155000 and 157500, the block hashes and 323 transaction
positions matched the node. The history of 302 output scripts and the balances of
63 of them (including HogEx scripts) matched too. The explorer was not part of this run.

The P2MR support was tested on a regtest chain of the post-quantum release candidate
(`-pqheight=110 -pqphaseadelay=5 -pqecoffdelay=10`) through all three stages: PQ
transactions, P2MR coinbases, address pages, ElectrumX balances and histories of P2MR
scripts, and a reorg across the stage boundaries. Full blocks of PQ spends were not
tested.
