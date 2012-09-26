The Routing Tables
==================

Each node is provided with a *Routing Table*, which is essentially a
mapping from node addresses to a set of routes. Each set has a fixed size
(defined by a constant). Routes contain the address of the *next-hop* and
the number of hops required to reach the destination.

As the topology of a WSN changes in time, a route could be no longer valid
after a while. That's why routes are equipped with a *freshness* flag.

  - New routes are marked as **fresh**;
  - After a time `T_season` they become **seasoned**;
  - After a time `T_dead` they are removed from the  Routing Table

Operation Ids
=============

The system supports multiple transmission operations. For instance a node
*A* could be trying to transmit a message to a recipient node *B*, while,
simultaneously, it could try to build a route to the node *C* on behalf of
a fourth node *D*.

Because of this, each operation is flagged *operation identifier*
(henceforth **opid**), which uniquely identifies the operation within the
node. Of course the same **opid** could be used by different nodes of the
network, so the couple **opid** + **node-id** identifies uniquely the
operation in the network.

The protocol
============

As required, the system uses a flooding-based [protocol][prot], which
allows node to collect multiple routes for every known node.

The messages belonging to a certain transmission, both the ones needed for
the path descovery and the ones needed for the transmission of the actual
payload, are characterized by the **opid** and the **node id** of the
original sender.

[prot]: ./wiki/Protocol_and_Algorithms

Behind the protocol
===================

Sending a message
-----------------

 1. A node *S*, willing to send a message to *D* checks its routing table
    for a *next hop*;

 2. The Routing Table could yield a **fresh** route, in which case the
    message is sent immediately. If no **fresh** route is available the
    communication is freezed, a *path construction* phase is achieved (see
    next subsection) and the operation is enqueued as subscriber for the
    required route.

 3. When the *path construction* phase yields a route, all the (possibly
    many) operations waiting for it are re-enabled and can be completed.

Cooperating for path construction
---------------------------------

A *path construction* phase could be started both by a local send
operation or by the request of a neighbor.

In case of remote request, if the recipient of the transmission is the
node itself, a [path build message][prot] is sent back. Otherwise, both
for local and remote requests, the algorithm consists in the following
steps:

 1. The Routing Table is queried for the target node;

 2. The Routing Table could have yielded a **fresh** or a **seasoned**
    route, or no route at all. In the first case the operation is
    concluded, otherwise an [exploration message][prot] is emitted and a
    *timer* is enabled;

 3. At this point two things could happen: either a *path construction
    message* is received, or the *timer* expires. In both cases the
    operation is concluded, in the first successfully, in the second
    unsuccessfully.

The conclusion of a *path construction operation* depends on the specific
case.

 - In case of failure, the operation is just aborted and all contingent
   ones are notified of the failure. A sending operation notified of
   failure can retry up to a fixed number of times.

 - In case of success, the required route is entered in the Routing Table,
   hence all waiting operations are unlocked and can be completed. Also,
   if the *path construction* operation is remote, the node asking for the
   path is notified with a *path build message*.

