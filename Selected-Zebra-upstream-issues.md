Here is selected Zebra upstream repo's issues since Aug, 1, 2023 (we forked from it on Aug, 4, 2023)<br>
State on: Mar, 21, 2023 (and some added after this date)<br>

Sample query to filter the issues:
`is:issue closed:>=2022-08-01 label:C-bug` 

### See current Epic with the release goals
[Epic: Zebra Release Candidate #3096](https://github.com/ZcashFoundation/zebra/issues/3096)<br>
[Epic: Improvements from Zebra Audit #6277](https://github.com/ZcashFoundation/zebra/issues/6277)<br>

### Closed and fixed bugs since 2022 Aug 01 (when we forked)

[Fix "duplicate transparent spend" caused by mempool validation race condition #6132](https://github.com/ZcashFoundation/zebra/issues/6132)<br>
Fixed in PR fix(mempool): Re-verify transactions that were verified at a different tip height [#6154](https://github.com/ZcashFoundation/zebra/pull/6154) - but it is stated that for readability this PR was split further into PR #6155.<br>
Btw this looks similar to the algo in ActivateBestChain() in the komodod codebase<br>

[Zebra returns "error: could not convert the input string to a hash or height" with zcash/lightwalletd #6085](https://github.com/ZcashFoundation/zebra/issues/6085)<br>
Seems fixes some concurrency issue when height is passed to getblock<br>

[Use error code -1 for incorrect RPC parameters #6054](https://github.com/ZcashFoundation/zebra/issues/6054)<br>
This issue probably is not relevant until we merge the getblocktemplate code<br>

[Transaction nLockTIme check (CheckFinalTx) against MTP when adding to mempool possible missed #5984](https://github.com/ZcashFoundation/zebra/issues/5984)<br>
Already fixed<br>

[Unclear implementation of block "timestamp against prev" (time-too-old) consensus rule #5914](https://github.com/ZcashFoundation/zebra/issues/5914)<br>
This was actually implemented in our code but seems they refactored this<br>

[Remove duplicate read::hash() and read::hash_by_height() consensus-critical code #5910](https://github.com/ZcashFoundation/zebra/issues/5910)<br>
Consensus refactoring<br>

[relay (fRelayTxes) field when parse Message::Version from the remote node should be optional #5713](https://github.com/ZcashFoundation/zebra/issues/5713)<br>
already implemented in our code<br>

[Fix frequent "synced block height too far ahead of the tip: dropped downloaded block" errors #5420](https://github.com/ZcashFoundation/zebra/issues/5420)<br>
We probably have seen such errors too<br>

[Use BestChainUtxo rather than AwaitUtxo in the mempool transaction validator](https://github.com/ZcashFoundation/zebra/issues/5386)<br>
Looks like a bug important to fix<br>
Do they remove txns from mempool if best chain changes like komodod's CTxMempool::removeForReorg?<br>
Note that zebra always checks mempool transactions inputs only aganist txns in blocks (never for txns in mempool) - this is their TODO <br>

[Make StateService requests into concurrent ReadStateService requests #5102](https://github.com/ZcashFoundation/zebra/issues/5102)<br>
This is actually a big refactoring to make writing async<br>
Note: closed and reopened, it is stated that also fixes https://github.com/ZcashFoundation/zebra/issues/4937<br>
Two PRs:<br>
* change(state): Run AwaitUtxo read requests without shared mutable chain state [#5107](https://github.com/ZcashFoundation/zebra/pull/5107). (Note: As a useful side-effect, this makes all StateService read requests concurrent.)<br>
* change(state): Run most StateService read requests without shared mutable chain state [#5132](https://github.com/ZcashFoundation/zebra/pull/5132)<br>
See a picture with new arch https://docs.google.com/drawings/d/1FXpAUlenDAjl8nkftrypdAPsj0jr-Ut9gZlSP57nuyc/edit

[Disable rpc_server_spawn_port_conflict* tests on macOS #5043](https://github.com/ZcashFoundation/zebra/issues/5043)<br>
I think I saw this on my mac running cargo test<br>
Not high priority<br>

[Run JSON-RPC queries in multiple threads #5012](https://github.com/ZcashFoundation/zebra/issues/5012)<br>
Wallet client performance improvement<br>

[Tracking: Commit blocks to state using a separate task #4937](https://github.com/ZcashFoundation/zebra/issues/4937)<br>
Big performance improvement announced, worth merging<br>Quote: "Zebra takes 10-15 minutes to commit some blocks to the state while checkpointing... This is unacceptable performance"<br> 
Stated that this issue is fixed in [#5102](https://github.com/ZcashFoundation/zebra/issues/5102) however there are more PRs:<br>
change(state): Run most StateService read requests without shared mutable chain state [#5132](https://github.com/ZcashFoundation/zebra/pull/5132)<br>
change(state): Write finalized blocks to the state in a separate thread, to avoid network and RPC hangs [#5134](https://github.com/ZcashFoundation/zebra/pull/5134)<br>
change(state): Move the finalized queue to the StateService [#5152](https://github.com/ZcashFoundation/zebra/pull/5152)<br>
change(state): Write non-finalized blocks to the state in a separate thread, to avoid network and RPC hangs [#5257](https://github.com/ZcashFoundation/zebra/pull/5257)<br>

[Send the state tip height in Version messages #4875](https://github.com/ZcashFoundation/zebra/issues/4875)<br>
Before zebra sent ht 0 what was not good for dns seeders (not sure this is needed for kmd)<br>

[Switch zebrad to a non-blocking tracing logger #4834](https://github.com/ZcashFoundation/zebra/issues/4834)<br> 
Performance improvement, might be deadlocks when the log buffers fill up.<br>

[Revert deserializing state transactions in rayon threads #4831](https://github.com/ZcashFoundation/zebra/issues/4831)<br>
We probably wont see this issue until merge PR [#4805](https://github.com/ZcashFoundation/zebra/pull/4805)<br>

[Open the database in a blocking tokio thread #4821](https://github.com/ZcashFoundation/zebra/issues/4821)<br>
allows to do other tasks, Fixed by PR [#5228](https://github.com/ZcashFoundation/zebra/pull/5228)<br>

[Revert note commitment and history trees when forking non-finalized chains #4794](https://github.com/ZcashFoundation/zebra/issues/4794)<br>
we do not need it as it's for private txns<br>

[Move CPU-heavy proof preparation into the batch cryptography thread #4789](https://github.com/ZcashFoundation/zebra/issues/4789)<br>
seems this is for private txns<br>

[Mini-Epic: Stop tokio tasks running for a long time and blocking other tasks #4747](https://github.com/ZcashFoundation/zebra/issues/4747)<br>
Issue: Zebra can't sync all the way to the tip, because some tokio tasks run for a long time, and block other tasks<br>
I saw similar things but I thought it was related to differences in komodo p2p, but maybe this was the reason<br>

[Stop assuming testnet when parsing keys and addresses #4691](https://github.com/ZcashFoundation/zebra/issues/4691)<br>
Fixed by [#5476](https://github.com/ZcashFoundation/zebra/pull/5476)<br>

[Make sync, inbound, and block verifier check if a block hash is in any chain or any queue #862](https://github.com/ZcashFoundation/zebra/issues/862)
This bug was created 2,5 years ago, closed on Sept 2022, but reopened and fixed. So seems important. It actually does optimisation to prevent the block downloader from downloading blocks that are already in any chain (before it only the best chain was checked). Fixed in PR [#6335](https://github.com/ZcashFoundation/zebra/pull/6335). See also closed follow-up PR [#6397](https://github.com/ZcashFoundation/zebra/pull/6397)

### Begin adding bugs closed after 21 Mar 2023

[NCC-E005955-XVE zebra-chain: Inconsistent error management in Add and Sub for Height #6279](https://github.com/ZcashFoundation/zebra/issues/6279)<br>
Refactored the Height object after the Audit

[change(state): Stop re-downloading blocks that are in non-finalized side chains #6335](https://github.com/ZcashFoundation/zebra/pull/6335)<br>
Note: interesting but marked as optional task in zebra audit [Epic: Improvements from Zebra Audit](https://github.com/ZcashFoundation/zebra/issues/6277)

[can_fork_chain_at() should ignore blocks below the finalized tip #6388](https://github.com/ZcashFoundation/zebra/issues/6388)

[NCC-E005955-7DU zebra-network: Fragile State Transition During Address Book Update #6672](https://github.com/ZcashFoundation/zebra/issues/6672)


[Stop using private IP addresses by default #3117](https://github.com/ZcashFoundation/zebra/issues/3117)
...

### Closed but not implemented bugs (with reasons like not high priority etc):

[sending a Request::Peers request to a zcashd node results in a spurious Response::Peers #5421](https://github.com/ZcashFoundation/zebra/issues/5421)<br>
Improves zebra behaviour when addr p2p is pushed by nodes<br>
Reopened<br>

[Disable code timers unless a specific zebrad feature is activated](https://github.com/ZcashFoundation/zebra/issues/5253)<br>

[Avoid an AwaitUtxo race condition when switching to the non-finalized state #5126](https://github.com/ZcashFoundation/zebra/issues/5126)<br>

[Check for downloaded hashes in a batch #5103](https://github.com/ZcashFoundation/zebra/issues/5103)<br>

[Scale lookahead limit based on upcoming checkpoint sizes #5101](https://github.com/ZcashFoundation/zebra/issues/5101)<br>

[Speed up opening the database #4822](https://github.com/ZcashFoundation/zebra/issues/4822)<br>

[Check address and key lengths when parsing strings #4692](https://github.com/ZcashFoundation/zebra/issues/4692)<br>

[Zebra falsely estimates that it's close to the tip when the network connection goes down #4649](https://github.com/ZcashFoundation/zebra/issues/4649)<br>
I think I have seen this bug; they decided put it away<br>

[Prefer faster peers, but if all peers are slow, still connect to them #4226](https://github.com/ZcashFoundation/zebra/issues/4226)<br>

[Some DNS seeders and block explorers don't show Zebra nodes #1904](https://github.com/ZcashFoundation/zebra/issues/1904)<br>
Not sure if this is resolved<br>

[change(state): Stop re-downloading blocks that are in state queues #6397](https://github.com/ZcashFoundation/zebra/pull/6397)<br>
This is a PR, seems closed because of bad implementation, see also prev PR [6335](https://github.com/ZcashFoundation/zebra/pull/6335) 

[Return peer metadata from connect_isolated functions #4678](https://github.com/ZcashFoundation/zebra/issues/4678)<br>
Note: fixes remote_version use to properly verify remote peer min ver


### Still opened bugs:
TODO: check maybe some are already closed<br>

[Fix invalid transparent spends in getblocktemplate RPC responses #6195](https://github.com/ZcashFoundation/zebra/issues/6195)<br>
Apparently coinbase maturity is not checked in mempool due to demanding for high performance but this creates problems for miners<br>

[Fix repeated block timeouts during initial sync #5709](https://github.com/ZcashFoundation/zebra/issues/5709)<br>
Declared not a priority issue<br>

[Avoid temporary failures verifying the first non-finalized block #5125](https://github.com/ZcashFoundation/zebra/issues/5125)<br>
Hah, I saw this too and fixed in our codebase (check!)<br>
they partially fixed this in PR [#5257](https://github.com/ZcashFoundation/zebra/pull/5257)<br>

[Zebra should support separate local bind and external advertise addresses #1890](https://github.com/ZcashFoundation/zebra/issues/1890)
This is about adding 'external address' param, like in komodo. Note that zebra, like komodo, also can learn its external address [Zebra should auto-discover its own external IP address #1893](https://github.com/ZcashFoundation/zebra/issues/1893), apparently from the connected node

### Issues not marked as bugs but important or interesting

[Do contextual validation on mempool transactions using the state best tip #5376](https://github.com/ZcashFoundation/zebra/issues/5376)<br>
See the PR change(mempool): Contextually validates mempool transactions in best chain [#5716](https://github.com/ZcashFoundation/zebra/pull/5716)<br>

[Implement transparent P2PKH mining address support #5719](https://github.com/ZcashFoundation/zebra/issues/5719)<br>
Extends coinbase address

[Epic: Support for RPC calls used by mining pools #5234](https://github.com/ZcashFoundation/zebra/issues/5234) (closed)<br>
getblocktemplate, submitblock RPC calls and more


### Interesting PRs with no issue

[change(mempool): Re-verify mempool transactions after a chain fork, rather than re-downloading them all #5841](https://github.com/ZcashFoundation/zebra/issues/6173)<br>
Still open. Continuing mempool fixing

[fix(mempool): Stop ignoring some transaction broadcasts #6230](https://github.com/ZcashFoundation/zebra/pull/6230)<br>
Improves syncing

[Implement the getpeerinfo RPC #5723](https://github.com/ZcashFoundation/zebra/issues/5723) [PR 5951](https://github.com/ZcashFoundation/zebra/pull/5951)<br>
Update my trivial implementation

[fix(mempool): Process chain tip actions that occur during poll_ready() execution before returning #6155](https://github.com/ZcashFoundation/zebra/pull/6155)<br>
Improves tip action processing (Tip::reset) in mempool: re-verifies if tip reset. Seems worth pulling. I believe it also improves PR [#5841](https://github.com/ZcashFoundation/zebra/pull/5841)<br>

[change(mempool): Re-verify mempool transactions after a chain fork, rather than re-downloading them all #5841](https://github.com/ZcashFoundation/zebra/pull/5841)<br>
See also PR [#6155](https://github.com/ZcashFoundation/zebra/pull/6155)


...<br>



