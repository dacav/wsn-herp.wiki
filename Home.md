Introduction
============

The _HERP_ project aims at building a reactive routing protocol based on
flooding.

The implementation is written in _NesC_ for the _TinyOS_ system. Currently
testing has been achieved only with the _Tossim_ simulator.

The routing system I've implemented follows the _Active Message_
abstraction provided with _TinyOS_: a typical _TinyOS_ application could
be leant on _HERP_ without changing anything but the wirings.

Sections
========

  - [Overview and main concepts][overview];
  - [The Protocol and the Algorithms][prot];
  - [Source Code][src];
  - [Compile & Run][run];
  - [Known issues][issues].

[overview]: ./wiki/Overview
[src]: ./wiki/Source-code
[prot]: ./wiki/Protocol-and-Algorithms
[issues]: ./wiki/Known-issues
[run]: ./wiki/Compile-and-Run
