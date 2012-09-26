The Routing Tables
==================

Each node is provided with a _Routing Table_, which is essentially a
mapping from node addresses to a set of routes. Each set has a fixed size
(defined by a constant). Routes are structures containing the address of
the _next-hop_ and the number of hops required to reach the destination.

The radio channel of a \WSN can change in time, so a route could be no
longer valid after a while. That's why routes are equipped with a
_freshness_ flag.

  - New routes are marked as _fresh_;
  - After a time `T_season` they become _seasoned_;
  - After a time `T_dead` they are removed from the _Routing Table_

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
is dedicated to single-hop transmissions. The **`from`** and **`to`**
fields in the header are instead dedicated to the multi-hop transmission:
the `from` field contains the node-id of the original sender, the `to`
field contains the node-id of the final destination of the message.

The **`op.id`** field corresponds with an [operation identifier][opid]
which, combined with the `from` field, constitutes a network-wise unique
identifier for the running transmission.

The **`op.type`** field determines the type of message. There can be three
kind of messages:

  1. Messages with **`op.type == PATH_EXPLORE`**, `from == S` and `to == D`
     are originally sent when a source node `S` is searching for a
     destination node `D`.

  2. When the node `D` receives from a node `A` a message having
     `op.type == PATH_EXPLORE` and `to == D`, it sends back a message
     having **`op.type == PATH_BUILD`**.

  3. Messages with **`op.type == USER_DATA`** carry the user payload along
     a built route.

Message propagation is explained in detail [elsewhere][paths]. In a
nutshell the network is flooded with `PATH_EXPLORE` messages from the
source, while `PATH_BUILD` messages are back-propagated from the
destination to the source.

[opid]: wiki/Operation_identifiers
[paths]: wiki/Finding_paths

The whole message
-----------------

Besides the header, a `herp_msg_t` data type also contains a `data` field,
which is a union.

The **`path`** part is used when `header.op.type == PATH_EXPLORE` or
`header.op.type == PATH_BUILD`:

  - **`path.prev`** always contains the id of the node who sent the
    message (this is redundant, as this information is provided also by
    the `message_t` system — a [design error][issues], but it can be
    removed easily);

  - The **path.hop_count** field contains a counter which increments at
    each and every forwarding of the packet. It's usage is explained
    [elsewhere][paths].

Finally, the **`user_payload`** field is used as container for the actual
payload for the `USER_DATA` messages. It makes sense only when
`header.op.type == USER_DATA`.

[issues]: wiki/Known_issues
