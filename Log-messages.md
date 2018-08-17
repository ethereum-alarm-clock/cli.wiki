When running the TimeNode you may notice a lot of incoming messages (logs) shown in your terminal / dapp. Let's take a look and put more descriptions.

* **INFO [address] Discovered** - this indicates that TimeNode found a transaction that is scheduled withing current or next bucket. _buckets are the period of time/blocks that we used to optimize discoverability (more [here](https://github.com/ethereum-alarm-clock/ethereum-alarm-clock/pull/125))_

* **INFO [address] Claiming: Skipped - Claiming disabled** - this indicates that TimeNode does not have claiming enabled. In order to enabled claiming run the timenode with `--claiming` option.

* **INFO [address] Claiming...** - this indicates that all conditions (_economic conditions + pending transaction + wallet availability_) are met and TimeNode is attempting to claim the transaction

* **INFO [address] CLAIMED.** - this indicates that transaction has been successfully claimed

* **INFO [address] Claiming: Skipped - Other claiming found** - this indicates that there is already pending claim transaction from other node with high chance to succedd, in this case our TimeNode is not going to try to claim and it may end up with failed transaction (with some failing cost)

* **INFO [address] Claiming: Skipped - Account is busy** - this indicates that all Ethereum accounts used by TimeNode waiting for tranasctions to be mined thus we need to wait for theirs availabiliy

* **ERROR [address] Claiming: Transaction already claimed** - this indicates that TimeNode attempted to claim transaction but we lost the "race" and thus our tranasaction failed. _This happens because information about pending transactions is imperfect and is depending on node connectivity, before attempting the claiming TimeNode is checking the txpool, tx status in order to avoid such a situations, still this cannot be guaranteed to have 100% success rate._