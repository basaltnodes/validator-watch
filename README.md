# validator-watch

Prometheus rules and Alertmanager routing for CometBFT validator fleets.
Tuned for signal, not noise: every alert has a runbook link and an
`for:` window long enough to survive one missed scrape.

## Rules

| alert | expr | for |
|---|---|---|
| `VotingPowerDrop` | `delta(cometbft_validator_voting_power[10m]) < 0` | 5m |
| `MissedBlocksBurst` | `increase(cometbft_consensus_missed_blocks_total[5m]) > 10` | 2m |
| `PeerCountLow` | `cometbft_p2p_peers < 8` | 10m |
| `BlockHeightStalled` | `delta(cometbft_consensus_height[2m]) == 0` | 3m |
| `SentryDown` | `up{job="sentry"} == 0` | 2m |

`MissedBlocksBurst` and `VotingPowerDrop` page. The rest go to a nightly digest
channel unless the chain is in an active upgrade window.

## Scrape config

Relabel rules live in tendermint-watchlists `labels.yaml`. Targets are
generated, never hand-edited.

## Tuning notes

`for: 2m` on missed blocks fired during every upgrade restart, so it is
scoped to chains with `upgrade_window=false`. Clock drift pages before peer
count because drift breaks consensus silently.
