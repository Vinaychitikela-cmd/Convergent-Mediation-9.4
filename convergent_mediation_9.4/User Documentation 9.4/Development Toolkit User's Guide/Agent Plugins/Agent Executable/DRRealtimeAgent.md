This class defines no new functions on top of `DRAgent`. It is the superclass for all real-time agents. A real-time agent receiving raw data can create a task from it and schedule it for decoding. See the real-time environment.

The following sequence diagram shows in which order methods are called for the real-time agent.

_Sequence diagram for_ `DRRealtimeAgent`

For a real-time collection agent example, see:

`com.digitalroute.devkit.examples.tcpcollection.*`