A Radius agent must always be connected to an Analysis or Aggregation agent since it is dependent on receiving replies that are issued through APL commands.

The Analysis agent handles all reply logic. The Radius agent will forward all received packets. The actual discarding and validation of the data are handled by the Analysis agent.