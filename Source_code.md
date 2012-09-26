Source code organization
========================


Utility Scripts
===============

The `utils` directory contains some useful script which will be listed in
this section (more script could be added in future)

### utils/random-topology

Generate random topology and put them on the standard output. The
topologies can be generated both in a way suited for the main application
testing programs and in a dot-compliant way (so topology maps can be
pictured.

### utils/parse-opid

During the run, each simulated node uses a certain number of operation
identifiers, which are released as the operation concludes (more details
on this principle soon in this document).

The component managing the operation identifiers log what's happening, and
the testing system puts this output on a file named `opid.log`. The
`parse-opid` program can be run on this file in order to obtain an
aggregate view on how the operations are distributed on the system.
