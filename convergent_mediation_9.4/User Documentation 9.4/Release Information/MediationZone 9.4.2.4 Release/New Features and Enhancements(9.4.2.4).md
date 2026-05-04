In this section, you can see information about the new features and functionality in this release.

16falsedefaultlisttrue

New Features
============

No new features were added for this release.

Enhancements
============

Usability Improvements
----------------------

We have made a usability improvement in this release.

### Multi Session Support Over Single TCP/IP Connection for IPDR SP

_**Ref:**_ XE-13811

IPDR SP now supports a new connection type - Multi sessions for the communication of different types of records in a single TCP/IP connection.

See IPDR SP Agent Configuration.

### HTTP/2 Client Agent Supports mTLS in OAuth Authentication

_**Ref:**_ XE-19190

The **OAuth 2.0** authentication type has been added to the HTTP/2 Client agent. You can find the option to select OAuth 2.0 on the Authentication tab.

See HTTP/2 Client Agent Configuration.

### PostgreSQL Large Object Cleanup for Inter Workflow Storage

_**Ref:**_ XE-22354

A new system task, Interwf\_LOCleaner, has been added to clean up unused PostgreSQL large objects created by Inter Workflow storage, preventing database growth over time. The task supports cleanup via the PostgreSQL vacuumlo utility or a dedicated registry table.

See [https://infozone.atlassian.net/wiki/x/AYAdPw](https://infozone.atlassian.net/wiki/x/AYAdPw) for more information.

### Load Balancer Added to the TCP/IP Processing Agent

_**Ref:**_ XE-19302/XE-19311

Load balancing capability has been added to the TCP/IP forwarding agent. You can now configure the number of parallel connections in the agent’s settings to distribute traffic efficiently across multiple target systems. The documentation has also been enhanced with APL use case examples in both the processing and collection agents.

See [https://infozone.atlassian.net/wiki/x/sFL9F](https://infozone.atlassian.net/wiki/x/sFL9F).

### Performance Improvement for the sqlPrepSelect APL Function

_**Ref:**_ XE-23477

The `sqlPrepSelect` APL function has been optimized to reduce overhead when called repeatedly in workflows. Database profile keys are now cached during execution, reducing costly repeated lookups, and several internal operations have been streamlined to minimize unnecessary object allocations and redundant calls.

Security Improvements
---------------------

### HTTP/2 Server Agent blocks HTTP TRACE and TRACK Methods

_**Ref:**_ XE-22093

The HTTP/2 Server agent no longer supports the HTTP TRACE and TRACK methods. Requests that use these methods are blocked and will result in an HTTP 403 (Forbidden) response, as they have been disabled for security reasons.