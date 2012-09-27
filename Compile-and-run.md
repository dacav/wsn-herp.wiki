Compilation and Execution
=========================

As the software runs on *Tossim*, the execution can be triggered by
running a native executable named `test`.

The `test` program is written in *C++0x*, and can be compiled simply by
running `make` with no arguments. It carries as dependency the compilation
of the part simulated by *Tossim*, which corresponds to a makefile which
is called recursively.

Testing program parameters
--------------------------

The test shipped with the project consists in a random utilization of the
transmission system: there's a fixed number *N* of nodes distributed in a
certain topology; nodes have incremental node-ids (from *0* to *N-1*).

  - At startup each node waits a random time and selects a *random*
    identifier as recipient for a `PING` message;

  - After sending a `PING` message, each node starts another random
    time waiting followed by another send;

  - When a node receives a `PING` message replies with a `PONG` message
    to the sender;

  - Each time a node sends a `PING` message, a `Budget` variable gets
    decremented: only node with `Budget > 0` can send new `PING` messages,
    while nodes with `Budget == 0` can only answer with `PONG` messages;

  - Finally, each node outputs statistics on the number of sent, received
    and answered messages on an output channel. That output channel is
    recorded on a file named `stats.log`.

As each node must know in advance the number *N* of nodes and the maximum
value for *Budget*, those values are defined in two constants, which are
`N_NODES` and `BUDGET` respectively. By default both values are set to 10,
but can be re-defined at compile time:

    CFLAGS='-DN_NODES=20 -DBUDGET=5' make

The definition of the `N_NODES` constant is necessary unless the provided
topology (see the **Execution** section) has exactly 10 nodes.

Dumping
-------

By enabling the `DUMP` macro (`CFLAGS=-DDUMP make`) the software can be
required to produce the dumps (in form of log files) of the relevant data
structures and operations:

  - [Operation identifiers][opid] distribution (file `opid.log`): 
    This log shows which operation identifiers are allocated and
    deallocated, so it's possible (though parsing and data crunching) to
    understand if there are leaks in operation id assignment.

  - [Protocol][prot] behavior (file `prot.log`)
    Simply shows all the messages passing between nodes (sniffer-like).

  - [Routing Tables][rtab] management (file `rtab.log`): 
    This log shows table allocation/deallocation and insertion of entries.
    If appropriately handled it can:

    * Show how the routing tree is traversed by messages;

    * Help in spotting issues in routing tables (first of all: space
      leaking)

[opid]: ./Operation-Identifiers
[rtab]: ./Routing-Tables
[prot]: ./Protocol-and-Algorithms

Assertions
----------

As I like robust programming techniques, the software is full of
assertions and self-testing structures. I spent blood on this, but it
works smoothly for hours.

The definition of the `NDEBUG` macro (`CFLAGS=-DNDEBUG make`) disables all
checking structures besides (of course) assertions.

Execution
=========

In order to run, the program needs a topology file as first parameter:

    ./test topology

The topology representation is simply a file in which each row contains
two node identifiers _x_ and _y_. The program will create a link from _x_
to _y_ and from _y_ to _x_ with a link gain of _-40 dB_.

### Example of topology file:

    0 1
    0 2
    0 3
    0 4
    1 2
    1 3
    1 4
    2 4
    3 4

Topologies can be generated randomly through the `utils/random-topology`
script (see [Source Code][src]).

[src]: ./Source-code
