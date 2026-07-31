![Inferra](assets/banner.png)

# Inferra x Chainlink CRE

**The price of a GPU hour, aggregated from live rental markets, validated by a Chainlink DON and
written natively to Solana.**

No oracle network carries a GPU-hour price feed. Compute is rented across a fragmented set of
marketplaces, each with its own order book, and nothing reduces them to a value a contract can price
against. Inferra Index is that value, and Chainlink CRE is how it reaches the chain without our key
in the write path.

Board: **https://index.inferra.trade**

## Repositories

| | |
|---|---|
| **this repository** | How it works: pipeline, code walkthrough, on-chain addresses, trust caveats. Start here. |
| [inferra-gpu-index-workflow](https://github.com/INFERRA-TRADE/inferra-gpu-index-workflow) | The source: the CRE workflow, its config, the Anchor receiver program the DON writes into, and the integration tests. |

## Status

Live on Solana devnet. The DON delivers signed reports on a 5 minute cron into 14 per-model feed
accounts. Mainnet cutover is a chain selector, an RPC and a program deploy, not a rewrite. Two trust
caveats remain and are stated in full at the bottom.

## Pipeline

```
live GPU rental markets (vast.ai, RunPod, our own settled volume)
        |
        v
index construction, off chain
   per source:     MAD trim -> liquid band p20-p60 -> median
   across sources: weighted median, our own volume capped at 20%
   then:           EMA smoothing, sanity band, jump breaker
        |
        v
GET /api/index    Bearer gated, one frozen snapshot per wall-clock bucket so every DON node
        |         fetching around the cron tick receives identical bytes
        v
Chainlink CRE workflow
   consensus over the snapshot
   each node independently queries vast.ai; the median across nodes is an anchor that does
     not depend on our endpoint
   two-tier deviation gate
   Borsh encode -> runtime.report -> SolanaClient.writeReport
        |
        v
Chainlink keystone forwarder    verifies DON signatures on chain, CPIs into the program
        |
        v
inferra_index (Anchor)    one Feed account per model {index_id, px, ts, block_ts}
        |
        v
consumers    the perpetual marks via a permissionless sync_mark; the escrow reads the feed
             inside create_order and prices the order on chain; third parties read directly
```

## The workflow, in code

Each node fetches the snapshot and the nodes agree on it byte for byte:

```ts
const snapshot = httpClient
  .sendRequest(runtime, fetchIndex, consensusIdenticalAggregation<IndexSnapshot>())(config, token)
  .result()
```

Separately, every node queries vast.ai itself. Offer books differ node to node second to second, so
these fields are aggregated by median across nodes rather than by identity. This is the leg that
keeps the deviation check from depending on our own endpoint:

```ts
const vastAnchorAggregation = () =>
  ConsensusAggregationByFields<VastAnchor>({
    A5000: median<number>, A100: median<number>, H100: median<number>, /* ... 14 models */
  })
```

The anchor uses the same estimator as the index: MAD trim, then the median of the p20-p60 liquid
band. Comparing a band median against a plain median measures the difference between two formulas,
not a disagreement about price.

The gate then checks two different things, because the published value is EMA smoothed with a 4 hour
half life and is expected to trail after a real move. Checking the smoothed value at the tight
threshold makes the smoothing itself read as disagreement and takes a model off chain for as long as
the EMA needs to catch up:

```ts
const raw = m.raw && m.raw > 0 ? m.raw : m.px
const dev = Math.abs(raw / 1e6 / a - 1)
if (dev > config.maxCrossDeviation) {          // 15%, input sanity, the manipulation check
  return { ...m, px: 0, halt: true }           // px === 0 is the HALT sentinel
}
const drift = Math.abs(m.px / 1e6 / a - 1)
if (config.maxPublishedDeviation > 0 && drift > config.maxPublishedDeviation) {
  return { ...m, px: 0, halt: true }           // 30%, catches a value that fell far behind
}
```

The batch is then encoded, signed and written:

```ts
const forwarderReport = encodeForwarderReport({
  accountHash: calculateAccountsHash(accounts),
  payload: encodeIndexPayload(chunk, snapshot.ts),
})
const reportResponse = runtime.report(prepareSolanaReportRequest(forwarderReport)).result()
const reply = solanaClient.writeReport(runtime, {
  receiver: receiverHex,
  remainingAccounts: solanaAccountMetasToJson(accounts),
  computeConfig: { computeLimit: 300_000 },
  report: reportResponse,
}).result()
```

## How the receiver authenticates the DON

`on_report` accepts a write only when the keystone forwarder is the top level program of the
transaction. The forwarder passes `forwarderAuthority` as a non-signer, so there is no signature to
verify; authentication goes through the instructions sysvar:

```rust
pub fn on_report<'info>(
    ctx: Context<'_, '_, 'info, 'info, OnReport<'info>>,
    _metadata: Vec<u8>,
    payload: Vec<u8>,
) -> Result<()> {
    let cfg = &ctx.accounts.config;
    require!(cfg.forwarder_authority != Pubkey::default(), IndexError::ForwarderUnset);
    let cur = ix_sysvar::load_current_index_checked(&ctx.accounts.instructions)?;
    let top = ix_sysvar::load_instruction_at_checked(cur as usize, &ctx.accounts.instructions)?;
    require_keys_eq!(top.program_id, cfg.forwarder_authority, IndexError::NotForwarder);
    ingest(&payload, ctx.remaining_accounts, top.program_id)
}
```

A direct call has itself as the top level program and is rejected. The account layout the forwarder
passes was established from on-chain errors 3007, 3010 and 3012, because it does not match the
documented one: the forwarder does not strip its own accounts before the CPI.

Freeze semantics run through the whole path. `px == 0` is a HALT sentinel, not a price: the entry is
skipped and the feed keeps its last good value, and consumers gate on staleness, so a dead feed stops
trading rather than trading a stale number.

## Verifying it

Reads are free and permissionless.

| | |
|---|---|
| `inferra_index` | `2bCR8fciYe6M4xogru1kNQb6fC4zdn9moUXEXdNxciNX` |
| Config PDA | `3Wqx3NZimFviTbh2Tc1Kabd9pobaiQYWxjtVYiwkcLKn` |
| Keystone forwarder, pinned in Config | `CXsKEJcs25TQEYU2e5jZ8QTPE3ffMLZhH6BWHrdcCCB5` |
| Feed PDA, H100 | `7QhvJpzt6vHFoNsFVFH4kXeXPmEhnoL6QCbPaDVd91sq` |

Feed accounts are deterministic PDAs of `["feed", index_id]`, so all 14 can be derived rather than
trusted. Account layout: 8 byte discriminator, `index_id [u8;16]`, `px u64` (USD per GPU hour, 1e6
scale), `ts u64`, `block_ts i64`, `bump u8`.

To confirm a write came from the DON, take any recent transaction touching a Feed account and check
that the fee payer is the DON transmitter and that the forwarder program is the top level
instruction.

## Notes from running it

Two findings that may be useful to anyone else writing to Solana from CRE.

**Every report costs rent, not only a fee.** The forwarder's `Report` instruction transfers
1,398,960 lamports per report into a fresh execution-state account that is not reused or closed. The
5,000 lamport fee is 0.4% of the real cost, so `burn = runs/day x reports/run x 0.0014 SOL` and the
report count is the only significant lever.

**Reports per run is bounded by transaction size, not payload size.** On a real delivery, 556 of
1078 bytes are forwarder instruction data, essentially the DON signatures, and each model adds a
32 byte account key. Compressing the payload from 32 to 6 bytes per model buys 5 models a report
instead of 3, not 14.

**A confirmation timeout is not a delivery failure.** The write capability returns
`failed getting transaction status ... context deadline exceeded` for transactions that landed.
Chunks are independent, so one such error does not cancel the rest of the run.

## Trust caveats

The forwarder write path does not include our key: `on_report` takes writes from the pinned
forwarder program and nothing else. Two things qualify that.

`dev_push_enabled` is still `true` on the deployed Config, leaving an owner-gated `dev_push`
instruction used during bring-up. Until `disable_dev_push` is called, the program as a whole is not
keyless even though the DON path is.

The program is upgradeable and the upgrade authority is a single key, not a multisig. No claim about
the write path is stronger than that key: `disable_dev_push` is one way at the instruction level, but
an upgrade could restore a write path. A mainnet deployment needs a multisig authority or an
immutable program, and until then "nobody but the DON can write" describes the current program
rather than the deployment.

Separately, the index methodology is ours. The DON attests transport and consensus, not methodology.
Independent publishers computing the same index is the remaining gap.

## License

MIT.
