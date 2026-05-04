The System Topology Registry (STR) provides a central interface for managing the Mediationzone topology, through manual configuration or scripting.

Below are examples of tasks that can be performed in the STR:

*   Creating and removing process configurations (pico instances).
*   Updating container- and process attributes, e g system properties, JVM arguments, classpaths etc.
*   Viewing configuration, status, and resource consumption of processes

STR also brings the possibility to start and stop pico instances in any container via SSH, without the need for manually logging into each server host.

The well-defined interface for managing the system topology and controlling processes, in combination with scripted installations of containers, facilitate deployment of MediationZone in highly automated environments.

Managing Processes
------------------

MediationZone processes can be managed from a central point via text editors, a UI, or from the command line. The data format used is HOCON (Human-Optimized Config Notation), a relaxed variant of JSON. Compared to JSON, this format is more oriented for human/manual editing and supports comments.

The figure below illustrates configuration of an Execution Context in the System Administration GUI.

_Creating Execution Context (EC) in Pico Management UI._

The same task can be performed from the command line or in a shell script as in the example below.

Viewing Runtime Information
---------------------------

The Pico Management UI can be used to view a list of the complete system topology and information about specific processes.

__Pico Management GUI - Runtime__

  

The runtime information can also be retrieved in strict JSON or HOCON format from the command line as in the example below.

STR Replication
---------------

Changes to the STR are instantly replicated by the Platform process, ensuring that all containers have consistent and valid information.