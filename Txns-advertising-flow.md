### Flow how transactions come to zebra node put int mempool and relayed (advertised) to peers

* When a new tx is relayed by a peer it is advertised with a 'inv' message which comes to a zebra node.
* The zebra node processes the Message::Inv in either Handler::process_message() or Handler::handle_message_as_request depending on which one from two futures completes first. (It looks like when komodod relays a newly sent tx, it normally comes to handle_message_as_request() first - for Either::Left pattern)
* When this is the handle_message_as_request() then Request::AdvertiseTransactionIds is created in this func and svc (inbound_service) is called in drive_peer_request().
* The Request::AdvertiseTransactionIds is processed in Inbound::call. Here mempool::Request::Queue request is called for this txid (note that on startup the mempool may be in ActiveState::Disabled state and the Queue request is not processed).
* If the mempool is in Enabled state the txid is checked for dups in should_download_or_verify() and then a future is created to download this tx in download_if_needed_and_verify.  
* when the tx is received it is added to the mempool by tx::Request::Mempool.

If a txid was not downloaded in handle_message_as_request (if the mempool was in Disabled state) then it will be received later by another 'Message::Inv' and all remote peer mempool txns will be received:
* process_message (for Either::Right pattern) is called and Message::Inv is processed for Handler::MempoolTransactionIds handler id and where Response::TransactionIds is created 

### How txid advertising works:
* A list of tx_downloads futures in mempool is periodically polled and when one is ready (the tx is received) transaction_sender.send() is called to notify mempool_transaction_receiver (receiver) channel part which is running in gossip_mempool_transaction_id()
* when receiver.changed() it creates a zn::Request::AdvertiseTransactionIds request to broadcast over peers and passed to the broadcast_network (the peer_set wrapped as Timeout)
* The Request::AdvertiseTransactionIds request is processed in PeerSet<>::call and send with route_broadcast() to peers

### Q & A
When I started a zebra node and it is connected to a komodod and I sent a new tx on the komodod node but it does not appear at once in the zebra mempool. Why? This is because zebra mempool may be in ActiveState::Disabled
