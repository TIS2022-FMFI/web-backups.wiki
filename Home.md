# Detailed notes from the first meeting with sponsor :

## 27.9.2022

### Requirements: 
1. 
The basic concept
Create a program that will run via cron at a specific time (user-configurable) which will go through the list of all files on the server recursively and will create backups, saving them as an archive.

2.
The application must be a console program. It will also run through the console.

3.
Backups must be saved to a local disk and at the same time be copied to a remote server. It is enough to have 1-2 full versions on the local disk.

4.
The program must have a list of addresses of sites for backup. Also with the possibility of unique settings for each site. 
(For example, what to include in the backup within a single site, and what not to include. Similar to .gitignore)

5.
The program must work with the configuration file, where it would be possible for example to manage the list of addresses for backups on the basis of requirement number 4.

6.
The program must be able to perform a full restore of the site with the ability to select the version.

7.
The program must create backups incrementally and store several different versions, depending on the time interval. Daily version, weekly, monthly for example. The backup timing must also be configurable.
The program can create more than one full version of a backup. The other versions must be incremental, i.e. include only recent changes compared to the full version.

8.
The program must be secure because it will have root permissions to perform backups.



**Additional Notes**
The sites are on different servers and can vary in size.
Also sites may or may not have a database.

**Examples of sites**
https://dai.fmph.uniba.sk/projects/nico/index.php?title=Welcome 
https://list.fmph.uniba.sk/ 
https://wiki.robotika.sk/robowiki/index.php?title=RoboWiki


## 4.10.2022

**Github:**
* Wrong code in hanoi.c (done)
* Filip is still not as a contributor (done)

**Documentation**
* The need to start to write down and start recording the catalog of requirements
* Requirements From last week have to be edited and split into simplier requirements or simplify them into a general description

**Application**
* It is necessary to create a console program in which the user sets when and which pages should be backed up.
* Pages should be backed up either to the disk or the database. 
* The program will then come to the server to back data up, compare the differences from the last backup and save them to the database/disk on the server and local disk(s)
* there should also be a database, if so, we need to do a sql dump and save the differences to the database/disk again



## 11.10.2022