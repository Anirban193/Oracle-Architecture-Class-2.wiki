IMPORTANCE OF REDOLOG FILE AND CONTROL FILE

**REDOLOG FILE**
***
 IT CONTAINS THE DDL,DCL.DML STATEMENTS;

WHENEVER WE CREATE A DATABASE NORMALLY IT HAS THREE GROUPS CREATED BY DEFAULT IN REDO LOG FILE

**** GROUP 1**** GROUP 2**** GROUP 3

BY DEFAULT THOSE 3 GROUPS HAS GOT TWO MEMBERS EACH

<img width="916" height="395" alt="Screenshot 2025-10-04 185031" src="https://github.com/user-attachments/assets/b0affcac-a588-4f28-8fae-f4d757853334" />

<img width="780" height="490" alt="Screenshot 2025-10-04 185418" src="https://github.com/user-attachments/assets/16f3da08-f70b-4fae-b146-089225685dec" />

THE GROUPS AND THE  MEMBERS ARE CREATED FOR LOG SWITCHING (AUTOMATIC AND MANUAL) LOG SWITCH

DURING MANUAL LOG SWITCH FULL CHECK POINT HAPPENS AND FULL CHECK POINT ALSO HAPPENS IN THE CASE OF SHUTTING DOWN OF DATABASE

THE MEMBERS WHICH STARTS WRITING HAS RWO STATES

1.CURRENT MEMBER
2.ACTIVE MEMBER

WE HAVE TWO VIEWS IN GENERAL 

1.V$LOG
2.V$LOGFILE

SQL> select members,status from v$log;

   MEMBERS STATUS
---------- ----------------
	 1 CURRENT
	 1 INACTIVE
	 1 INACTIVE

SQL> SQL> desc v$logfile
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 GROUP# 					    NUMBER
 STATUS 					    VARCHAR2(7)
 TYPE						    VARCHAR2(7)
 MEMBER 					    VARCHAR2(513)
 IS_RECOVERY_DEST_FILE				    VARCHAR2(3)
 CON_ID 					    NUMBER

SQL> desc v$log;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 GROUP# 					    NUMBER
 THREAD#					    NUMBER
 SEQUENCE#					    NUMBER
 BYTES						    NUMBER
 BLOCKSIZE					    NUMBER
 MEMBERS					    NUMBER
 ARCHIVED					    VARCHAR2(3)
 STATUS 					    VARCHAR2(16)
 FIRST_CHANGE#					    NUMBER
 FIRST_TIME					    DATE
 NEXT_CHANGE#					    NUMBER
 NEXT_TIME					    DATE
 CON_ID 					    NUMBER

TO KNOW HOW MANY GROUPS,MEMBERS,SEQUENCE,ARE THERE IN ANY PARTICULAR GROUP;

SQL> select GROUP#,MEMBERS,SEQUENCE#,STATUS,ARCHIVED from v$log;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC
---------- ---------- ---------- ---------------- ---
	 1	    1	       7 CURRENT	  NO
	 2	    1	       5 INACTIVE	  YES
	 3	    1	       6 INACTIVE	  YES

NOW SAY I WANT TO DO MANUAL LOGSWITCH:

SQL> alter system switch logfile;

System altered.

SQL> select GROUP#,MEMBERS,SEQUENCE#,STATUS,ARCHIVED from v$log;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC
---------- ---------- ---------- ---------------- ---
	 1	    1	       7 INACTIVE	  YES
	 2	    1	       8 CURRENT	  NO
	 3	    1	       6 INACTIVE	  YES

THE SEQUENCE NO IS CHANGED AND THE STATUS OF THE CURRENT,ACTIVE AND INACTIVE MEMBERS ARE ALSO CHANGED

**** NO IF I WANT TO KNOW THE PATH NAME AND THE FILE NAME ALSO THAT WHICH GROUP HAS GOT WHICH FILE AND PATH :

THEN WE HAVE  TO JOIN THE TWO ABPVE MENTIONED VIEWS SUCH AS

SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member from v$log e,v$logfile d where
  2  e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC
---------- ---------- ---------- ---------------- ---
MEMBER
--------------------------------------------------------------------------------
	 3	    1	       6 INACTIVE	  YES
/u01/app/oracle/oradata/PROD/redo03.log

	 2	    1	       8 CURRENT	  NO
/u01/app/oracle/oradata/PROD/redo02.log

	 1	    1	       7 INACTIVE	  YES
/u01/app/oracle/oradata/PROD/redo01.log


SQL> col member for a20
SQL> set line 100 pages 100
SQL> /

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER
---------- ---------- ---------- ---------------- --- --------------------
	 3	    1	       6 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo03.log

	 2	    1	       8 CURRENT	  NO  /u01/app/oracle/orad
						      ata/PROD/redo02.log

	 1	    1	       7 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo01.log

