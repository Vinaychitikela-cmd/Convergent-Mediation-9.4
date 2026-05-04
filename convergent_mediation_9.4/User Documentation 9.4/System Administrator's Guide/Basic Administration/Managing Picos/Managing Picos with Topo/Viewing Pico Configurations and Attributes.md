View existing configurations or specific attributes by opening the file `pico.conf` or use `the mzsh topo set` command.

Viewing Pico Configurations
===========================

Run the following command to view one or more pico configurations:

textEclipse\]\]>

  

Example. Viewing a pico configuration using a full path

  

text

  

You can view multiple pico configurations by replacing the full path with a regular expression.

Example. Viewing all pico configurations using a regular expression

  

text

  

Viewing Pico Attributes
=======================

Pico Level Attributes
---------------------

Run the following command to view a specific attribute in a pico configuration:

textEclipse/val:\]\]>

  

Example - Viewing a specific attribute in a pico configuration

  

textEclipse

Output:

textEclipse

  

You can exclude the metadata from the command output by using the `--format` flag.

Example - Viewing a specific attribute in a pico configuration

  

text

  

You can retrieve the attribute of multiple pico processes by replacing the full path with a regular expression.

Example - Viewing a specific attribute of multiple pico configurations

  

text

  

Container Level Attributes
--------------------------

Run the following command to view an attribute on container level:

textEclipse/val:common.\]\]>

Cell Level Attributes
---------------------

Run the following command to view an attribute on cell level:

textEclipse\]\]>