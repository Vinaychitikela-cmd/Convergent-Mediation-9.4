1.  A selection of mzsh commands have been changed and/or removed. See the table below for these commands and information on replacement possibilities.
    

**Command**

**Hidden**

**MZ**  
**8.3**

**MZ**  
**9.4**

**Comment**

accessgroupupdate

\*

\-

actortest

\*

\-

agentstoinstrument

\-

akka

\*

\-

apl

\*

\-

apl-loglevel

\-

cfgparam

\*

\-

configspy

\*

\-

configuration

\-

db-scripts

\*

\-

demo-command

\-

echo

Use status as replacement.

eventspy

\*

\-

exit

\-

getconfigreferences

\*

\-

help-connected

\-

inspectstate

\*

\-

installpico

\*

\-

jcreate

\-

jmxl

\*

\-

jmxq

\*

\-

kafka

\-

kafkaconsume

\-

kafkaproduce

\*

\-

keytool

\-

laminate

\*

\-

launch-desktop

\*

Use the desktop command as replacement.

launch-desktop

\-

listlicensechecks

\-

log-for-assert

\-

logs

\-

migrate-scripts

\*

\-

migrateconfigs

\*

\-

migrateecs

\*

\-

migrateeventcategories

\*

\-

migratewfalarmvalue

\*

\-

noop

\-

oracle-install-3pp

\-

packageexport

\-

pico

\-

picoviewer

\*

\-

preloadlibs

\-

quit

\-

regenconfig

\*

Use regenerateconfigs as replacement.

regenerateordered

\*

Use regenerateconfigs as replacement.

regenultra

\*

Use regenerateconfigs as replacement.

regenultras

\*

Use regenerateconfigs as replacement.

reloadkeystore

\-

resumeexecution

\-

saphana-install-3pp

\-

script

\-

setpasswordproperties

\*

\-

sldreg

\-

spacecheck

\*

\-

spacecopy

\-

spacecreate

\-

spacediff 

\*

\-

spacelist

\-

spaceremove

\-

sysinfo

\*

\-

syslogtest

\*

\-

syslogw

\-

test-command2-file-handling

\-

test-user-mgmt

\-

TxnMigrationCommand

\*

\-

udrexport 

\*

\-

udrview

\-

upgradeconfig

\*

\-

validateultradesc  

\-

webdesktop

\*

\-

zktest

\*

\-

2.  Create a script like the one below and save it to a file called _search\_commands.sh_.
    
    " exit 1 fi # Define the search directory to search in SEARCH\_DIR="$1" # Define the list of commands to search for because they have been changed or removed COMMANDS=( "agentstoinstrument" "apl-loglevel" "demo-command" "echo" "exit" "getconfigreferences" "jcreate" "kafka" "kafkaconsume" "keytool" "launch-desktop" "listlicensechecks" "og-for-assert" "logs" "noop" "oracle-install-3pp" "picoviewer" "quit" "regenconfig" "regenerateconfigs" "regenerateordered" "regenultra" "regenultras" "reloadkeystore" "saphana-install-3pp" "script" "spacecopy" "spacecreate" "spacelist" "spaceremove" "sysinfo" "syslogtest" "syslogw" "test-command2-file-handling" "test-user-mgmt" "udrview" "validateultradesc" "webdesktop" "zktest" ) # Loop through each command and search for it in the specified directory for command in "${COMMANDS\[@\]}"; do echo "Searching for '$command'..." grep -rlw "$command" "$SEARCH\_DIR" done \]\]>
3.  Run the script against the folder where CI/CD scripts are stored.
    
    \]\]>
4.  Once the updated CI/CD scripts are stored, move on to Upgrade scripts and interfaces using the WebAPI.
    

* * *

Back to [https://infozone.atlassian.net/wiki/x/GgF-I](https://infozone.atlassian.net/wiki/x/GgF-I)