**** HOW T0 CREATE A GROUP MEMBER FOR GROUP 1****

 SO AT FIRST I HAVE TO CREATE A PHYSICAL DIRECTORY WHERE I WILL KEEP MY LOG MEMBER OF GROUP 1;

****oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ cd /u01
[oracle@localhost u01]$ ll
total 0
drwxr-xr-x. 4 oracle oinstall 40 Sep 18 17:33 app
drwxr-xr-x. 2 oracle oinstall  6 Oct  4 20:30 log
[oracle@localhost u01]$ pwd
/u01
[oracle@localhost u01]$ ls -rtl
total 0
drwxr-xr-x. 4 oracle oinstall 40 Sep 18 17:33 app
drwxr-xr-x. 2 oracle oinstall  6 Oct  4 20:30 log
[oracle@localhost u01]$ 

NOW TO CREATE THE MEMBER BY SQLPLUS TOOL;

****SQL> alter database add logfile member '/u01/log/redo01a.log' to group 1;

Database altered.

NOW VERIFYING WHETHER MY GROUP MEMBER IS REALLY CREATED OR NOT;


SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member from v$log e,v$logfile d where
  2  e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER
---------- ---------- ---------- ---------------- --- --------------------
	 3	    1	       6 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo03.log

	 2	    1	       8 CURRENT	  NO  /u01/app/oracle/orad
						      ata/PROD/redo02.log

	 1	    2	       7 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo01.log

	 1	    2	       7 INACTIVE	  YES /u01/log/redo01a.log

IR CAN BE CLEARLY SEEN THAT GROUP 1 HAS NOW GOT 2 MEMBERS.

TO ADD A MEMBER TO GROUP 2 AND GROUP 3.

SQL> alter database add logfile member '/u01/log/redo02a.log' to group 2;

Database altered.

SQL> alter database add logfile member '/u01/log/redo03a.log' to group 3;

Database altered.

SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member from v$log e,v$logfile d where
  2  e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER
---------- ---------- ---------- ---------------- --- --------------------
	 3	    2	       6 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo03.log

	 2	    2	       8 CURRENT	  NO  /u01/app/oracle/orad
						      ata/PROD/redo02.log

	 1	    2	       7 INACTIVE	  YES /u01/app/oracle/orad
						      ata/PROD/redo01.log

	 1	    2	       7 INACTIVE	  YES /u01/log/redo01a.log
	 2	    2	       8 CURRENT	  NO  /u01/log/redo02a.log
	 3	    2	       6 INACTIVE	  YES /u01/log/redo03a.log

6 rows selected.

**** TO SEE THE SIZE OF THE LOG MEMBERS:

SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member,e.bytes /1024/1024 "size in MB"
  2  from v$log e,v$logfile d where e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER		   size in MB
---------- ---------- ---------- ---------------- --- -------------------- ----------
	 3	    2	       6 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo03.log

	 2	    2	       8 CURRENT	  NO  /u01/app/oracle/orad	  200
						      ata/PROD/redo02.log

	 1	    2	       7 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo01.log

	 1	    2	       7 INACTIVE	  YES /u01/log/redo01a.log	  200
	 2	    2	       8 CURRENT	  NO  /u01/log/redo02a.log	  200
	 3	    2	       6 INACTIVE	  YES /u01/log/redo03a.log	  200

6 rows selected

ALL THE MEMBERS OF THE GROUPS WILL HAVE THE SAME SIZE AS THAT OF THE GROUP SIZE.

**** TO CREATE A REDO LOG GROUP WITH 2 MEMBERS AT A TIME:****

SQL> alter database add logfile group 4 ('/u01/app/oracle/oradata/PROD/redo04.log','/u01/log/redo04a.log') size 30M;

Database altered.

SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member,e.bytes /1024/1024 "size in MB"
  2  from v$log e,v$logfile d where e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER		   size in MB
---------- ---------- ---------- ---------------- --- -------------------- ----------
	 3	    2	       6 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo03.log

	 2	    2	       8 CURRENT	  NO  /u01/app/oracle/orad	  200
						      ata/PROD/redo02.log

	 1	    2	       7 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo01.log

	 1	    2	       7 INACTIVE	  YES /u01/log/redo01a.log	  200
	 2	    2	       8 CURRENT	  NO  /u01/log/redo02a.log	  200
	 3	    2	       6 INACTIVE	  YES /u01/log/redo03a.log	  200
	 4	    2	       0 UNUSED 	  YES /u01/app/oracle/orad	   30
						      ata/PROD/redo04.log

	 4	    2	       0 UNUSED 	  YES /u01/log/redo04a.log	   30

8 rows selected.

