Source code organization
========================

The `src` directory contains the source code. It's subdivided in three
directories (`interfaces`, `headers` and `modules`), which in turn are
subdivided in two (`utils` and `herp`).

The `utils` directory contain the pieces of software which are not
strictly related with the protocol, but have been written as necessary
(since the *TinyOS* system is pretty stingy of data structures).

Utility Scripts
===============

The `utils` directory contains some useful script I wrote for testing
purposes, while hunting some pestering bugs. They were pretty useful and
could be used as proof-of-concept, so I kept them.

### utils/random-topology

Generate random topology and put them on the standard output. The
topologies can be generated both in a way suited for the main application
testing programs and in a dot-compliant way (so topology maps can be
pictured.

#### Example:
Generation of a random network of 10 nodes; each node can communicate with
another one with probability 0.4:

    utils/random-topology 10 0.4 > src/topology

*Graphviz*-based view of the generated topology:

    (echo 'graph {'; cat topology | sed -re 's/ / -- /g'; echo '}') | dot -Tpdf -o topology.pdf

### utils/parse-opid

During the run, each simulated node uses a certain number of operation
identifiers, which are released as the operation concludes (more details
on this principle soon in this document).

The component managing the operation identifiers log what's happening, and
the testing system puts this output on a file named `opid.log`. The
`parse-opid` program can be run on this file in order to obtain an
aggregate view on how the operations are distributed on the system.

### utils/parse-rtab

As for `utils/parse-opid`, this script records the history of the system
for each line of the `rtab.log` file, rebuilding the content of all
routing tables of the required nodes.

Besides allowing to see how the routing tables evolve in time, this useful
script runs assertion-based checks on the structure of the tables.
