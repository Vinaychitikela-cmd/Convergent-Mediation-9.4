The SCP agent uses a file with known host keys to validate the server identity during connection setup. The location and naming of this file is managed through the property:

textwide760

It is set in the <pico name>`.conf` file of the relevant EC to manage where the file is saved. The default value is `${mz.home}/etc/ssh/known_hosts`.