SQL> alter system switch logfile;

System altered.

SQL> select e.group#,e.members,e.sequence#,e.status,e.archived,d.member,e.bytes /1024/1024 "size in MB"
  2  from v$log e,v$logfile d where e.group#=d.group#;

    GROUP#    MEMBERS  SEQUENCE# STATUS 	  ARC MEMBER		   size in MB
---------- ---------- ---------- ---------------- --- -------------------- ----------
	 3	    2	       6 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo03.log

	 2	    2	       8 ACTIVE 	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo02.log

	 1	    2	       7 INACTIVE	  YES /u01/app/oracle/orad	  200
						      ata/PROD/redo01.log

	 1	    2	       7 INACTIVE	  YES /u01/log/redo01a.log	  200
	 2	    2	       8 ACTIVE 	  YES /u01/log/redo02a.log	  200
	 3	    2	       6 INACTIVE	  YES /u01/log/redo03a.log	  200
	 4	    2	       9 CURRENT	  NO  /u01/app/oracle/orad	   30
						      ata/PROD/redo04.log

	 4	    2	       9 CURRENT	  NO  /u01/log/redo04a.log	   30

8 rows selected.

**** TO CHECK WHETHER THESE FILES ARE CREATED PHYSICALLY OR NOT****

drwxr-xr-x. 4 oracle oinstall 40 Sep 18 17:33 app
drwxr-xr-x. 2 oracle oinstall 82 Oct  4 21:04 log
[oracle@localhost u01]$ ls -l /log
ls: cannot access /log: No such file or directory
[oracle@localhost u01]$ ls -l log
total 645136
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:37 redo01a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:41 redo02a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:42 redo03a.log
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 21:08 redo04a.log
[oracle@localhost u01]$ 

[oracle@localhost u01]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ls -rtl
total 2530308
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 18:28 redo03.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 19:19 redo01.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 19:19 users01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 21:05 redo02.log
-rw-r-----. 1 oracle oinstall 597696512 Oct  4 21:06 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 21:06 system01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 21:09 undotbs01.dbf
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 21:10 redo04.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 21:10 control01.ctl
[oracle@localhost PROD]$ 

**** TO KNOW WHETHER MY DATABASE IS IN ARCHIVE LOG MODE OR NOT:****

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     6
Next log sequence to archive   9
Current log sequence	       9
SQL> 

IF I WANT TO DISABLE THE ARCHIVE LOG MODE THEN I WILL HAVE TO SHUT DOWN THE DATABASE FIRST AND THEN I WILL HAVE TO STARTUP THE DATABASE IN MOUNT MODE;

ANOTHER WAY OF CHECKING WHETHER MY DATABASE IS IN ARCHIVE LOG MODE OR NOT;

SQL> select log_mode from v$database;

LOG_MODE
------------
ARCHIVELOG

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL>     
SQL> startup mount;
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> alter database noarchivelog;

Database altered.

SQL> archive log list;
Database log mode	       No Archive Mode
Automatic archival	       Disabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     6
Current log sequence	       9
SQL> 

SQL> select log_mode from v$database;

LOG_MODE
------------
NOARCHIVELOG

AGAIN FOR ENABLING THE ARCHIVE LOG MODE:

SQL> alter database archivelog;

Database altered.

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     6
Next log sequence to archive   9
Current log sequence	       9
SQL> 


**** CONTROL FILE**** = HEART OF THE DATABASE

TO CHECK THE NUMBER OF EXISTING CONTROL FILES IN OUR DATABASE:

SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl
SQL> 

CURRENTLY WE HAVE TWO CONTROL FILES;

TO CHECK PHYSICALLY WHETHER DO WE HAVE THESE CONTROL FILES IN OUR DATABASE WE HAVE TO CHECK IT THROUGH OUR CLI INTERFACE:

[oracle@localhost PROD]$ pwd
/u01/app/oracle/oradata/PROD
[oracle@localhost PROD]$ ll
total 2530308
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 21:25** control01.ctl**
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 19:19 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 21:05 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 18:28 redo03.log
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 21:17 redo04.log
-rw-r-----. 1 oracle oinstall 597696512 Oct  4 21:17 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 21:17 system01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 21:17 undotbs01.dbf
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 21:17 users01.dbf
[oracle@localhost PROD]$ 
FILE NO 1 IS INSIDE THE DIRECTORY PROD

[oracle@localhost PROD]$ cd /u01/app/oracle/fast_recovery_area/PROD/
[oracle@localhost PROD]$ ll
total 10356
drwxr-x---. 15 oracle oinstall     4096 Oct  4 16:43 archivelog
drwxr-x---.  4 oracle oinstall       42 Oct  4 20:51 autobackup
drwxr-x---.  3 oracle oinstall       24 Sep 22 20:32 backupset
-rw-r-----.  1 oracle oinstall 10600448 Oct  4 21:27 **control02.ctl**
drwxr-x---.  2 oracle oinstall        6 Oct  1 13:37 onlinelog
[oracle@localhost PROD]$ 

