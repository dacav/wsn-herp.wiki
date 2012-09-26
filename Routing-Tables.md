Routing tables are simple structures. Everything boils down to an advanced
hash table with queuing capabilities.

In brief:

  - Every node is associated to a set of entries, each of which allows a
    route (*first-hop* + *hop count*) to be stored;

  - Every entry is flagged with a freshness state:
    + New routes are marked as **fresh**;
    + After a time `T_season` they become **seasoned**;
    + After a time `T_dead` they are removed from the  Routing Table

Promised routes and queues
--------------------------

The Routing Table is queried by the [protocol algorithm][prot] on behalf
of different operations. Some of them (like **send**) need to enqueue
until a route is ready.

This is the reason why every set of entries is equipped with a queue:
operations requiring a certain route can subscribe their **opid**, and a
*delivery* signal will be broadcast to each subscriber as the route will
be available.

In order to do so, *subscribers* must be sure that there's actually an
operation working on the route, so the *API* of the Routing Table allows
operations to *promise* routes. As liveness property, every *promised*
route must either be *satisfied* (by adding a route to the associated set)
or *failed*.

[prot]: ./Protocol-and-Algorithms


