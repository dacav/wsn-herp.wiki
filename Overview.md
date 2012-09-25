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
  - After a time \Tseason they become _seasoned_;
  - After a time \Tdead they are removed from the _Routing Table_

The Protocol
============

<!--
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

  - `op.type` identifies the type of operation expressed by the message.
    The operation types can be: `PATH_EXPLORE` (0x01), `PATH_BUILD` (0x02)
    and `USER_DATA` (0x04);

    + A `PATH_EXPLORE` can be sent both in unicast and in multicast. It's
    originally broadcasted on the network when a node is trying to reach
    an unknown node (**reach operation**), but it may be also sent in
    unicast if the sender wants to verify the path to be still valid
    (**verify operation**)

    \subsection{The algorithm}

    The algorithm for a node \node{A} willing to send a message to a node
    \node{B} is pretty straightforward:
    \begin{enumerate}

    \item[1.]   \node{A} searches the \node{B} in a \RTab;

    \item[2a.]  If the \RTab yields a \fresh route the message is
                directly sent to the \emph{first-hop} of the route;

    \item[2b.]  If the \RTab yields a \seasoned route, a
                message is sent to the
                \emph{first-hop} of the route;

    \item[2c.]  If the \RTab yields no route, a

    \end{enumerate}
-->

