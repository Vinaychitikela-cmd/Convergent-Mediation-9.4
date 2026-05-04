The Disk collection agent collects files from a local file system and inserts them into a workflow. Initially, the source directory is scanned for all files matching the current filter. In addition, the Filename Sequence and Sort Order services may be utilized to further manage the matching of files, although they may not be used at the same time since it will cause the workflow to abort. All files found will be fed one after the other into the workflow.

When a file has been successfully processed by the workflow, the agent offers the possibility of moving, renaming, removing, or ignoring the original file. The agent can also be configured to keep files for a set number of days. In addition, the agent offers the possibility of decompressing compressed (gzip) files after they have been collected. When all the files are successfully processed, the agent stops to await the next activation, whether it is scheduled or manually initiated.

If you require to run the batch-based Disk collection agent in a real-time workflow, for further information, see Batch-Based Real-Time Agents.

falsetruefalsetruetruetruetruefalse

The section contains the following subsections: