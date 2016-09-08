Welcome to the Nhibernate.ThreadSafeAdoNetWithDistributedTransactionFactory wiki!

DTC + Nhibernate.

There is transactionScope and a set of transactions (in the database, transaction send to msmq). 
Nhibernate session receives a request for Commit.
Sometimes, the commit operation can be executed for a long time, so long that transactionScope starts to roll back all attached transactions, because of timeout to perform the operation has expired.
It informs about this attached transactions, causing them to rollback method. Often it expires in another thread.
Hibernet receives this noticies and begin to carry out their activities to rollback the transaction.And it doing this in another threat.
The result is two streams that works with one "no threat safety" resourse (one of them still working with the Commit, the second - the handler of TransactionCompleted events. 
And because of threats"no threate safety" there is an opportunity of collisions, including on the level of access to the collections (one thread runs through the collection, the other then it modifies).
And there is a chance (which in the abstract
is possible but in reallity is hard to make it in synthetic conditions) (but we have reproduced it playing with ResetEvent and operating time of commit and timeout transactionScope) that the background thread receive exception and drop the process.

NHibernate settings:

`<property name="transaction.factory_class">NHibernate.ThreadSafeAdoNetWithDistributedTransactionFactory, NHibernate.ThreadSafeAdoNetDistributedTransactionFactory</property>`


nuget package: NHibernate.ThreadSafeAdoNetWithDistributedTransactionFactory