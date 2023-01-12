### Flow how remote transactions are relayed to zebra node and placed into its mempool

* When a new tx is relayed by a peer it is advertised with a 'inv' message which comes to a zebra node.
* The zebra node processes the Message::Inv in either Handler::process_message() or Handler::handle_message_as_request depending on which one from two futures completes first. (It looks like when komodod relays a newly sent tx, it normally comes to handle_message_as_request() first - for Either::Left pattern)
* When this is the handle_message_as_request() then Request::AdvertiseTransactionIds is created in this func and svc (inbound_service) is called in drive_peer_request().
* The Request::AdvertiseTransactionIds is processed in Inbound::call (It seems name 'AdvertiseTransactionIds' used here is misleading because there exists a different path with the same AdvertiseTransactionIds name for real advertising - see below). Here a mempool::Request::Queue request is called for this txid (note that on startup the mempool may be in ActiveState::Disabled state and the Queue request is not processed).
* If the mempool is in Enabled state the txid is checked for dups in should_download_or_verify() and then a future is created to download this tx in tx_downloads.download_if_needed_and_verify().  
* when the tx is received it is added to the mempool by tx::Request::Mempool request.

If a txid from 'inv' was not downloaded inside handle_message_as_request() (because the mempool was in Disabled state) then it will be received later by crawler which periodically initiates 'inv' requests to remote peers and then all remote peer mempool txns will be received:
* crawl_transactions() runs in a loop, in which Request::MempoolTransactionIds requests to peer_set are created
* a selected peer object from peer_set in handle_client_request() processes Request::MempoolTransactionIds and sends Message::Mempool ("mempool") p2p message to a remote peer
* received txids from the Response::TransactionIds responses are passed to handle_response() function where queue_transactions() is called for each txid, which calls mempool::Request::Queue that works as above starting transaction downloads.

* Unclear what happens in: process_message() (for Either::Right pattern) is called and Message::Inv is processed for Handler::MempoolTransactionIds handler id and where Response::TransactionIds is created 

### How txid advertising works:
* A list of tx_downloads futures in the mempool's ActiveState::Enabled struct is periodically polled and when one is ready (a tx is received) then the transaction_sender.send() channel part is called to notify mempool_transaction_receiver (receiver) channel part which is running in a loop in gossip_mempool_transaction_id()
* when receiver.changed() it creates a zn::Request::AdvertiseTransactionIds request to broadcast txid over peers and passed to the broadcast_network (the peer_set wrapped as Timeout)
* The Request::AdvertiseTransactionIds request is processed in PeerSet<>::call and sent with route_broadcast() to peer objects
* Per object's Peer::handle_client_request() processes that Request::AdvertiseTransactionIds and sends 'Message::Inv' with txid to a remote peer

### Q & A
When I started a zebra node, it connects to a komodod peer and I sent a new tx on the komodod node but it does not appear at once in the zebra mempool. Why? This is because zebra mempool may be in ActiveState::Disabled and 'inv' relayed messages are not processed yet. But in a few minutes crawler would request mempool state from remote nodes and the local mempool is filled in. But if a zebra node already runs some time after start it gets a tx into mempool at the same moment when the tx is sent on a remote node.