THE SECOND FILE IS INSIDE THE FRA DIRECTORY INSIDE PROD.

NOW IF I WANT TO CREATE/MULTIPLEX ONE MORE CONTROL FILE INSIDE THE LOCATION /U01/LOG THEN HOW I WILL DO THAT:

**** CONTROL FILE MULTIPLEXING****

AT FIRST WE HAVE TO CHECK BY WHICH  PARAMETER FILE MY DATABASE HAS STARTED:

						 l02.ctl
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> 

NOW I WILL HAVE TO ADD ONE MORE LOACATION/PATH OF MY CONTROL FILE TO MY DATABASE:

TO ADD THAT THE COMMAND IS

SQL> alter system set control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl','/u01/log/control03.ctl' scope=spfile;

System altered.

THEN WE HAVE TO GO TO THE OTHER CLI TERMINAL FOR COPYING ONE OF THE CONTROL FILE AS THE NEW CONTROL FILE IN /U01/LOG/ LOCATION

[oracle@localhost PROD]$ cp control02.ctl /u01/log/control03.ctl
[oracle@localhost PROD]$ ls -l /u01/log
total 655488
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 21:53 control03.ctl
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:37 redo01a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:41 redo02a.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 20:42 redo03a.log
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 21:17 redo04a.log
[oracle@localhost PROD]$ 

THEN SHUTTING DOWN THE DATABASE:

SQL> shu immediate
ORA-01109: database not open


Database dismounted.
ORACLE instance shut down.

THEN RESTARTING THE DATABASE:

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> 

TO CHECK THE PARAMRTER CONTROL FILES NOW

SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl, /u01/log/control03.ct
						 l
THREE CONTROL FILES ARE NOW CREATED:

NOW IF IM ASKED TO START THE DATABASE WITH PFILE:

THEN AT FIRST I HAVE TO CREATE A PFILE FROM SPFILE:

SQL> create pfile from spfile;

File created.

\[oracle@localhost PROD]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ls -rtl
total 20756
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall 10600448 Oct  4 21:11 snapcf_prod.f
-rw-rw----. 1 oracle oinstall     1544 Oct  4 21:54 hc_prod.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 spfileprod.ora
-rw-r--r--. 1 oracle oinstall     1126 Oct  4 22:01 **initprod.ora**
[oracle@localhost dbs]$ 

MY P FILE ISNOW CREATED FRPM SPFILE

THEN I HAVE TO SHUT DOWN THE DATABASE:


SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> 

THEN I HAVE TO RENAME THE SPFILE:

[oracle@localhost dbs]$ mv spfileprod.ora spfileprod.ora_bkp03-10-25
[oracle@localhost dbs]$ ls -rtl
total 20756
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r-----. 1 oracle oinstall 10600448 Oct  4 21:11 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 **spfileprod.ora_bkp03-10-25**
-rw-r--r--. 1 oracle oinstall     1126 Oct  4 22:01 initprod.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  4 22:05 hc_prod.dat
[oracle@localhost dbs]$ 

NOW WHEN I STARTUP MY DATABASE:

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string
SQL> 

DATABASE STARTED WITH PFILE

NOW IF I WANT TO CREATE ANOTHER CONTROL FILE TO OPEN THE DATABASE WITH PFILE:

THEN AGAIN I HAVE TO SHUT DOWN THE DATABASE;

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> 

AND THEN I HAVE TO OPEN THE NEW CREATED PFILE IN VI EDITOR IN ANOTHER TERMINAL OF CLI

[oracle@localhost dbs]$ vi initprod.ora

*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl','/u01/log/control03.ctl','/u01/app/ctrl/control04.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'

THEN I HAVE TO SAVE AND EXIT;

[oracle@localhost dbs]$ mkdir /u01/app/ctrl
[oracle@localhost dbs]$ cp /u01/app/oracle/oradata/PROD/control01.ctl /u01/app/ctrl/control04.ctl
[oracle@localhost dbs]$ ls -l /u01/app/ctrl
total 10352
-rw-r-----. 1 oracle oinstall 10600448 Oct  4 22:20 control04.ctl
[oracle@localhost dbs]$ 

NOW AGAIN STARTING UP MY DATABASE WITH PFILE:

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string
SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl, /u01/log/control03.ct
						 l, /u01/app/ctrl/control04.ctl

SO MULTIPLEXING OF CONTROL FILE,CREATING SP FILE ,PFILE ,REDO LOG FILE,LOG MEMBER,LOG GROUP DONE.


















































