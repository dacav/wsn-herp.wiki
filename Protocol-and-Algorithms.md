The Protocol
============

The protocol is pretty simple: all messages are structured according to a
data type named `herp_msg_t`, which is placed as payload for a `message_t`
structure:

    typedef nx_struct {
        header_t header;     /**< Header of the message */

        nx_union {
            nx_struct {
                nx_am_addr_t prev;      /**< Previous node */
                nx_uint16_t hop_count;  /**< Incremental with hops; */
            } path;
            nx_uint8_t user_payload[0]; /**< Transmission payload */
        } data;

    } herp_msg_t;

`herp_msg_t` has in turn its header, corresponding to the `header_t` data
type:

    typedef nx_struct {

        /** Operation metadata */
        nx_struct {
            nx_uint8_t type;    /**< Type of operation */
            nx_uint8_t id;      /**< Identifier of the operation */
        } op;

        nx_am_addr_t from;      /**< Source node */
        nx_am_addr_t to;        /**< Destination node */

    } header_t;

Information in header
---------------------

The `message_t` data type already has a sender/receiver information which
is dedicated to single-hop transmissions. The `from` and `to`
fields in the header are instead dedicated to the multi-hop transmission:
the `from` field contains the node-id of the original sender, the `to`
field contains the node-id of the final destination of the message.

The `op.id` field corresponds with an [operation identifier][opid]
which, combined with the `from` field, constitutes a network-wise unique
identifier for the running transmission.

The `op.type` field determines the type of message. There can be three
kind of messages:

  1. Messages with `op.type == PATH_EXPLORE`, `from == S` and `to == D`
     are originally sent when a source node `S` is searching for a
     destination node `D`.

  2. When the node `D` receives from a node `A` a message having
     `op.type == PATH_EXPLORE` and `to == D`, it sends back a message
     having `op.type == PATH_BUILD`.

  3. Messages with `op.type == USER_DATA` carry the user payload along
     a built route.

Message propagation is explained in detail later in this document. In a
nutshell the network is flooded with `PATH_EXPLORE` messages from the
source, while `PATH_BUILD` messages are back-propagated from the
destination to the source.

[opid]: ./Operation-Identifiers

The whole message
-----------------

Besides the header, a `herp_msg_t` data type also contains a `data` field,
which is a union.

The `path` part is used when `header.op.type == PATH_EXPLORE` or
`header.op.type == PATH_BUILD`:

  - `path.prev` always contains the id of the node who sent the
    message (this is redundant, as this information is provided also by
    the `message_t` system — a [design error][issues], but it can be
    removed easily);

  - The `path.hop_count` field contains a counter which increments at
    each and every forwarding of the packet. It's usage is explained
    later in this document

Finally, the `user_payload` field is used as container for the actual
payload for the `USER_DATA` messages. It makes sense only when
`header.op.type == USER_DATA`.

[issues]: ./Known-issues

The algorithm
=============

The protocol is described in the [Overview][over], which is taken for
granted. This section contains some details on how the algorithm behind
the protocol works.

[over]: ./Overview

Send operations
---------------

The **send** operation is triggered by the upper layers through the
`AMSend.send()` command: the *HERP* components has the same API of the
*TinyOS* transmission system.

As any other operation, the transmission is associated with an **opid**,
with the corresponding *context structure*, in which the message to be
sent and its meta-data are stored until the transmission can be achieved.

At this point the Routing Table is queried for the target node, with
[three possible outcomes][rtab]:

  - If the route is **fresh** the transmission is achieved directly;

  - In any other case (inexistent or **seasoned** route):

    + A new **explore** operation is triggered;

    + The **opid** of the **send** operation is subscribed to the delivery
      queue of the Routing Table for the target address.

The **explore** operation may fail or succeed. Eventually one of the
following will happen:

  - A new route to the target node will be inserted in the Routing Table;

  - The Routing Table will be notified on the fact that the **explore**
    operation is failed.

In both cases the **send** operation is woken up by a **delivery** from the
Routing Table.

[rtab]: ./Routing-Tables

Explore operations
------------------

There can be many ways in which an **explore** operation could be started:

 1. The operation may be triggered by a local **send** operation;

 2. The operation may be triggered by another node trying to reach the
    local node;

 3. As in *2*, but the local node is not target of the transmission;

For an **explore** operation there can be three relevant events:

  - The arrival of a `PATH_EXPLORE` message;

  - The arrival of a `PATH_BUILD` message;

  - The expiring of the [timer][timer] associated with the operation.

Independently on the cases, getting a `PATH_BUILD` message allows the
insertion of a new route in the Routing Table, and the termination of the
operation. In the same way, expiration of the timer makes the operation
fail.

[timer]: ./Timers

By contrast, the reception of a `PATH_EXPLORE` message entails different
behaviors depending on the case.

### Case 1 (local send):

As this is a local **send** operation, the current node is the one that
required the operation, thus `PATH_EXPLORE` messages matching the
operation are just ignored.

### Case 2 (remote send to local node):

As the local node is the target of the transmission, the algorithm sends
back a `PATH_BUILD` message to the previous hop. This could happen, and
usually happens, multiple times for each recipient of a message: once for
each possible path from the source to the destination.

### Case 3 (remote send to other remote node):

In this case, the very first `PATH_EXPLORE` message received for a certain
transmission is the trigger for the allocation of a new **opid**, with the
related context information.

The information about the transmission (source node, destination node and
source **opid**) is stored in the context, along with the address of the
previous node in the *path construction* propagation and the number of
hops of propagation.

After this, unless the local node has a **fresh** route to the
destination, it propagates a new `PATH_EXPLORE` having the same
characteristics as the received one, but an incremented hop-count.

Subsequent `PATH_EXPLORE` messages can be received because of propagation
by broadcast and because of multiple paths from the source to the local
node.

  - Messages having an hop-count greater then or equal to the stored one
    are simply ignored (this allows to avoid loops);

  - Messages having an hop-count smaller than the stored one cause the
    replacement of the back-path, and a re-propagation of another
    (updated) `PATH_EXPLORE` message.

Propagation of `PATH_EXPLORE` messages
--------------------------------------

The aim of an **explore** operation is building backward a path from the
source to the destination. As mentioned, if the node doesn't have a
**fresh** route, it propagates `PATH_EXPLORE` messages to its neighbors.

This case, however, has two possible facets: the Routing Table could yield
no route or a **seasoned** route.

In the first case the propagated `PATH_EXPLORE` message is sent broadcast:
this operation is conventionally called **Reach**; In the second case it's
sent unicast to the first-hop of the known but **seasoned** route: this
operation is conventionally known as **Verify**.
