Source code organization
========================


Compilation
===========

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

[opid]: ./wiki/Operation_Identifiers
[rtab]: ./wiki/Routing_Tables
[prot]: ./wiki/Protocol_and_Algorithms

Assertion
---------

As I like robust programming techniques, the software is full of
assertions and self-testing structures. The definition of the `NDEBUG`
macro (`CFLAGS=-DNDEBUG make`) disables all checking structures besides
(of course) assertions.
