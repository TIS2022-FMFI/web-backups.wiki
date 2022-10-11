# Requirements specification


This document describes an application that provides backup and restore functionality for websites as per the below requirements.

# Backups:
> Full backup - makes a full FS backup
> Incremental backup - makes a copy only of files that were modified since last backup 

## Backup storage:
> local - stored on the local machine
> remote - stored on a remote server

## Configuration file options:
* id - name
* included file list - for FS backup
* excluded file list -  for FS backup
* pre_backup script list - (e.g. stop respective instances, dump db, …)
* post_backup script - (e.g. start respective instances)
* pre_restore script - 
* post_restore script - 
* cron setting for full backup -
* cron setting for incremental backup -
* minimal number of backups to keep - number
* remote storage address - ip address, credentials
* local storage location - directory

## CLI options:
list con> figured sites
> list backups of each site
> trigger manual backup
> restore specific backup




## Requirements:

* The application must be a console program
* The application is expected to run on a Linux environment
* The application is expected to be distributed as a compiled executable
* The application must be configured via configuration files containing the configuration file options
* The application must have a CLI as per the CLI options
* The application runs with root privileges
* Backups must be able to be saved to a local disk 
* Backups must be able to be stored to a remote server. 
* Backups must be able to be restored to their original location
* It is enough to have 1-2 full backups on the local disk.

