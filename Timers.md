The [algorithm][prot] allows **explore** operations which sent
`PATH_EXPLORE` messages to expect `PATH_BUILD` messages to come back from
the destination. If however the local node is not in between the source
and the destination, there's no way of getting a `PATH_BUILD` message.

This justifies the use of a timer, which however should be tuned with a
reasonable time interval, since:

  - If the timer is too short, the operation is aborted too early.

  - If the timer is too long, the node may be holding memory for a long
    time, fruitlessly.

Tuning the timer
================

There are two factors which help in deciding the correct time interval
after which an operation expires:

  - The expected number of hops `N` required to reach the recipient of a
    communication.

  - The time `T_trans` required for a single radio communication;

The first information is known for a **Verify** operation (see [Protocol
and Algorithms][prot]), since a **seasoned** route is already available,
and it's characterized by both the first-hop and the number of hops. The
latter is used as estimate for `N`.

In the case of a **Reach** operation, `N` is estimated with the diameter
of the network. Currently this data is just stored as constant, since this
estimation is beyond the purposes of this project.

About `T_trans`, the transmission time can be (and is) estimated as
follows:

  - A component wraps the normal `ActiveMessageC` provided with
    *TinyOS*, and measures the time between a call to the `AMSend.send()`
    *command* and the corresponding `AMSend.sendDone()` *event*.

  - The resulting value is filtered according to the same technique in use
    for the round-trip-time estimation in TCP.

[prot]: ./Protocol-and-Algorithms
