### Note!

This section is not applicable when the Oracle database is installed in Amazon Web Services. 

You can take an online backup while the system is still up and running. This backup can be used to restore MediationZone in case of a critical failure. The backup will contain a consistent snapshot of the file system and database at a certain point of time. The snapshot may be used to recover the system to the state it had at the time of the backup.

The following sections contain examples of how to perform this procedure, and how to perform a restore, when using an Oracle database.

Example of Online Backup of Database and File System
====================================================

The database part of the backup is made as one full backup and a number of incremental changes. For every incremental backup of the database, a full backup has to be taken of the file system. It is vital to keep file system and Oracle-backups in a consistent state with each other.

Taking a file system snapshot is exemplified with the `fssnap` utility. Taking database backup, is exemplified using the `Oracle RMAN` utility.

### Note!

The instructions presented here are samples used with MediationZone and Oracle running on a single machine.

Always consult an Oracle Database Administrator when setting up database backup scripts.

1.  Before taking backups, Oracle needs to be set in _Archive_ mode. Make sure the following entries in the `initMZ.ora` file are present and correct according to the ORACLE installation:
    
    text
2.  Make a secure backup of `initMZ.ora`.
    
3.  Run the following commands:
    
    text shutdown SQL> startup mount SQL> alter database archivelog; SQL> archive log start; SQL> alter database open; SQL> quit;\]\]>
4.  Use the following instructions to find the DBID (Database Identifier) and write it down. It is needed if a recovery is to be performed.
    
    text connect target RMAN-06005: connected to target database: MZ (DBID=749276174) RMAN> exit;\]\]>
5.  Make a full database backup, using a script such as the following:
    
    text # filesystem. To ensure you got everything backedup, # please run the incremental backup script after this script # has finished. # # -------------------------------------------------------------- # # Start of Configuration Parameters # -------------------------------------------------------------- # # BACKUP\_DIR: Where to store the backup. # BACKUP\_DIR=/opt/snap/backup # # CONNECT\_STR: Database connection string # CONNECT\_STR=backup/backup@MZ # # ------------------------------------------------------------- # # End of Configuration Parameters # ------------------------------------------------------------- # Do not change anything after this line. # CURRENT\_DATE=\`date '+%mm%dd%yy%Hh%Mm%Ss'\`; BACKUP\_DIR\_CURRENT=$BACKUP\_DIR/current BACKUP\_DIR\_SAVED=$BACKUP\_DIR/$CURRENT\_DATE BACKUP\_CONTROL=control.$CURRENT\_DATE export BACKUP\_DIR\_CURRENT CONNECT\_STR mv $BACKUP\_DIR\_CURRENT $BACKUP\_DIR\_SAVED mkdir $BACKUP\_DIR\_CURRENT cat <
6.  Make an incremental database backup and a file system snapshot. This creates a timestamp backup, to be used for recovery.
    
    text # Filesystem Snap. # # This scripts saves newly created archivelogs from oracle and # the current state of the filesystem. # # -------------------------------------------------------------- # Start of Configuration Parameters # -------------------------------------------------------------- # # BACKUP\_DIR: Where to store the backup. # BACKUP\_DIR=/opt/snap/backup # # CONNECT\_STR: Database connection string # CONNECT\_STR=mzowner/mz@MZ AS SYSDBA # # ------------------------------------------------------------- # End of Configuration Parameters # ------------------------------------------------------------- # CURRENT\_DATE=\`date '+%mm%dd%yy%Hh%Mm%Ss'\`; BACKUP\_DIR\_CURRENT=$BACKUP\_DIR/current; BACKUP\_DIR\_CURRENT\_MZFS=$BACKUP\_DIR\_CURRENT/MZFS\_$CURRENT\_DATE BACKUP\_CONTROL=control.$CURRENT\_DATE # # ------------------------------------------------------------- # Start of Configuration Parameters # ------------------------------------------------------------- # # SNAP\_COMMAND: Command to execute to create the filesystem snap. # SNAP\_COMMAND="fssnap -Fufs -omaxsize=500m, bs=/opt/snap,unlink /export/home" # # SNAP\_MOUNT: Command to mount the filesystem snapshot. # SNAP\_MOUNT="mount -Fufs -o ro /dev/fssnap/0 /opt/snap/mount" # # SNAP\_BACKUP: Command to backup the snapshot while its mounted. # SNAP\_BACKUP="cp -Rp /opt/snap/mount $BACKUP\_DIR\_CURRENT\_MZFS"; # # SNAP\_UNMOUNT: Command to unmount the snapshot. # SNAP\_UNMOUNT="umount /opt/snap/mount" # # ------------------------------------------------------------- # End of Configuration Parameters # ------------------------------------------------------------- # Do not change anything after this line. # mkdir $BACKUP\_DIR\_CURRENT\_MZFS; export BACKUP\_DIR\_CURRENT BACKUP\_CONTROL CONNECT\_STR export SNAP\_COMMAND SNAP\_MOUNT SNAP\_BACKUP SNAP\_UNMOUNT # cat <

Example of Restoring an Online Backup
=====================================

In case of critical failure, the system may be recovered with the backup files produced using a procedure such as the example described in the previous section.

### Note!

`TEMP` table spaces will not be recovered.

1.  Shut down MediationZone.
    
2.  Shut down the Oracle Instance.
    
3.  Make a cold backup of the crashed MediationZone, including the Oracle instance.
    
4.  Locate the backup to restore. That is, a directory containing a full backup and at least one incremental backup. The directory should contain one or several Oracle control files `control.<id>,` and a snapshot of the file system `MZFS_<id>`.
    
5.  Remove all table space files, the corresponding archived redo logs, and control files. If necessary, remove the `initMZ.ora` file as well, and replace it with the backed-up version.
    
6.  Make a backup copy of the control files `MZ_control1` and `MZ_control2`.
    
7.  Replace the dynamic directories with the corresponding backup directories. An example of a dynamic directory is the storage handler directory, used by the Inter Workflow application.
    
8.  Execute the following commands:
    
    text set dbid = RMAN> connect target; RMAN> startup force mount; RMAN> run { RMAN> allocate channel SystemRestore type disk format '$BACKUP\_DIR/%U'; RMAN> restore database; RMAN> restore archivelog all; RMAN> } The reply messages are: RMAN-08017: RMAN-08022: RMAN-08510: RMAN-08023: RMAN-08511: RMAN-08024: RMAN-08031: channel SystemRestore: starting archivelog... channel SystemRestore: restoring archivelog archivelog thread=1 sequence=20 channel SystemRestore: restore backup... piece handle=/tmp/backup/0feduv7h\_1\_1... channel SystemRestore: restore complete released channel: SystemRestore Use the last RMAN-08510 to fill in 'set until logseq NR thread NR' RMAN> run { RMAN> allocate channel SystemRestore type disk format 'BACKUP\_DIR/%U'; RMAN> set until logseq 20 thread 1; RMAN> recover database; RMAN> alter database open resetlogs; RMAN>} RMAN> exit;\]\]>
9.  Restart the database instance with the following commands:
    
    text shutdown normal SQL> startup\]\]>
10.  Start MediationZone.