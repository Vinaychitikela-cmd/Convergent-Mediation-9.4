To unpack the software, get the `install.xml` file:

1.  Create a directory to use when unpacking this release and future releases. For the purpose of these instructions, this designated directory is referred to as the _**staging directory**_.
    

note

**Note!**

The _**staging directory**_ should **not** be the same directory as the one you created and set up as the MZ\_HOME directory. The MZ\_HOME directory still needs to be empty for the installation to succeed.

**Note!**

The _**staging directory**_ should **not** be the same directory as the one you created and set up as the MZ\_HOME directory. The MZ\_HOME directory still needs to be empty for the installation to succeed.

2.  Place the \*.tgz file and the license file from your release delivery into the _**staging directory**_.
    
3.  Use a command line tool, go to the _**staging directory**_, and unpack the \*.tgz file by running the following command:
    
    .tgz\]\]>
    
    A directory with the software to be installed is then created in the _**staging directory**_. For the purpose of these instructions, this directory is referred to as the _**release content directory**_.
    
4.  Now copy the MZ license file into the _**release content directory**._
    
5.  Enter the _**release content directory**_ and prepare the install.xml file by running the following command:
    
    $ ./setup.sh prepare\]\]>
    
    The \*.mzp packages are now extracted into`<release content directory>/internal/packages`, and the `install.xml` is extracted into the _**release content directory**_.
    
6.  To extract the release content directory and the installation parameters:
    

**Hint!**

For more information about the installation procedure, use the following command to view a description of the steps in the different installation and upgrade scenarios: