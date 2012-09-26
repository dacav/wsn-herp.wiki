Operation identifiers are managed through a pool-like system, which allows
identifiers to be assigned to new operations and subsequently released
when the operation is terminated.

The identifiers pool is wrapped by a mechanism called **operation table**
which associates the operation (and its identifier) to a type-parametrized
record, which allows operations to carry around a *context* despite the
crazy standard library of *TinyOS*.

Functioning
-----------

[As explained][over], operation ids (henceforth **opid**s) identify uniquely
a local operation, but remote operation are ambiguous since different
nodes may choose the same **opid** for different operations. Because of
this, the **operation table** works as follows:

  - Each record is associated with an internal **opid** (`int_opid`), an
    *external* **opid** (`ext_opid`) and an address for the *operation
    owner* (`owner`);

  - Local operations have `owner` assigned to the local address and
    `int_opid == ext_opid`

  - Remote operations of a node `A` have `owner == A`, `ext_opid` as the
    internal **opid** used by `A` for that operation, and `int_opid`
    assigned to a local operation id.

The **operation table** can fetch the same record by doing a lookup both
on the `int_opid` and on the `ext_opid` + `owner` pair, thereby:

  - If we know the internal **opid** we can fetch the record directly

  - If we receive a message from the network, since the message carries
    the **opid** and the node-id of the sender (see
    [Protocols-and-Algorithms][prot]), we can fetch the correct record
    regardless of who's the actual sender.

[over]: ./Overview
[prot]: ./Protocol-and-Algorithms
