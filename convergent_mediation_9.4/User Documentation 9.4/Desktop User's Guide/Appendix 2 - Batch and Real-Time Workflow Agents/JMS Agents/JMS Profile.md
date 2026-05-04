In the JMS profile configuration, enter the details required to connect and acquire both the Connection Factory object and Destination object from a JNDI service.

The JMS profile is loaded when you start a workflow that depends on it. Changes to the profile become effective when you restart the workflow.

Configuration
=============

_JMS profile configuration - JNDI Properties_

Setting

Description

Connection Factory Name

Enter the name of the connection factory object that is to be searched for within JNDI.

This is used to create a connection with a JNDI provider (a messaging provider such as Weblogic, activeMQ, etc).

Destination Name

Enter the name of the destination object that is to be searched for within JNDI.

This represents the target of messages that are produced and the source of messages that are consumed (e g, queue name or topic name).

Properties List

Enter <Name:Value> pairs that you want to use when creating the InitialContext. For a list of available options, refer to the JNDI implementation documentation and [https://docs.oracle.com/en/java/javase/17/docs/api/java.naming/javax/naming/Context.html](https://docs.oracle.com/en/java/javase/17/docs/api/java.naming/javax/naming/Context.html) .

note

**Note!**

There may be instances where setting the username and password for the JNDI server in the JMS agents will result in an error where the agent will not be able to access the server. When this happens, you will have to set the username and password in the properties list, using the following security context:

For username, use: `java.naming.security.principal`

For password, use: `java.naming.security.credentials`

**Note!**

There may be instances where setting the username and password for the JNDI server in the JMS agents will result in an error where the agent will not be able to access the server. When this happens, you will have to set the username and password in the properties list, using the following security context:

For username, use: `java.naming.security.principal`

For password, use: `java.naming.security.credentials`