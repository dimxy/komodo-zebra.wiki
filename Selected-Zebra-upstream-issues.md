Here is selected Zebra upstream repo's issues since Aug, 2023 (we forked from it on Aug, 4, 2023)

Query to see the issues:
`is:issue closed:>=2022-08-01 label:C-bug` 


### See current Epic with goals
Epic: Zebra Release Candidate #3096
https://github.com/ZcashFoundation/zebra/issues/3096

### PRs with no issue
fix(mempool): Stop ignoring some transaction broadcasts #6230
https://github.com/ZcashFoundation/zebra/pull/6230



### Closed and fixed bugs since 2022 Aug 01 (when we forked)

Fix "duplicate transparent spend" caused by mempool validation race condition #6132
https://github.com/ZcashFoundation/zebra/issues/6132
Fixed in PR fix(mempool): Re-verify transactions that were verified at a different tip height #6154
Btw this looks similar to the algo in ActivateBestChain() in the komodod codebase 


Zebra returns "error: could not convert the input string to a hash or height" with zcash/lightwalletd #6085
https://github.com/ZcashFoundation/zebra/issues/6085
Seems fixes some concurrency issue when height is passed to getblock

Use error code -1 for incorrect RPC parameters #6054
https://github.com/ZcashFoundation/zebra/issues/6054
This probably is not relevant untilwe merge the getblocktemplate code

Transaction nLockTIme check (CheckFinalTx) against MTP when adding to mempool possible missed #5984
https://github.com/ZcashFoundation/zebra/issues/5984
Already fixed

Unclear implementation of block "timestamp against prev" (time-too-old) consensus rule #5914
https://github.com/ZcashFoundation/zebra/issues/5914
This was actually implemented but refactored

Remove duplicate read::hash() and read::hash_by_height() consensus-critical code #5910
https://github.com/ZcashFoundation/zebra/issues/5910
Consensus refactoring

relay (fRelayTxes) field when parse Message::Version from the remote node should be optional #5713
https://github.com/ZcashFoundation/zebra/issues/5713
already implemented in our code


Fix frequent "synced block height too far ahead of the tip: dropped downloaded block" errors #5420
https://github.com/ZcashFoundation/zebra/issues/5420
We probably have seen such errors too

Use BestChainUtxo rather than AwaitUtxo in the mempool transaction validator
https://github.com/ZcashFoundation/zebra/issues/5386
Do they remove txns from mempool if best chain changes like komodod's CTxMempool::removeForReorg?
Note that zebra always checks mempool transactions inputs only aganist txns in blocks (never for txns in mempool) - this is their TODO 


Make StateService requests into concurrent ReadStateService requests #5102
https://github.com/ZcashFoundation/zebra/issues/5102
This is actually a big refactoring to make writing async
Note: closed and reopened, written that also fixes https://github.com/ZcashFoundation/zebra/issues/4937
Two PRs:
2. change(state): Run AwaitUtxo read requests without shared mutable chain state #5107
1. change(state): Run most StateService read requests without shared mutable chain state #5132

Disable rpc_server_spawn_port_conflict* tests on macOS #5043
https://github.com/ZcashFoundation/zebra/issues/5043
I think I saw this on my mac running cargo test
Not high priority

Run JSON-RPC queries in multiple threads #5012
https://github.com/ZcashFoundation/zebra/issues/5012
Wallet client performance improvement

Tracking: Commit blocks to state using a separate task #4937
https://github.com/ZcashFoundation/zebra/issues/4937
Big performance improvement announced, worth merging
Stated that this is fixed in #5102 however there are more PRs:
change(state): Run most StateService read requests without shared mutable chain state #5132
change(state): Write finalized blocks to the state in a separate thread, to avoid network and RPC hangs #5134
change(state): Move the finalized queue to the StateService #5152
change(state): Write non-finalized blocks to the state in a separate thread, to avoid network and RPC hangs #5257

Send the state tip height in Version messages #4875
https://github.com/ZcashFoundation/zebra/issues/4875
Before zebra sent ht 0 what was not good for dns seeders (not sure this is needed for kmd)


Switch zebrad to a non-blocking tracing logger #4834
https://github.com/ZcashFoundation/zebra/issues/4834
Performance improvement, might be deadlocks when the log buffers fill up.


Revert deserializing state transactions in rayon threads #4831
https://github.com/ZcashFoundation/zebra/issues/4831
We probably wont see this issue until merge PR #4805


Open the database in a blocking tokio thread #4821
https://github.com/ZcashFoundation/zebra/issues/4821
allows to do other tasks, Fixed by PR #5228

Revert note commitment and history trees when forking non-finalized chains #4794
https://github.com/ZcashFoundation/zebra/issues/4794
we do not need it as it's for private txns

Move CPU-heavy proof preparation into the batch cryptography thread #4789
https://github.com/ZcashFoundation/zebra/issues/4789
seems this is for private txns

Mini-Epic: Stop tokio tasks running for a long time and blocking other tasks #4747
https://github.com/ZcashFoundation/zebra/issues/4747
Issue: Zebra can't sync all the way to the tip, because some tokio tasks run for a long time, and block other tasks
I saw similar things but I thought it was related to differences in komodo p2p, but maybe this was the reason

Stop assuming testnet when parsing keys and addresses #4691
https://github.com/ZcashFoundation/zebra/issues/4691
Fixed by #5476

### Closed but not implemented:

sending a Request::Peers request to a zcashd node results in a spurious Response::Peers #5421
https://github.com/ZcashFoundation/zebra/issues/5421
Improves zebra behaviour when addr p2p is pushed by nodes
Reopened

Disable code timers unless a specific zebrad feature is activated
https://github.com/ZcashFoundation/zebra/issues/5253

Avoid an AwaitUtxo race condition when switching to the non-finalized state #5126
https://github.com/ZcashFoundation/zebra/issues/5126

Check for downloaded hashes in a batch #5103
https://github.com/ZcashFoundation/zebra/issues/5103

Scale lookahead limit based on upcoming checkpoint sizes #5101
https://github.com/ZcashFoundation/zebra/issues/5101

Speed up opening the database #4822
https://github.com/ZcashFoundation/zebra/issues/4822

Check address and key lengths when parsing strings #4692
https://github.com/ZcashFoundation/zebra/issues/4692

Zebra falsely estimates that it's close to the tip when the network connection goes down #4649
https://github.com/ZcashFoundation/zebra/issues/4649
I think I saw this but they decided put away it 

Prefer faster peers, but if all peers are slow, still connect to them #4226
https://github.com/ZcashFoundation/zebra/issues/4226

https://github.com/ZcashFoundation/zebra/issues/1904
Some DNS seeders and block explorers don't show Zebra nodes #1904
Not sure if this is resolved


### Still opened bugs:
Fix invalid transparent spends in getblocktemplate RPC responses #6195 
https://github.com/ZcashFoundation/zebra/issues/6195
Apparently coinbase maturity is not checked in mempool due to demanding for high performance but this creates problems for miners 

https://github.com/ZcashFoundation/zebra/issues/5709
Fix repeated block timeouts during initial sync #5709
Declared not a priority issue

https://github.com/ZcashFoundation/zebra/issues/5125
Avoid temporary failures verifying the first non-finalized block #5125
Hah I saw this too and fixed in our codebase
they partially fixed this in PR #5257

### Not marked as bugs but important
Do contextual validation on mempool transactions using the state best tip #5376
https://github.com/ZcashFoundation/zebra/issues/5376
See the PR change(mempool): Contextually validates mempool transactions in best chain #5716



