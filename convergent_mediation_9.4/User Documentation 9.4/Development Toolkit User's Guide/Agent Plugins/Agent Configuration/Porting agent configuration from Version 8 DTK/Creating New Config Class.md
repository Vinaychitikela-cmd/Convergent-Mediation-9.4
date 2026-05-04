When porting an existing DTK agent using a configuration contract XML file, you will need to add code to be able to read old configurations otherwise importing any old system export will leave the agent with an empty configuration.

This is done by overriding the "readFrom" method in the configuration class and using the "readGenFieldValue" help method to read all field values from the old configuration.

Make sure that you have set your version on the new configuration class such that this will be different from the old version.

See the below example code using the Disk Forwarding agent from the DTK examples.

Old Configuration Contract
--------------------------

java DiskForwardingConfig com.digitalroute.devkit.examples.diskforwarding devkitexamples.DiskForwardingConfig

Directory Directory The path to the source directory ""

\]\]>

New Configuration Class
-----------------------

java\= 10.0f) { super.readFrom(in, version); } else { // Read earlier configuration versions (from MediationZone 8 agent version) // The label used is the "name" element from the XML \_directory = readGenFieldValue(in, "Directory", null); } } }\]\]>