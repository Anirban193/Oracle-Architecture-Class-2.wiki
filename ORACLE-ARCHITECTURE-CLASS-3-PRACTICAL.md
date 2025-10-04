HOW TO STARTUP A DATABASE ??

THERE ARE THREE PROCEESSES TO STARTUP A DATABASE :---

1.PROCESS NO 1 :-- STARTUP NOMOUNT:

[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been changed from /home/oracle to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat Oct 4 16:33:08 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL>** startup nomount;**
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
SQL> 

 IN THIS MODE/STATE OUR SYSTEM READS THE PARAMETER FILES THAT IS 
THE SP FILE AND P FILE AND ALSO DEFINES THE TOTAL SIZE OF THE SGA,DATABASE BUFFER CACHE AND REDO LOG BUFFER CACHES
AFTER READING THE PARAMETER FILES THE SYSTEM CREATES A BLANK STRUCTURE IN OUR SGA/MEMORY PART

TO STARTUP THE DATABASE IN NO MOUNT STATE EITHER OF THE TWO PARAMETER FILES SHOULD BE PRESENT SPFILE OR PFILE

IF BOTH OF THE FILES ARE MISSING THEN THE DATABASE WILL NOT STARTUP IN NOMOUNT STATE

2.PROCESS NO 2:--MOUNT STATE


**SQL> alter database mount;**

Database altered.

AT THIS MODE/STATE THE CONTROL FILES(HEART OF THE DATABASE) IS READ WHOSE LOCATIONS ARE THERE IN THE PARAMETER FILES.
IF CONTROL FILE IS MISSING/THE LOCATION OF THE CONTROL FILE/CONTROL FILE CANT BE READ OR FOUND OUT THEN IT WILL GIVE ERROR AND THE DATABASE WILL NOT STARTUP FROM MOUNT STATE AND OPEN.
IN MOUNTED STATE IT READS ALL THE METADATA OF ALL DATA FILES, ALL INFORMATIONS REGARDING SCN NUMBERS,BACKUP REPOSITORY AND OTHER INFORMATIONS PRIMARILY THE METADATA OF ALL THE DATA FILES.
IN THIS MOUNTED STATE NO USER CAN LOG IN TO THE DATABASE OR OPEN ANY FILE OR PERFORM ANY KIND OF ACTIVITY IN THIS STATE.
THE DATABASE WILL ONLY OPEN WHEN THE DATAFILES AND ITS METADATA ARE BEING READ BY THE SYSTEM.

3.PROCESS NUMBER 3:-- OPEN MODE:

**SQL> alter database open**;

Database altered.

IN THIS STATE IT STARTS MATCHING THE DATA FILES FROM THE SYSTEM WHOSE METADATA IT HAS READ FROM THR CONTROL FILES.IF IT MATCHES PROPERLY IT WILL OPEN THE DATABASE OTHERWISE IF IT FINDS ANY MISMATCH IT WILL NOT OPEN THE DATABASE.
IT WILL REMAIN TILL MOUNTING STATE ONLY

NOW TO CHECK WHETHER MY DATABASE HAS OPENED AND IT IS IN UP AND RUNNING STATE:--

PHYSCIAL CHECKING:--

[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ ps -ef | grep pmon
oracle   13261     1  0 16:33 ?        00:00:00 ora_pmon_prod
oracle   16042 15922  0 17:08 pts/1    00:00:00 grep --color=auto pmon
[oracle@localhost ~]$ 

CHECKING BY SQLPLUS TOOL

SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
PROD	  READ WRITE

TO FIND OUT THE PHYSICAL LOCATIONS OF ALL THE DATA FILES AFTER OPENING OF THE DATABASE:---

[oracle@localhost ~]$ cd /u01/app/oracle/oradata/PROD/
[oracle@localhost PROD]$ ls -ltr
total 2489344
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 16:56 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 16:56 redo03.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 16:56 users01.dbf
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 17:08 undotbs01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 17:08 system01.dbf
-rw-r-----. 1 oracle oinstall 587210752 Oct  4 17:08 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 17:11 redo01.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 17:11 control01.ctl
[oracle@localhost PROD]$ 

ALL THE ABOVE MENTIONED FILES ARE BINARY FILES.

NOW IF I WANT TO CHECK OUT THE PHYSICAL LOCATION OF MY PARAMETER FILES:

oracle@localhost PROD]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10400
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  4 16:56 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 16:33 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora
[oracle@localhost dbs]$ 

IF I WANT TO SEE THE CONTENTS OF THE PARAMETER FILE

[oracle@localhost dbs]$ vi initprod.ora

rod.__data_transfer_cache_size=0
prod.__db_cache_size=553648128
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=16777216
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=620756992
prod.__sga_target=905969664
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=251658240
prod.__streams_pool_size=0
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
@            
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=prodXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1451m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'

-- INSERT -

                                                                         13,1          80%

BY DEFAULT THE DATABASE IS ALWAYS STARTED WITH SP FILE INSTEAD OF PFILE;


HOW TO KNOW THE NAME OF THE PARAMETER FILE THROUGH WHICH MY DATABASE HAS STARTED


SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora

HOW TO CREATE A PFILE FROM SPFILE;


SQL> create pfile from spfile;

File created.

SQL> 

TO CHECK IT PHYSCIALLY

IN THE LINUX TERMINAL

[oracle@localhost dbs]$ ls -rtl
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  4 16:56 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora
[oracle@localhost dbs]$ 

SUPPOSE I DONT HAVE MY SPFILE THEN HOW I WILL I CREATE A SPFILE FORM PFILE:

RENAMIMG THE SPFILE SO THAT WHEN I SHUTDOWN MY DATABASE AND RESTART IT ,IT WILL NOT READ THE SPFILE AS A ORIGINAL ONE IN NOMOUNT STATE

[oracle@localhost dbs]$ mv spfileprod.ora spfileprod.ora_bkp
[oracle@localhost dbs]$ ls -rtl
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora_bkp
-rw-rw----. 1 oracle oinstall     1544 Oct  4 16:56 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora
[oracle@localhost dbs]$ 

RECHRCKING FOR CONFIRMNG THE PARAMETER FILE THROUGH WHICH MY DATABASE HAS STARTED;

SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora

NOW SHUTTING DOWN THE DATABASE;

						 /dbhome_1/dbs/spfileprod.ora
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.

STARTINGG UP THE DATABASE AGAIN

SQL> 
SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string
SQL> 

NOW SINCE THE VALUE COLUMN IS NULL HENCE IT CLEARLY SHOWS THAT THE DATABASE HAS STARTED WITH PFILE;

SQL> show parameter files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/PROD/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/PROD/contro
						 l02.ctl
db_files			     integer	 200
filesystemio_options		     string	 none
session_max_open_files		     integer	 10
SQL> 

SQL> create spfile from pfile;

File created.

TO CHECK IT PHYSICALLY

[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ls -rtl
total 10404
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  4 17:40 hc_prod.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  4 17:43 spfileprod.ora
[oracle@localhost dbs]$ 

SHUTTING DOWN THE DATABASE AGAIN TO CONFIRM WHETHER THE SPFILE IS WORKING PROPERLY OR NOT;

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.

RESTARTING THE DATABASE AGAIN;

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
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> 
DATABASE IS NOW STARTED WITH SPFILE;

NOW SUPPOSE I DONT HAVE BOTH THE PARAMETER FILES IN ANY RARE ACCIDENTAL CASE 
THEN WHAT TO DO;;

RENAMING THE PFILE AND REMOVING THE SPFILE FROM THEIR PHYSICAL LOCATION;

[oracle@localhost dbs]$ mv initprod.ora initprod.ora_bkp
[oracle@localhost dbs]$ rm spfileprod.ora
[oracle@localhost dbs]$ ls -ltr
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-rw----. 1 oracle oinstall     1544 Oct  4 17:47 hc_prod.dat
[oracle@localhost dbs]$ 

NOW I DONT HAVE ANY PARAMETER FILE

NOW IN THIS CASE IF ANY SHUTDOWN HAPPENS THEN MY DATABASE WILL NOT START AGAIN DURING NEST STARTUP.

HENCE BEFORE SHUTTING DOWN THE DATABASE WE SHOULD CHECK BY WHICH PARAMETER FILE MY DATABASE HAS STARTED

HENCE AGAIN

SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> 

SQL> create pfile from memory;

File created.

TO CHECK IT PHYSICALLY

-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-rw----. 1 oracle oinstall     1544 Oct  4 17:47 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     3968 Oct  4 17:56 initprod.ora
[oracle@localhost dbs]$ 

NOW IF I REMOVE THE PFILE AND SHUT DOWN THE DATABASE;

[oracle@localhost dbs]$ rm initprod.ora
[oracle@localhost dbs]$ ls -rtl
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-rw----. 1 oracle oinstall     1544 Oct  4 17:47 hc_prod.dat
[oracle@localhost dbs]$ 

SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> 

NOW SUPPOSE I STARTUP THE DATABASE AGAIN

IT WILL IMMEDIATELY PROVIDE ERROR MESSAGE

**SQL> startup**
**ORA-01078: failure in processing system parameters**
**LRM-00109: could not open parameter file '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initprod.ora'**
**SQL> **

NOW I WILL HAVE TO RENAME THE SPFILE TO STARTIP THE ORACLE INSTANCE AGAIN;

[oracle@localhost dbs]$ mv spfileprod.ora_bkp spfileprod.ora
[oracle@localhost dbs]$ ls -rtl
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:34 snapcf_orcl.f
-rw-rw----. 1 oracle oinstall     1544 Oct  3 08:29 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  3 08:29 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 16:44 spfileprod.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-rw----. 1 oracle oinstall     1544 Oct  4 18:01 hc_prod.dat
[oracle@localhost dbs]$ 

NOW RESTARTING THE DATABSE AGAIN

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

TO MANAGE THE DATABASE ORACLE HAS PROVIDED TWO TYPES OF VIEWS

1.STATIC VIEW--- COLLECTS DATA FROM ALL THE DATAFILES,CONTROL FILES,REDO LOG FILES ,ALL FROM PHYSICAL LOCATION
2.DYNAMIC VIEW_--- COLLECTS DATAS MAINLY FROM DATA DIACTONARY
 DYNAMIC VIEWS CAN ALSO BE SEEN IN THE MOUNT STATE OF DATA BASE ALSO
 STATIC VIEWS CAN ONLY BE SEEN IN THE OPEN STATE OF THE DATA BASE,NOT IN THE MOUNT STATE

NOW IF I WANT TO SEE THE STATUS OF THE VIEWS IN MY SERVER IN WHICH MY ORACLE DATABASE IS RUNNING

SQL> desc dict
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 TABLE_NAME					    VARCHAR2(128)
 COMMENTS					    VARCHAR2(4000)

SQL> select table_name from dict;

TABLE_NAME
--------------------------------------------------------------------------------
CDB_KGLLOCK
CDB_LOCK
CDB_LOCK_INTERNAL
CDB_DML_LOCKS
CDB_DDL_LOCKS
CDB_WAITERS
CDB_BLOCKERS
CDB_TABLES
CDB_OBJECT_TABLES
CDB_ALL_TABLES
CDB_PROPERTIES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CATALOG
CDB_OBJECTS
CDB_OBJECTS_AE
CDB_INVALID_OBJECTS
CDB_EDITIONING_VIEWS
CDB_EDITIONING_VIEWS_AE
CDB_EDITIONING_VIEW_COLS
CDB_EDITIONING_VIEW_COLS_AE
CDB_EDITIONS
CDB_EDITION_COMMENTS
CDB_EDITIONED_TYPES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RESUMABLE
CDB_INDEXES
CDB_IND_COLUMNS_V$
CDB_IND_COLUMNS
CDB_IND_EXPRESSIONS
CDB_JOIN_IND_COLUMNS
CDB_LOBS
CDB_ROLLBACK_SEGS
CDB_SEQUENCES
CDB_SYNONYMS
CDB_CLUSTERS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CLU_COLUMNS
CDB_CLUSTER_HASH_EXPRESSIONS
CDB_COL_PRIVS
CDB_ROLE_PRIVS
CDB_TAB_PRIVS
CDB_TAB_COMMENTS
CDB_VIEWS
CDB_VIEWS_AE
CDB_CONSTRAINTS
CDB_UNUSED_COL_TABS
CDB_PARTIAL_DROP_TABS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CONS_COLUMNS
CDB_LOG_GROUP_COLUMNS
CDB_COL_COMMENTS
CDB_ENCRYPTED_COLUMNS
CDB_TAB_COLS_V$
CDB_TAB_COLS
CDB_TAB_COLUMNS
CDB_LOG_GROUPS
CDB_UPDATABLE_COLUMNS
CDB_TAB_IDENTITY_COLS
CDB_PDBS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_PDB_HISTORY
CDB_CONTAINER_DATA
CDB_LOCAL_ADMIN_PRIVS
CDB_PDB_SAVED_STATES
CDB_LOCKDOWN_PROFILES
CDB_PDB_SNAPSHOTS
CDB_PDB_SNAPSHOTFILE
CDB_CONNECTION_TESTS
CDB_LIBRARIES
CDB_PROCEDURES
CDB_STORED_SETTINGS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_PLSQL_OBJECT_SETTINGS
CDB_ARGUMENTS
CDB_ASSEMBLIES
CDB_IDENTIFIERS
CDB_STATEMENTS
CDB_PLSQL_TYPES
CDB_PLSQL_COLL_TYPES
CDB_PLSQL_TYPE_ATTRS
CDB_DB_LINKS
CDB_RECYCLEBIN
CDB_SQL_TRANSLATION_PROFILES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SQL_TRANSLATIONS
CDB_ERROR_TRANSLATIONS
CDB_OBJECT_USAGE
CDB_2PC_PENDING
CDB_2PC_NEIGHBORS
CDB_PROFILES
CDB_USERS
CDB_DIGEST_VERIFIERS
CDB_SERVICES
CDB_OBJ_AUDIT_OPTS
CDB_STMT_AUDIT_OPTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_PRIV_AUDIT_OPTS
CDB_AUDIT_TRAIL
CDB_AUDIT_SESSION
CDB_AUDIT_STATEMENT
CDB_AUDIT_OBJECT
CDB_AUDIT_EXISTS
CDB_ROLES
CDB_SYS_PRIVS
CDB_PROXIES
CDB_CONNECT_ROLE_GRANTEES
CDB_CODE_ROLE_PRIVS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TYPES
CDB_COLL_TYPES
CDB_TYPE_ATTRS
CDB_TYPE_METHODS
CDB_METHOD_PARAMS
CDB_METHOD_RESULTS
CDB_SQLJ_TYPES
CDB_TYPE_VERSIONS
CDB_PENDING_CONV_TABLES
CDB_SQLJ_TYPE_ATTRS
CDB_SQLJ_TYPE_METHODS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_OLDIMAGE_COLUMNS
CDB_NESTED_TABLE_COLS
CDB_DIRECTORIES
CDB_REFS
CDB_NESTED_TABLES
CDB_VARRAYS
CDB_OBJ_COLATTRS
CDB_CONS_OBJ_COLUMNS
CDB_OPERATORS
CDB_OPBINDINGS
CDB_OPANCILLARY

TABLE_NAME
--------------------------------------------------------------------------------
CDB_OPARGUMENTS
CDB_OPERATOR_COMMENTS
CDB_INDEXTYPES
CDB_INDEXTYPE_COMMENTS
CDB_INDEXTYPE_ARRAYTYPES
CDB_INDEXTYPE_OPERATORS
CDB_SECONDARY_OBJECTS
CDB_PART_TABLES
CDB_PART_INDEXES
CDB_PART_KEY_COLUMNS_V$
CDB_PART_KEY_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TAB_PARTITIONS
CDB_IND_PARTITIONS
CDB_TAB_SUBPARTITIONS
CDB_IND_SUBPARTITIONS
CDB_SUBPART_KEY_COLUMNS_V$
CDB_SUBPART_KEY_COLUMNS
CDB_PART_LOBS
CDB_LOB_PARTITIONS
CDB_LOB_SUBPARTITIONS
CDB_SUBPARTITION_TEMPLATES
CDB_LOB_TEMPLATES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_EXP_OBJECTS
CDB_EXP_VERSION
CDB_EXP_FILES
CDB_EXTERNAL_TABLES
CDB_XTERNAL_PART_TABLES
CDB_XTERNAL_TAB_PARTITIONS
CDB_XTERNAL_TAB_SUBPARTITIONS
CDB_EXTERNAL_LOCATIONS
CDB_XTERNAL_LOC_PARTITIONS
CDB_XTERNAL_LOC_SUBPARTITIONS
CDB_MINING_MODELS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_MINING_MODEL_ATTRIBUTES
CDB_MINING_MODEL_SETTINGS
CDB_MINING_MODEL_TABLES
CDB_MINING_MODEL_VIEWS
CDB_MINING_MODEL_PARTITIONS
CDB_MINING_MODEL_XFORMS
CDB_CLUSTERING_TABLES
CDB_CLUSTERING_KEYS
CDB_CLUSTERING_DIMENSIONS
CDB_CLUSTERING_JOINS
CDB_ATTRIBUTE_DIM_ORDER_ATTRS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ATTRIBUTE_DIM_CLASS
CDB_ATTRIBUTE_DIM_ATTR_CLASS
CDB_ATTRIBUTE_DIM_LVL_CLASS
CDB_HIER_CLASS
CDB_ANALYTIC_VIEW_LEVELS
CDB_ANALYTIC_VIEW_LVLGRPS
CDB_ANALYTIC_VIEW_ATTR_CLASS
CDB_ANALYTIC_VIEW_HIER_CLASS
CDB_ANALYTIC_VIEW_LEVEL_CLASS
CDB_HIER_HIER_ATTR_CLASS
CDB_HIER_HIER_ATTRIBUTES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ANALYTIC_VIEW_CLASS
CDB_ANALYTIC_VIEW_MEAS_CLASS
CDB_ANALYTIC_VIEW_DIM_CLASS
CDB_ATTRIBUTE_DIMENSIONS
CDB_ATTRIBUTE_DIM_ATTRS
CDB_ATTRIBUTE_DIM_TABLES
CDB_ATTRIBUTE_DIM_LEVELS
CDB_HIERARCHIES
CDB_HIER_LEVELS
CDB_HIER_LEVEL_ID_ATTRS
CDB_HIER_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ANALYTIC_VIEWS
CDB_ANALYTIC_VIEW_DIMENSIONS
CDB_ANALYTIC_VIEW_CALC_MEAS
CDB_ANALYTIC_VIEW_BASE_MEAS
CDB_ANALYTIC_VIEW_KEYS
CDB_ANALYTIC_VIEW_HIERS
CDB_ANALYTIC_VIEW_COLUMNS
CDB_ATTRIBUTE_DIM_KEYS
CDB_ATTRIBUTE_DIM_LEVEL_ATTRS
CDB_ATTRIBUTE_DIM_JOIN_PATHS
CDB_HIER_JOIN_PATHS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_PRIVATE_TEMP_TABLES
CDB_SUBPART_COL_STATISTICS
CDB_ASSOCIATIONS
CDB_USTATS
CDB_TAB_MODIFICATIONS
CDB_OPTSTAT_OPERATIONS
CDB_OPTSTAT_OPERATION_TASKS
CDB_AUTO_STAT_EXECUTIONS
CDB_TAB_STATS_HISTORY
CDB_TAB_STAT_PREFS
CDB_TAB_PENDING_STATS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_IND_PENDING_STATS
CDB_DIMENSIONS
CDB_DIM_LEVELS
CDB_DIM_LEVEL_KEY
CDB_DIM_ATTRIBUTES
CDB_DIM_HIERARCHIES
CDB_DIM_CHILD_OF
CDB_DIM_JOIN_KEY
CDB_SUMMARIES
CDB_SUMMARY_AGGREGATES
CDB_SUMMARY_DETAIL_TABLES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SUMMARY_KEYS
CDB_SUMMARY_JOINS
CDB_MVIEW_ANALYSIS
CDB_MVIEW_AGGREGATES
CDB_MVIEW_DETAIL_RELATIONS
CDB_MVIEW_KEYS
CDB_MVIEW_JOINS
CDB_MVIEW_COMMENTS
CDB_REWRITE_EQUIVALENCES
CDB_MVIEW_DETAIL_PARTITION
CDB_MVIEW_DETAIL_SUBPARTITION

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TSTZ_TAB_COLS
CDB_TSTZ_TABLES
CDB_ERRORS
CDB_ERRORS_AE
CDB_SOURCE
CDB_SOURCE_AE
CDB_TRIGGERS
CDB_TRIGGERS_AE
CDB_INTERNAL_TRIGGERS
CDB_TRIGGER_COLS
CDB_DEPENDENCIES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_OBJECT_SIZE
CDB_TRIGGER_ORDERING
CDB_SEGMENTS
CDB_SEGMENTS_OLD
CDB_EXTENTS
CDB_UNDO_EXTENTS
CDB_LMT_USED_EXTENTS
CDB_DMT_USED_EXTENTS
CDB_FREE_SPACE
CDB_LMT_FREE_SPACE
CDB_DMT_FREE_SPACE

TABLE_NAME
--------------------------------------------------------------------------------
CDB_FREE_SPACE_COALESCED_TMP1
CDB_FREE_SPACE_COALESCED_TMP2
CDB_FREE_SPACE_COALESCED_TMP3
CDB_FREE_SPACE_COALESCED_TMP4
CDB_FREE_SPACE_COALESCED_TMP5
CDB_FREE_SPACE_COALESCED_TMP6
CDB_FREE_SPACE_COALESCED
CDB_DATA_FILES
CDB_TABLESPACES
CDB_TEMP_FILES
CDB_TABLESPACE_GROUPS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TABLESPACE_USAGE_METRICS
CDB_AUTO_SEGADV_CTL
CDB_AUTO_SEGADV_SUMMARY
CDB_HEATMAP_TOP_OBJECTS
CDB_HEATMAP_TOP_TABLESPACES
CDB_TS_QUOTAS
CDB_TEMP_FREE_SPACE
CDB_SENSITIVE_DATA
CDB_DISCOVERY_SOURCE
CDB_SENSITIVE_COLUMN_TYPES
CDB_TSDP_POLICY_FEATURE

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TSDP_POLICY_CONDITION
CDB_TSDP_POLICY_PARAMETER
CDB_TSDP_POLICY_TYPE
CDB_TSDP_POLICY_PROTECTION
CDB_TSDP_IMPORT_ERRORS
CDB_ROLLING_DATABASES
CDB_ROLLING_EVENTS
CDB_ROLLING_PARAMETERS
CDB_ROLLING_PLAN
CDB_ROLLING_STATISTICS
CDB_ROLLING_STATUS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RSRC_PLANS
CDB_RSRC_CONSUMER_GROUPS
CDB_RSRC_CATEGORIES
CDB_RSRC_PLAN_DIRECTIVES
CDB_RSRC_CONSUMER_GROUP_PRIVS
CDB_RSRC_MANAGER_SYSTEM_PRIVS
CDB_RSRC_GROUP_MAPPINGS
CDB_RSRC_MAPPING_PRIORITY
CDB_RSRC_STORAGE_POOL_MAPPING
CDB_RSRC_CAPABILITY
CDB_RSRC_INSTANCE_CAPABILITY

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RSRC_IO_CALIBRATE
CDB_CDB_RSRC_PLANS
CDB_CDB_RSRC_PLAN_DIRECTIVES
CDB_FLASHBACK_TXN_STATE
CDB_FLASHBACK_TXN_REPORT
CDB_CONTEXT
CDB_GLOBAL_CONTEXT
CDB_ANALYZE_OBJECTS
CDB_TRANSFORMATIONS
CDB_ATTRIBUTE_TRANSFORMATIONS
CDB_RULE_SETS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RULESETS
CDB_RULES
CDB_RULE_SET_RULES
CDB_EVALUATION_CONTEXTS
CDB_EVALUATION_CONTEXT_TABLES
CDB_EVALUATION_CONTEXT_VARS
CDB_POLICIES
CDB_POLICY_GROUPS
CDB_POLICY_CONTEXTS
CDB_SEC_RELEVANT_COLS
CDB_POLICY_ATTRIBUTES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_APPLICATION_ROLES
CDB_AUDIT_POLICIES
CDB_AUDIT_POLICY_COLUMNS
CDB_FGA_AUDIT_TRAIL
CDB_COMMON_AUDIT_TRAIL
CDB_AUDIT_MGMT_CONFIG_PARAMS
CDB_AUDIT_MGMT_LAST_ARCH_TS
CDB_AUDIT_MGMT_CLEANUP_JOBS
CDB_AUDIT_MGMT_CLEAN_EVENTS
CDB_TSM_SOURCE
CDB_TSM_DESTINATION

TABLE_NAME
--------------------------------------------------------------------------------
CDB_TSM_HISTORY
CDB_CHANGE_NOTIFICATION_REGS
CDB_CQ_NOTIFICATION_QUERIES
CDB_CPOOL_INFO
CDB_SSCR_CAPTURE
CDB_SSCR_RESTORE
CDB_SUBSCR_REGISTRATIONS
CDB_QUEUE_TABLES
CDB_QUEUES
CDB_QUEUE_PUBLISHERS
CDB_AQ_AGENTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_AQ_AGENT_PRIVS
CDB_RESOURCE_INCARNATIONS
CDB_OUTLINES
CDB_OUTLINE_HINTS
CDB_DATAPUMP_JOBS
CDB_DATAPUMP_SESSIONS
CDB_REGISTRY
CDB_SERVER_REGISTRY
CDB_REGISTRY_HIERARCHY
CDB_REGISTRY_LOG
CDB_REGISTRY_HISTORY

TABLE_NAME
--------------------------------------------------------------------------------
CDB_REGISTRY_PROGRESS
CDB_REGISTRY_DEPENDENCIES
CDB_REGISTRY_DATABASE
CDB_REGISTRY_ERROR
CDB_REGISTRY_SCHEMAS
CDB_REGISTRY_BACKPORTS
CDB_FEATURE_USAGE_STATISTICS
CDB_HIGH_WATER_MARK_STATISTICS
CDB_CPU_USAGE_STATISTICS
CDB_ALERT_ARGUMENTS
CDB_AUTOTASK_SCHEDULE_CONTROL

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ENABLED_TRACES
CDB_ENABLED_AGGREGATIONS
CDB_SQL_PROFILES
CDB_SQL_PLAN_BASELINES
CDB_SQL_MANAGEMENT_CONFIG
CDB_SQL_PATCHES
CDB_SQL_QUARANTINE
CDB_LOGMNR_LOG
CDB_LOGMNR_SESSION
CDB_LOGMNR_PROFILE_TABLE_STATS
CDB_LOGMNR_PROFILE_PLSQL_STATS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SUPPLEMENTAL_LOGGING
CDB_USERS_WITH_DEFPWD
CDB_HIST_REPORTS
CDB_HIST_REPORTS_DETAILS
CDB_HIST_REPORTS_TIMEBANDS
CDB_HIST_REPORTS_CONTROL
CDB_SECUREFILE_LOGS
CDB_SECUREFILE_LOG_TABLES
CDB_SECUREFILE_LOG_INSTANCES
CDB_SECUREFILE_LOG_PARTITIONS
CDB_DBFS_HS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_DBFS_HS_PROPERTIES
CDB_DBFS_HS_COMMANDS
CDB_DBFS_HS_FIXED_PROPERTIES
CDB_XS_OBJECTS
CDB_XS_PRINCIPALS
CDB_XS_USERS
CDB_XS_ROLES
CDB_XS_DYNAMIC_ROLES
CDB_XS_EXTERNAL_PRINCIPALS
CDB_XS_ROLE_GRANTS
CDB_XS_PROXY_ROLES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XS_NS_TEMPLATES
CDB_XS_NS_TEMPLATE_ATTRIBUTES
CDB_XS_SECURITY_CLASSES
CDB_XS_SECURITY_CLASS_DEP
CDB_XS_PRIVILEGES
CDB_XS_IMPLIED_PRIVILEGES
CDB_XS_ACLS
CDB_XS_ACES
CDB_XS_POLICIES
CDB_XS_REALM_CONSTRAINTS
CDB_XS_INHERITED_REALMS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XS_ACL_PARAMETERS
CDB_XS_COLUMN_CONSTRAINTS
CDB_XS_APPLIED_POLICIES
CDB_XS_MODIFIED_POLICIES
CDB_XS_SESSIONS
CDB_XS_ACTIVE_SESSIONS
CDB_XS_SESSION_ROLES
CDB_XS_SESSION_NS_ATTRIBUTES
CDB_XS_AUDIT_POLICY_OPTIONS
CDB_XS_ENABLED_AUDIT_POLICIES
CDB_XS_PRIVILEGE_GRANTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_PRIV_CAPTURES
CDB_USED_PRIVS
CDB_USED_SYSPRIVS_PATH
CDB_USED_OBJPRIVS_PATH
CDB_USED_USERPRIVS_PATH
CDB_CHECKED_ROLES_PATH
CDB_USED_SYSPRIVS
CDB_USED_OBJPRIVS
CDB_USED_USERPRIVS
CDB_CHECKED_ROLES
CDB_USED_PUBPRIVS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_UNUSED_PRIVS
CDB_UNUSED_SYSPRIVS_PATH
CDB_UNUSED_SYSPRIVS
CDB_UNUSED_OBJPRIVS_PATH
CDB_UNUSED_OBJPRIVS
CDB_UNUSED_USERPRIVS_PATH
CDB_UNUSED_USERPRIVS
CDB_UNUSED_GRANTS
CDB_REDO_DB
CDB_REDO_LOG
CDB_JSON_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HANG_MANAGER_PARAMETERS
CDB_DB_LINK_SOURCES
CDB_EXTERNAL_SCN_ACTIVITY
CDB_JOINGROUPS
CDB_HIST_DATABASE_INSTANCE
CDB_HIST_SNAPSHOT
CDB_HIST_SNAP_ERROR
CDB_HIST_COLORED_SQL
CDB_HIST_BASELINE_METADATA
CDB_HIST_BASELINE_TEMPLATE
CDB_HIST_WR_CONTROL

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_TABLESPACE
CDB_HIST_DATAFILE
CDB_HIST_FILESTATXS
CDB_HIST_TEMPFILE
CDB_HIST_TEMPSTATXS
CDB_HIST_COMP_IOSTAT
CDB_HIST_SQLSTAT
CDB_HIST_SQLTEXT
CDB_HIST_SQL_SUMMARY
CDB_HIST_SQL_PLAN
CDB_HIST_SQL_BIND_METADATA

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_OPTIMIZER_ENV
CDB_HIST_EVENT_NAME
CDB_HIST_SYSTEM_EVENT
CDB_HIST_CON_SYSTEM_EVENT
CDB_HIST_BG_EVENT_SUMMARY
CDB_HIST_CHANNEL_WAITS
CDB_HIST_WAITSTAT
CDB_HIST_ENQUEUE_STAT
CDB_HIST_LATCH_NAME
CDB_HIST_LATCH
CDB_HIST_LATCH_CHILDREN

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_LATCH_PARENT
CDB_HIST_LATCH_MISSES_SUMMARY
CDB_HIST_EVENT_HISTOGRAM
CDB_HIST_MUTEX_SLEEP
CDB_HIST_LIBRARYCACHE
CDB_HIST_DB_CACHE_ADVICE
CDB_HIST_BUFFER_POOL_STAT
CDB_HIST_ROWCACHE_SUMMARY
CDB_HIST_SGA
CDB_HIST_SGASTAT
CDB_HIST_PGASTAT

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_PROCESS_MEM_SUMMARY
CDB_HIST_RESOURCE_LIMIT
CDB_HIST_SHARED_POOL_ADVICE
CDB_HIST_STREAMS_POOL_ADVICE
CDB_HIST_SQL_WORKAREA_HSTGRM
CDB_HIST_PGA_TARGET_ADVICE
CDB_HIST_SGA_TARGET_ADVICE
CDB_HIST_MEMORY_TARGET_ADVICE
CDB_HIST_MEMORY_RESIZE_OPS
CDB_HIST_INSTANCE_RECOVERY
CDB_HIST_RECOVERY_PROGRESS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_JAVA_POOL_ADVICE
CDB_HIST_THREAD
CDB_HIST_STAT_NAME
CDB_HIST_SYSSTAT
CDB_HIST_CON_SYSSTAT
CDB_HIST_SYS_TIME_MODEL
CDB_HIST_CON_SYS_TIME_MODEL
CDB_HIST_OSSTAT_NAME
CDB_HIST_OSSTAT
CDB_HIST_PARAMETER_NAME
CDB_HIST_PARAMETER

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_MVPARAMETER
CDB_HIST_UNDOSTAT
CDB_HIST_SEG_STAT
CDB_HIST_SEG_STAT_OBJ
CDB_HIST_METRIC_NAME
CDB_HIST_SYSMETRIC_HISTORY
CDB_HIST_SYSMETRIC_SUMMARY
CDB_HIST_CON_SYSMETRIC_HIST
CDB_HIST_CON_SYSMETRIC_SUMM
CDB_HIST_SESSMETRIC_HISTORY
CDB_HIST_FILEMETRIC_HISTORY

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_WAITCLASSMET_HISTORY
CDB_HIST_DLM_MISC
CDB_HIST_CR_BLOCK_SERVER
CDB_HIST_CURRENT_BLOCK_SERVER
CDB_HIST_INST_CACHE_TRANSFER
CDB_HIST_PLAN_OPERATION_NAME
CDB_HIST_PLAN_OPTION_NAME
CDB_HIST_SQLCOMMAND_NAME
CDB_HIST_TOPLEVELCALL_NAME
CDB_HIST_ACTIVE_SESS_HISTORY
CDB_HIST_ASH_SNAPSHOT

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_TABLESPACE_STAT
CDB_HIST_LOG
CDB_HIST_MTTR_TARGET_ADVICE
CDB_HIST_TBSPC_SPACE_USAGE
CDB_HIST_SERVICE_NAME
CDB_HIST_SERVICE_STAT
CDB_HIST_SERVICE_WAIT_CLASS
CDB_HIST_SESS_TIME_STATS
CDB_HIST_STREAMS_CAPTURE
CDB_HIST_CAPTURE
CDB_HIST_STREAMS_APPLY_SUM

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_APPLY_SUMMARY
CDB_HIST_BUFFERED_QUEUES
CDB_HIST_BUFFERED_SUBSCRIBERS
CDB_HIST_RULE_SET
CDB_HIST_PERSISTENT_QUEUES
CDB_HIST_PERSISTENT_SUBS
CDB_HIST_SESS_SGA_STATS
CDB_HIST_REPLICATION_TBL_STATS
CDB_HIST_REPLICATION_TXN_STATS
CDB_HIST_IOSTAT_FUNCTION
CDB_HIST_IOSTAT_FUNCTION_NAME

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_IOSTAT_FILETYPE
CDB_HIST_IOSTAT_FILETYPE_NAME
CDB_HIST_IOSTAT_DETAIL
CDB_HIST_RSRC_CONSUMER_GROUP
CDB_HIST_RSRC_PLAN
CDB_HIST_RSRC_METRIC
CDB_HIST_RSRC_PDB_METRIC
CDB_HIST_CLUSTER_INTERCON
CDB_HIST_MEM_DYNAMIC_COMP
CDB_HIST_IC_CLIENT_STATS
CDB_HIST_IC_DEVICE_STATS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_INTERCONNECT_PINGS
CDB_HIST_DISPATCHER
CDB_HIST_SHARED_SERVER_SUMMARY
CDB_HIST_DYN_REMASTER_STATS
CDB_HIST_LMS_STATS
CDB_HIST_PERSISTENT_QMN_CACHE
CDB_HIST_PDB_INSTANCE
CDB_HIST_PDB_IN_SNAP
CDB_HIST_CELL_CONFIG
CDB_HIST_CELL_CONFIG_DETAIL
CDB_HIST_ASM_DISKGROUP

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_ASM_DISKGROUP_STAT
CDB_HIST_ASM_BAD_DISK
CDB_HIST_CELL_NAME
CDB_HIST_CELL_DISKTYPE
CDB_HIST_CELL_DISK_NAME
CDB_HIST_CELL_GLOBAL_SUMMARY
CDB_HIST_CELL_DISK_SUMMARY
CDB_HIST_CELL_METRIC_DESC
CDB_HIST_CELL_IOREASON_NAME
CDB_HIST_CELL_GLOBAL
CDB_HIST_CELL_IOREASON

TABLE_NAME
--------------------------------------------------------------------------------
CDB_HIST_CELL_DB
CDB_HIST_CELL_OPEN_ALERTS
CDB_HIST_IM_SEG_STAT
CDB_HIST_IM_SEG_STAT_OBJ
CDB_HIST_WR_SETTINGS
CDB_HIST_PROCESS_WAITTIME
CDB_HIST_ASM_DISK_STAT_SUMMARY
CDB_HIST_TABLE_SETTINGS
CDB_SCHEDULER_PROGRAMS
CDB_SCHEDULER_DESTS
CDB_SCHEDULER_EXTERNAL_DESTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SCHEDULER_DB_DESTS
CDB_SCHEDULER_JOB_DESTS
CDB_SCHEDULER_JOBS
CDB_SCHEDULER_JOB_ROLES
CDB_SCHEDULER_JOB_CLASSES
CDB_SCHEDULER_WINDOWS
CDB_SCHEDULER_PROGRAM_ARGS
CDB_SCHEDULER_JOB_ARGS
CDB_SCHEDULER_JOB_LOG
CDB_SCHEDULER_JOB_RUN_DETAILS
CDB_SCHEDULER_WINDOW_LOG

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SCHEDULER_WINDOW_DETAILS
CDB_SCHEDULER_WINDOW_GROUPS
CDB_SCHEDULER_WINGROUP_MEMBERS
CDB_SCHEDULER_GROUP_MEMBERS
CDB_SCHEDULER_GROUPS
CDB_SCHEDULER_SCHEDULES
CDB_SCHEDULER_RUNNING_JOBS
CDB_SCHEDULER_REMOTE_DATABASES
CDB_SCHEDULER_REMOTE_JOBSTATE
CDB_SCHEDULER_GLOBAL_ATTRIBUTE
CDB_SCHEDULER_CHAINS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SCHEDULER_CHAIN_RULES
CDB_SCHEDULER_CHAIN_STEPS
CDB_SCHEDULER_RUNNING_CHAINS
CDB_SCHEDULER_CREDENTIALS
CDB_SCHEDULER_FILE_WATCHERS
CDB_SCHEDULER_NOTIFICATIONS
CDB_SCHEDULER_RESOURCES
CDB_SCHEDULER_RSC_CONSTRAINTS
CDB_SCHEDULER_INCOMPATS
CDB_SCHEDULER_INCOMPAT_MEMBER
CDB_JOBS_RUNNING

TABLE_NAME
--------------------------------------------------------------------------------
CDB_JOBS
CDB_SNAPSHOTS
CDB_SNAPSHOT_LOGS
CDB_RCHILD
CDB_RGROUP
CDB_REFRESH
CDB_REFRESH_CHILDREN
CDB_REGISTERED_SNAPSHOTS
CDB_MVIEWS
CDB_MVIEW_REFRESH_TIMES
CDB_MVIEW_LOGS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_BASE_TABLE_MVIEWS
CDB_REGISTERED_MVIEWS
CDB_MVIEW_LOG_FILTER_COLS
CDB_ZONEMAPS
CDB_ZONEMAP_MEASURES
CDB_REDEFINITION_OBJECTS
CDB_REDEFINITION_ERRORS
CDB_REDEFINITION_STATUS
CDB_SR_GRP_STATUS_ALL
CDB_SR_GRP_STATUS
CDB_SR_OBJ_STATUS_ALL

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SR_OBJ_STATUS
CDB_SR_OBJ_ALL
CDB_SR_OBJ
CDB_SR_STLOG_EXCEPTIONS
CDB_SR_STLOG_STATS
CDB_SR_PARTN_OPS
CDB_WARNING_SETTINGS
CDB_APPLICATIONS
CDB_APP_PATCHES
CDB_APP_VERSIONS
CDB_APP_STATEMENTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_APP_ERRORS
CDB_APP_PDB_STATUS
CDB_SQL_PLAN_DIRECTIVES
CDB_SQL_PLAN_DIR_OBJECTS
CDB_TAB_COL_STATISTICS
CDB_PART_COL_STATISTICS
CDB_STAT_EXTENSIONS
CDB_TAB_STATISTICS
CDB_IND_STATISTICS
CDB_TAB_HISTOGRAMS
CDB_PART_HISTOGRAMS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SUBPART_HISTOGRAMS
CDB_COL_PENDING_STATS
CDB_TAB_HISTGRM_PENDING_STATS
CDB_EXPRESSION_STATISTICS
CDB_PENDING_TRANSACTIONS
CDB_AWS
CDB_AW_PS
CDB_CUBES
CDB_CUBE_SUB_PARTITION_LEVELS
CDB_CUBE_DIMENSIONALITY
CDB_CUBE_MEASURES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CUBE_DIMENSIONS
CDB_CUBE_HIERARCHIES
CDB_CUBE_HIER_LEVELS
CDB_CUBE_DIM_LEVELS
CDB_CUBE_ATTRIBUTES
CDB_CUBE_ATTR_VISIBILITY
CDB_CUBE_DIM_MODELS
CDB_CUBE_CALCULATED_MEMBERS
CDB_CUBE_VIEWS
CDB_CUBE_VIEW_COLUMNS
CDB_CUBE_DIM_VIEWS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CUBE_DIM_VIEW_COLUMNS
CDB_CUBE_HIER_VIEWS
CDB_CUBE_HIER_VIEW_COLUMNS
CDB_MEASURE_FOLDERS
CDB_MEASURE_FOLDER_CONTENTS
CDB_MEASURE_FOLDER_SUBFOLDERS
CDB_CUBE_BUILD_PROCESSES
CDB_CUBE_MAPPINGS
CDB_CUBE_MEAS_MAPPINGS
CDB_CUBE_DIMNL_MAPPINGS
CDB_CUBE_DIM_MAPPINGS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_CUBE_ATTR_MAPPINGS
CDB_CUBE_DESCRIPTIONS
CDB_CUBE_CLASSIFICATIONS
CDB_CUBE_ATTR_UNIQUE_KEYS
CDB_CUBE_NAMED_BUILD_SPECS
CDB_METADATA_PROPERTIES
CDB_CUBE_DEPENDENCIES
CDB_QUEUE_SUBSCRIBERS
CDB_ADVISOR_DEFINITIONS
CDB_ADVISOR_COMMANDS
CDB_ADVISOR_OBJECT_TYPES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ADVISOR_USAGE
CDB_ADVISOR_EXECUTION_TYPES
CDB_ADVISOR_TASKS
CDB_ADVISOR_TEMPLATES
CDB_ADVISOR_LOG
CDB_ADVISOR_DEF_PARAMETERS
CDB_ADVISOR_PARAMETERS
CDB_ADVISOR_PARAMETERS_PROJ
CDB_ADVISOR_EXECUTIONS
CDB_ADVISOR_EXEC_PARAMETERS
CDB_ADVISOR_OBJECTS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ADVISOR_FINDINGS
CDB_ADVISOR_FDG_BREAKDOWN
CDB_ADVISOR_RECOMMENDATIONS
CDB_ADVISOR_ACTIONS
CDB_ADVISOR_RATIONALE
CDB_ADVISOR_DIR_DEFINITIONS
CDB_ADVISOR_DIR_INSTANCES
CDB_ADVISOR_DIR_TASK_INST
CDB_ADVISOR_JOURNAL
CDB_ADVISOR_FINDING_NAMES
CDB_ADVISOR_SQLSTATS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ADVISOR_SQLPLANS
CDB_ADDM_TASKS
CDB_ADDM_INSTANCES
CDB_ADDM_FINDINGS
CDB_ADDM_FDG_BREAKDOWN
CDB_ADDM_SYSTEM_DIRECTIVES
CDB_ADDM_TASK_DIRECTIVES
CDB_CREDENTIALS
CDB_QUEUE_SCHEDULES
CDB_XDS_ACL_REFRESH
CDB_XDS_ACL_REFSTAT

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XDS_LATEST_ACL_REFSTAT
CDB_LOGMNR_PURGED_LOG
CDB_LOGSTDBY_UNSUPPORTED_TABLE
CDB_LOGSTDBY_UNSUPPORTED
CDB_ROLLING_UNSUPPORTED
CDB_LOGSTDBY_NOT_UNIQUE
CDB_LOGSTDBY_PARAMETERS
CDB_LOGSTDBY_PROGRESS
CDB_LOGSTDBY_LOG
CDB_LOGSTDBY_SKIP_TRANSACTION
CDB_LOGSTDBY_SKIP

TABLE_NAME
--------------------------------------------------------------------------------
CDB_LOGSTDBY_EVENTS
CDB_LOGSTDBY_HISTORY
CDB_LOGSTDBY_EDS_TABLES
CDB_LOGSTDBY_EDS_SUPPORTED
CDB_LOGSTDBY_PLSQL_MAP
CDB_LOGSTDBY_PLSQL_SUPPORT
CDB_PTC_APPLY_PROGRESS
CDB_AUTO_INDEX_EXECUTIONS
CDB_AUTO_INDEX_CONFIG
CDB_AUTO_INDEX_STATISTICS
CDB_AUTO_INDEX_IND_ACTIONS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_AUTO_INDEX_SQL_ACTIONS
CDB_AUTO_INDEX_VERIFICATIONS
CDB_EXPORT_OBJECTS
CDB_EXPORT_PATHS
CDB_OUTSTANDING_ALERTS
CDB_ALERT_HISTORY
CDB_ALERT_HISTORY_DETAIL
CDB_THRESHOLDS
CDB_TABLESPACE_THRESHOLDS
CDB_AUTOTASK_OPERATION
CDB_AUTOTASK_TASK

TABLE_NAME
--------------------------------------------------------------------------------
CDB_AUTOTASK_SCHEDULE
CDB_AUTOTASK_CLIENT_JOB
CDB_AUTOTASK_WINDOW_CLIENTS
CDB_AUTOTASK_WINDOW_HISTORY
CDB_AUTOTASK_CLIENT_HISTORY
CDB_AUTOTASK_JOB_HISTORY
CDB_AUTOTASK_CLIENT
CDB_AUTOTASK_STATUS
CDB_HIST_BASELINE
CDB_HIST_BASELINE_DETAILS
CDB_HIST_SQLBIND

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SQLTUNE_BINDS
CDB_SQLTUNE_STATISTICS
CDB_SQLTUNE_PLANS
CDB_SQLTUNE_RATIONALE_PLAN
CDB_SQLSET
CDB_SQLSET_REFERENCES
CDB_SQLSET_STATEMENTS
CDB_SQLSET_BINDS
CDB_SQLSET_PLANS
CDB_SQL_MONITOR_USAGE
CDB_INDEX_USAGE

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ADVISOR_SQLA_WK_MAP
CDB_ADVISOR_SQLA_WK_SUM
CDB_ADVISOR_SQLA_WK_STMTS
CDB_ADVISOR_SQLA_TABLES
CDB_ADVISOR_SQLA_TABVOL
CDB_ADVISOR_SQLA_COLVOL
CDB_ADVISOR_SQLA_REC_SUM
CDB_ADVISOR_SQLW_SUM
CDB_ADVISOR_SQLW_TEMPLATES
CDB_ADVISOR_SQLW_STMTS
CDB_ADVISOR_SQLW_TABLES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ADVISOR_SQLW_TABVOL
CDB_ADVISOR_SQLW_COLVOL
CDB_ADVISOR_SQLW_PARAMETERS
CDB_ADVISOR_SQLW_JOURNAL
CDB_TUNE_MVIEW
CDB_FLASHBACK_ARCHIVE
CDB_FLASHBACK_ARCHIVE_TS
CDB_FLASHBACK_ARCHIVE_TABLES
CDB_CAPTURE
CDB_STREAMS_SPLIT_MERGE
CDB_STREAMS_SPLIT_MERGE_HIST

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XSTREAM_SPLIT_MERGE
CDB_XSTREAM_SPLIT_MERGE_HIST
CDB_CAPTURE_PARAMETERS
CDB_CAPTURE_PREPARED_DATABASE
CDB_CAPTURE_PREPARED_SCHEMAS
CDB_CAPTURE_PREPARED_TABLES
CDB_SYNC_CAPTURE_PREPARED_TABS
CDB_CAPTURE_EXTRA_ATTRIBUTES
CDB_REGISTERED_ARCHIVED_LOG
CDB_SYNC_CAPTURE
CDB_GG_SUPPORTED_PACKAGES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_GG_PROCEDURE_ANNOTATION
CDB_GG_PROC_OBJECT_EXCLUSION
CDB_GG_SUPPORTED_PROCEDURES
CDB_APPLY
CDB_APPLY_PARAMETERS
CDB_APPLY_INSTANTIATED_OBJECTS
CDB_APPLY_INSTANTIATED_SCHEMAS
CDB_APPLY_INSTANTIATED_GLOBAL
CDB_APPLY_KEY_COLUMNS
CDB_APPLY_CONFLICT_COLUMNS
CDB_APPLY_TABLE_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_APPLY_DML_HANDLERS
CDB_APPLY_PROGRESS
CDB_APPLY_ERROR
CDB_APPLY_ERROR_MESSAGES
CDB_APPLY_ENQUEUE
CDB_APPLY_EXECUTE
CDB_APPLY_SPILL_TXN
CDB_XSTREAM_OUTBOUND
CDB_XSTREAM_OUTBOUND_PROGRESS
CDB_XSTREAM_INBOUND
CDB_XSTREAM_INBOUND_PROGRESS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_GOLDENGATE_INBOUND
CDB_GG_INBOUND_PROGRESS
CDB_STREAMS_STMT_HANDLERS
CDB_XSTREAM_STMT_HANDLERS
CDB_STREAMS_STMTS
CDB_XSTREAM_STMTS
CDB_APPLY_CHANGE_HANDLERS
CDB_APPLY_DML_CONF_HANDLERS
CDB_APPLY_DML_CONF_COLUMNS
CDB_APPLY_HANDLE_COLLISIONS
CDB_APPLY_REPERROR_HANDLERS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_GG_AUTO_CDR_TABLES
CDB_GG_AUTO_CDR_COLUMNS
CDB_GG_AUTO_CDR_COLUMN_GROUPS
CDB_PROPAGATION
CDB_FILE_GROUPS
CDB_FILE_GROUP_VERSIONS
CDB_FILE_GROUP_EXPORT_INFO
CDB_FILE_GROUP_FILES
CDB_FILE_GROUP_TABLESPACES
CDB_FILE_GROUP_TABLES
CDB_STREAMS_TP_DATABASE

TABLE_NAME
--------------------------------------------------------------------------------
CDB_STREAMS_TP_COMPONENT
CDB_STREAMS_TP_COMPONENT_LINK
CDB_STREAMS_TP_COMPONENT_STAT
CDB_STREAMS_TP_PATH_STAT
CDB_STREAMS_TP_PATH_BOTTLENECK
CDB_STREAMS_MESSAGE_CONSUMERS
CDB_STREAMS_GLOBAL_RULES
CDB_STREAMS_SCHEMA_RULES
CDB_STREAMS_TABLE_RULES
CDB_STREAMS_MESSAGE_RULES
CDB_STREAMS_RULES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_SYNC_CAPTURE_TABLES
CDB_XSTREAM_RULES
CDB_GOLDENGATE_RULES
CDB_GOLDENGATE_CONTAINER_RULES
CDB_REPL_DBNAME_MAPPING
CDB_STREAMS_TRANSFORM_FUNCTION
CDB_STREAMS_ADMINISTRATOR
CDB_XSTREAM_ADMINISTRATOR
CDB_STREAMS_TRANSFORMATIONS
CDB_XSTREAM_TRANSFORMATIONS
CDB_STREAMS_RENAME_SCHEMA

TABLE_NAME
--------------------------------------------------------------------------------
CDB_STREAMS_RENAME_TABLE
CDB_STREAMS_DELETE_COLUMN
CDB_STREAMS_KEEP_COLUMNS
CDB_STREAMS_RENAME_COLUMN
CDB_STREAMS_ADD_COLUMN
CDB_RECOVERABLE_SCRIPT
CDB_RECOVERABLE_SCRIPT_HIST
CDB_RECOVERABLE_SCRIPT_PARAMS
CDB_RECOVERABLE_SCRIPT_BLOCKS
CDB_RECOVERABLE_SCRIPT_ERRORS
CDB_GOLDENGATE_PRIVILEGES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_COMPARISON
CDB_COMPARISON_COLUMNS
CDB_COMPARISON_SCAN
CDB_COMPARISON_SCAN_SUMMARY
CDB_COMPARISON_SCAN_VALUES
CDB_COMPARISON_ROW_DIF
CDB_STREAMS_COLUMNS
CDB_STREAMS_UNSUPPORTED
CDB_STREAMS_NEWLY_SUPPORTED
CDB_XSTREAM_OUT_SUPPORT_MODE
CDB_GOLDENGATE_SUPPORT_MODE

TABLE_NAME
--------------------------------------------------------------------------------
CDB_GOLDENGATE_NOT_UNIQUE
CDB_REPLICATION_PROCESS_EVENTS
CDB_PARALLEL_EXECUTE_TASKS
CDB_PARALLEL_EXECUTE_CHUNKS
CDB_WORKLOAD_FILTERS
CDB_WORKLOAD_REPLAY_FILTER_SET
CDB_WORKLOAD_CAPTURES
CDB_WORKLOAD_REPLAYS
CDB_WORKLOAD_DIV_SUMMARY
CDB_WORKLOAD_REPLAY_DIVERGENCE
CDB_WORKLOAD_CONNECTION_MAP

TABLE_NAME
--------------------------------------------------------------------------------
CDB_WORKLOAD_USER_MAP
CDB_WORKLOAD_ACTIVE_USER_MAP
CDB_WORKLOAD_REPLAY_SCHEDULES
CDB_WORKLOAD_SCHEDULE_CAPTURES
CDB_WORKLOAD_SCHEDULE_ORDERING
CDB_WORKLOAD_GROUP_ASSIGNMENTS
CDB_WORKLOAD_REPLAY_CLIENTS
CDB_WORKLOAD_TRACKED_COMMITS
CDB_WORKLOAD_REPLAY_THREAD
CDB_WORKLOAD_SQL_MAP
CDB_WI_JOBS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_WI_TEMPLATES
CDB_WI_STATEMENTS
CDB_WI_OBJECTS
CDB_WI_CAPTURE_FILES
CDB_WI_TEMPLATE_EXECUTIONS
CDB_WI_PATTERNS
CDB_WI_PATTERN_ITEMS
CDB_HEAT_MAP_SEG_HISTOGRAM
CDB_HEAT_MAP_SEGMENT
CDB_ILMPOLICIES
CDB_ILMDATAMOVEMENTPOLICIES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ILMOBJECTS
CDB_ILMTASKS
CDB_ILMEVALUATIONDETAILS
CDB_ILMRESULTS
CDB_ILMPARAMETERS
CDB_COL_USAGE_STATISTICS
CDB_INMEMORY_AIMTASKS
CDB_INMEMORY_AIMTASKDETAILS
CDB_NETWORK_ACLS
CDB_NETWORK_ACL_PRIVILEGES
CDB_HOST_ACLS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_WALLET_ACLS
CDB_HOST_ACES
CDB_WALLET_ACES
CDB_ACL_NAME_MAP
CDB_HIVE_TABLES
CDB_HIVE_COLUMNS
CDB_HIVE_DATABASES
CDB_HIVE_TAB_PARTITIONS
CDB_HIVE_PART_KEY_COLUMNS
CDB_XT_HIVE_TABLES_VALIDATION
CDB_KEEPSIZES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RPP$X$KCCAL
CDB_RPP$X$KCCBS
CDB_RPP$X$KCCBP
CDB_RPP$X$KCCBF
CDB_RPP$X$KCCBL
CDB_RPP$X$KCCBI
CDB_RPP$X$KCCDC
CDB_RPP$X$KCCPD
CDB_RPP$X$KCCPA
CDB_RPP$X$KCCDI
CDB_RPP$X$KCCDI2

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RPP$X$KCCIC
CDB_RPP$X$KCCPDB
CDB_RPP$X$KCPDBINC
CDB_RPP$X$KCCTS
CDB_RPP$X$KCCFE
CDB_RPP$X$KCCFN
CDB_RPP$X$KCVDF
CDB_RPP$X$KCCTF
CDB_RPP$X$KCVFH
CDB_RPP$X$KCVFHTMP
CDB_RPP$X$KCVFHALL

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RPP$X$KCCRT
CDB_RPP$X$KCCLE
CDB_RPP$X$KCCSL
CDB_RPP$X$KCCTIR
CDB_RPP$X$KCCOR
CDB_RPP$X$KCCLH
CDB_RPP$X$KCCPIC
CDB_RPP$X$KCCBLKCOR
CDB_RPP$X$KCCCC
CDB_RPP$X$KCCFC
CDB_RPP$X$KCCRSR

TABLE_NAME
--------------------------------------------------------------------------------
CDB_RPP$X$KCCTKH
CDB_JSON_DATAGUIDES
CDB_JSON_DATAGUIDE_FIELDS
CDB_XML_TABLES
CDB_XML_TAB_COLS
CDB_XML_VIEWS
CDB_XML_VIEW_COLS
CDB_XML_SCHEMAS
CDB_XML_INDEXES
CDB_XML_SCHEMA_IMPORTS
CDB_XML_SCHEMA_INCLUDES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XML_SCHEMA_DEPENDENCY
CDB_XMLSCHEMA_LEVEL_VIEW_DUP
CDB_XMLSCHEMA_LEVEL_VIEW
CDB_XML_SCHEMA_NAMESPACES
CDB_XML_SCHEMA_ELEMENTS
CDB_XML_SCHEMA_SUBSTGRP_MBRS
CDB_XML_SCHEMA_SUBSTGRP_HEAD
CDB_XML_SCHEMA_COMPLEX_TYPES
CDB_XML_SCHEMA_SIMPLE_TYPES
CDB_XML_SCHEMA_ATTRIBUTES
CDB_XML_OUT_OF_LINE_TABLES

TABLE_NAME
--------------------------------------------------------------------------------
CDB_XMLTYPE_COLS
CDB_XML_NESTED_TABLES
CDB_MVREF_STATS_SYS_DEFAULTS
CDB_MVREF_STATS_PARAMS
CDB_MVREF_RUN_STATS
CDB_MVREF_CHANGE_STATS
CDB_MVREF_STMT_STATS
CDB_MVREF_STATS
CDB_REGISTRY_SQLPATCH
CDB_REGISTRY_SQLPATCH_RU_INFO
CDB_EPG_DAD_AUTHORIZATION

TABLE_NAME
--------------------------------------------------------------------------------
CDB_JAVA_CLASSES
CDB_JAVA_LAYOUTS
CDB_JAVA_IMPLEMENTS
CDB_JAVA_INNERS
CDB_JAVA_FIELDS
CDB_JAVA_METHODS
CDB_JAVA_ARGUMENTS
CDB_JAVA_THROWS
CDB_JAVA_DERIVATIONS
CDB_JAVA_RESOLVERS
CDB_JAVA_NCOMPS

TABLE_NAME
--------------------------------------------------------------------------------
CDB_JAVA_COMPILER_OPTIONS
CDB_JAVA_POLICY
CDB_AW_PROP
CDB_AW_OBJ
CDB_DV_STATUS
CDB_ROPP$X$KCCFN
CDB_ROPP$X$KCCOR
CDB_ROPP$X$KCCRSR
CDB_ROPP$X$KCCFE
CDB_ROPP$X$KCCTS
CDB_ROPP$X$KCCBL

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ROPP$X$KCCBI
CDB_ROPP$X$KCCFC
CDB_ROPP$X$KCCBP
CDB_ROPP$X$KCCDI2
CDB_ROPP$X$KCVDF
CDB_ROPP$X$KCVFH
CDB_ROPP$X$KCCAL
CDB_ROPP$X$KCCLE
CDB_ROPP$X$KCCDI
CDB_ROPP$X$KCCLH
CDB_ROPP$X$KCVFHTMP

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ROPP$X$KCCPDB
CDB_ROPP$X$KCCBS
CDB_ROPP$X$KCCCC
CDB_ROPP$X$KCCSL
CDB_ROPP$X$KCPDBINC
CDB_ROPP$X$KCCRT
CDB_ROPP$X$KCCIC
CDB_ROPP$X$KCCBLKCOR
CDB_ROPP$X$KCVFHALL
CDB_ROPP$X$KCCPIC
CDB_ROPP$X$KCCBF

TABLE_NAME
--------------------------------------------------------------------------------
CDB_ROPP$X$KCCTIR
CDB_ROPP$X$KCCTKH
CDB_ROPP$X$KCCPD
CDB_ROPP$X$KCCTF
CDB_ROPP$X$KCCPA
CDB_ROPP$X$KCCDC
DBA_TABLES
DBA_OBJECT_TABLES
DBA_ALL_TABLES
DBA_CATALOG
DBA_OBJECTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_OBJECTS_AE
DBA_EDITIONING_VIEWS
DBA_EDITIONING_VIEWS_AE
DBA_EDITIONING_VIEW_COLS
DBA_EDITIONING_VIEW_COLS_AE
DBA_EDITIONS
DBA_EDITION_COMMENTS
DBA_RESUMABLE
DBA_INDEXES
DBA_IND_COLUMNS
DBA_IND_EXPRESSIONS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_JOIN_IND_COLUMNS
DBA_LOBS
DBA_ROLLBACK_SEGS
DBA_SEQUENCES
DBA_SYNONYMS
DBA_CLUSTERS
DBA_CLU_COLUMNS
DBA_CLUSTER_HASH_EXPRESSIONS
DBA_COL_PRIVS
DBA_ROLE_PRIVS
DBA_TAB_PRIVS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TAB_COMMENTS
DBA_VIEWS
DBA_VIEWS_AE
DBA_CONSTRAINTS
DBA_UNUSED_COL_TABS
DBA_PARTIAL_DROP_TABS
DBA_CONS_COLUMNS
DBA_LOG_GROUP_COLUMNS
DBA_COL_COMMENTS
DBA_ENCRYPTED_COLUMNS
DBA_TAB_COLS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TAB_COLUMNS
DBA_LOG_GROUPS
DBA_UPDATABLE_COLUMNS
DBA_TAB_IDENTITY_COLS
DBA_PDBS
DBA_PDB_HISTORY
DBA_CONTAINER_DATA
DBA_PDB_SAVED_STATES
DBA_LOCKDOWN_PROFILES
DBA_PDB_SNAPSHOTS
DBA_PDB_SNAPSHOTFILE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CONNECTION_TESTS
DBA_LIBRARIES
DBA_PROCEDURES
DBA_STORED_SETTINGS
DBA_PLSQL_OBJECT_SETTINGS
DBA_ARGUMENTS
DBA_ASSEMBLIES
DBA_IDENTIFIERS
DBA_STATEMENTS
DBA_PLSQL_TYPES
DBA_PLSQL_COLL_TYPES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_PLSQL_TYPE_ATTRS
DBA_DB_LINKS
DBA_RECYCLEBIN
DBA_SQL_TRANSLATION_PROFILES
DBA_SQL_TRANSLATIONS
DBA_ERROR_TRANSLATIONS
DBA_OBJECT_USAGE
DBA_2PC_PENDING
DBA_2PC_NEIGHBORS
DBA_PROFILES
DBA_USERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_DIGEST_VERIFIERS
DBA_OBJ_AUDIT_OPTS
DBA_STMT_AUDIT_OPTS
DBA_PRIV_AUDIT_OPTS
DBA_AUDIT_TRAIL
DBA_AUDIT_SESSION
DBA_AUDIT_STATEMENT
DBA_AUDIT_OBJECT
DBA_AUDIT_EXISTS
DBA_ROLES
DBA_SYS_PRIVS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_PROXIES
DBA_CONNECT_ROLE_GRANTEES
DBA_CODE_ROLE_PRIVS
DBA_TYPES
DBA_COLL_TYPES
DBA_TYPE_ATTRS
DBA_TYPE_METHODS
DBA_METHOD_PARAMS
DBA_METHOD_RESULTS
DBA_SQLJ_TYPES
DBA_TYPE_VERSIONS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_PENDING_CONV_TABLES
DBA_SQLJ_TYPE_ATTRS
DBA_SQLJ_TYPE_METHODS
DBA_OLDIMAGE_COLUMNS
DBA_NESTED_TABLE_COLS
DBA_DIRECTORIES
DBA_REFS
DBA_NESTED_TABLES
DBA_VARRAYS
DBA_OBJ_COLATTRS
DBA_CONS_OBJ_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_OPERATORS
DBA_OPBINDINGS
DBA_OPANCILLARY
DBA_OPARGUMENTS
DBA_OPERATOR_COMMENTS
DBA_INDEXTYPES
DBA_INDEXTYPE_COMMENTS
DBA_INDEXTYPE_ARRAYTYPES
DBA_INDEXTYPE_OPERATORS
DBA_SECONDARY_OBJECTS
DBA_EXP_OBJECTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_EXP_VERSION
DBA_EXP_FILES
DBA_EXTERNAL_TABLES
DBA_EXTERNAL_LOCATIONS
DBA_MINING_MODELS
DBA_MINING_MODEL_ATTRIBUTES
DBA_MINING_MODEL_SETTINGS
DBA_MINING_MODEL_TABLES
DBA_MINING_MODEL_VIEWS
DBA_MINING_MODEL_PARTITIONS
DBA_MINING_MODEL_XFORMS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CLUSTERING_TABLES
DBA_CLUSTERING_KEYS
DBA_CLUSTERING_DIMENSIONS
DBA_CLUSTERING_JOINS
DBA_ATTRIBUTE_DIM_ORDER_ATTRS
DBA_ATTRIBUTE_DIM_CLASS
DBA_HIER_CLASS
DBA_ANALYTIC_VIEW_LEVELS
DBA_ANALYTIC_VIEW_LVLGRPS
DBA_ANALYTIC_VIEW_ATTR_CLASS
DBA_ANALYTIC_VIEW_HIER_CLASS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ANALYTIC_VIEW_LEVEL_CLASS
DBA_HIER_HIER_ATTR_CLASS
DBA_HIER_HIER_ATTRIBUTES
DBA_ANALYTIC_VIEW_CLASS
DBA_ANALYTIC_VIEW_MEAS_CLASS
DBA_ANALYTIC_VIEW_DIM_CLASS
DBA_ATTRIBUTE_DIMENSIONS
DBA_ATTRIBUTE_DIM_ATTRS
DBA_ATTRIBUTE_DIM_TABLES
DBA_ATTRIBUTE_DIM_LEVELS
DBA_HIERARCHIES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIER_LEVELS
DBA_HIER_LEVEL_ID_ATTRS
DBA_HIER_COLUMNS
DBA_ANALYTIC_VIEWS
DBA_ANALYTIC_VIEW_DIMENSIONS
DBA_ANALYTIC_VIEW_CALC_MEAS
DBA_ANALYTIC_VIEW_BASE_MEAS
DBA_ANALYTIC_VIEW_KEYS
DBA_ANALYTIC_VIEW_HIERS
DBA_ANALYTIC_VIEW_COLUMNS
DBA_ATTRIBUTE_DIM_LEVEL_ATTRS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ATTRIBUTE_DIM_JOIN_PATHS
DBA_HIER_JOIN_PATHS
DBA_PRIVATE_TEMP_TABLES
DBA_ASSOCIATIONS
DBA_USTATS
DBA_TAB_MODIFICATIONS
DBA_OPTSTAT_OPERATIONS
DBA_OPTSTAT_OPERATION_TASKS
DBA_AUTO_STAT_EXECUTIONS
DBA_TAB_STATS_HISTORY
DBA_TAB_STAT_PREFS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TAB_PENDING_STATS
DBA_IND_PENDING_STATS
DBA_DIMENSIONS
DBA_DIM_LEVELS
DBA_DIM_LEVEL_KEY
DBA_DIM_ATTRIBUTES
DBA_DIM_HIERARCHIES
DBA_DIM_CHILD_OF
DBA_DIM_JOIN_KEY
DBA_SUMMARIES
DBA_MVIEW_ANALYSIS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_MVIEW_AGGREGATES
DBA_MVIEW_DETAIL_RELATIONS
DBA_MVIEW_KEYS
DBA_MVIEW_JOINS
DBA_MVIEW_COMMENTS
DBA_REWRITE_EQUIVALENCES
DBA_MVIEW_DETAIL_PARTITION
DBA_MVIEW_DETAIL_SUBPARTITION
DBA_TSTZ_TAB_COLS
DBA_TSTZ_TABLES
DBA_ERRORS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ERRORS_AE
DBA_SOURCE
DBA_SOURCE_AE
DBA_TRIGGERS
DBA_TRIGGERS_AE
DBA_INTERNAL_TRIGGERS
DBA_TRIGGER_COLS
DBA_DEPENDENCIES
DBA_OBJECT_SIZE
DBA_TRIGGER_ORDERING
DBA_SEGMENTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SEGMENTS_OLD
DBA_EXTENTS
DBA_UNDO_EXTENTS
DBA_LMT_USED_EXTENTS
DBA_DMT_USED_EXTENTS
DBA_FREE_SPACE
DBA_LMT_FREE_SPACE
DBA_DMT_FREE_SPACE
DBA_FREE_SPACE_COALESCED
DBA_DATA_FILES
DBA_TABLESPACES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TEMP_FILES
DBA_TABLESPACE_GROUPS
DBA_TABLESPACE_USAGE_METRICS
DBA_HEATMAP_TOP_OBJECTS
DBA_HEATMAP_TOP_TABLESPACES
DBA_TS_QUOTAS
DBA_TEMP_FREE_SPACE
DBA_SENSITIVE_DATA
DBA_DISCOVERY_SOURCE
DBA_SENSITIVE_COLUMN_TYPES
DBA_TSDP_POLICY_FEATURE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TSDP_POLICY_CONDITION
DBA_TSDP_POLICY_PARAMETER
DBA_TSDP_POLICY_TYPE
DBA_TSDP_POLICY_PROTECTION
DBA_TSDP_IMPORT_ERRORS
DBA_ROLLING_DATABASES
DBA_ROLLING_EVENTS
DBA_ROLLING_PARAMETERS
DBA_ROLLING_PLAN
DBA_ROLLING_STATISTICS
DBA_ROLLING_STATUS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_RSRC_PLANS
DBA_RSRC_CONSUMER_GROUPS
DBA_RSRC_CATEGORIES
DBA_RSRC_PLAN_DIRECTIVES
DBA_RSRC_CONSUMER_GROUP_PRIVS
DBA_RSRC_MANAGER_SYSTEM_PRIVS
DBA_RSRC_GROUP_MAPPINGS
DBA_RSRC_MAPPING_PRIORITY
DBA_RSRC_STORAGE_POOL_MAPPING
DBA_RSRC_CAPABILITY
DBA_RSRC_INSTANCE_CAPABILITY

TABLE_NAME
--------------------------------------------------------------------------------
DBA_RSRC_IO_CALIBRATE
DBA_CDB_RSRC_PLANS
DBA_CDB_RSRC_PLAN_DIRECTIVES
DBA_CONTEXT
DBA_GLOBAL_CONTEXT
DBA_RULE_SETS
DBA_RULESETS
DBA_RULES
DBA_RULE_SET_RULES
DBA_EVALUATION_CONTEXTS
DBA_EVALUATION_CONTEXT_TABLES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_EVALUATION_CONTEXT_VARS
DBA_POLICIES
DBA_POLICY_GROUPS
DBA_POLICY_CONTEXTS
DBA_SEC_RELEVANT_COLS
DBA_POLICY_ATTRIBUTES
DBA_AUDIT_POLICIES
DBA_AUDIT_POLICY_COLUMNS
DBA_FGA_AUDIT_TRAIL
DBA_COMMON_AUDIT_TRAIL
DBA_AUDIT_MGMT_CONFIG_PARAMS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_AUDIT_MGMT_LAST_ARCH_TS
DBA_AUDIT_MGMT_CLEANUP_JOBS
DBA_AUDIT_MGMT_CLEAN_EVENTS
DBA_TSM_SOURCE
DBA_TSM_DESTINATION
DBA_TSM_HISTORY
DBA_CHANGE_NOTIFICATION_REGS
DBA_CQ_NOTIFICATION_QUERIES
DBA_CPOOL_INFO
DBA_SSCR_CAPTURE
DBA_SSCR_RESTORE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SUBSCR_REGISTRATIONS
DBA_QUEUE_TABLES
DBA_QUEUES
DBA_RESOURCE_INCARNATIONS
DBA_OUTLINES
DBA_OUTLINE_HINTS
DBA_DATAPUMP_JOBS
DBA_DATAPUMP_SESSIONS
DBA_FEATURE_USAGE_STATISTICS
DBA_HIGH_WATER_MARK_STATISTICS
DBA_CPU_USAGE_STATISTICS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ALERT_ARGUMENTS
DBA_AUTOTASK_SCHEDULE_CONTROL
DBA_ENABLED_TRACES
DBA_ENABLED_AGGREGATIONS
DBA_SQL_PROFILES
DBA_SQL_PLAN_BASELINES
DBA_SQL_PATCHES
DBA_SUPPLEMENTAL_LOGGING
DBA_USERS_WITH_DEFPWD
DBA_XS_OBJECTS
DBA_XS_PRINCIPALS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XS_USERS
DBA_XS_ROLES
DBA_XS_DYNAMIC_ROLES
DBA_XS_EXTERNAL_PRINCIPALS
DBA_XS_ROLE_GRANTS
DBA_XS_PROXY_ROLES
DBA_XS_NS_TEMPLATES
DBA_XS_NS_TEMPLATE_ATTRIBUTES
DBA_XS_SECURITY_CLASSES
DBA_XS_SECURITY_CLASS_DEP
DBA_XS_PRIVILEGES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XS_IMPLIED_PRIVILEGES
DBA_XS_ACLS
DBA_XS_ACES
DBA_XS_POLICIES
DBA_XS_REALM_CONSTRAINTS
DBA_XS_INHERITED_REALMS
DBA_XS_ACL_PARAMETERS
DBA_XS_COLUMN_CONSTRAINTS
DBA_XS_APPLIED_POLICIES
DBA_XS_MODIFIED_POLICIES
DBA_XS_SESSIONS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XS_ACTIVE_SESSIONS
DBA_XS_SESSION_ROLES
DBA_XS_SESSION_NS_ATTRIBUTES
DBA_XS_AUDIT_POLICY_OPTIONS
DBA_XS_ENABLED_AUDIT_POLICIES
DBA_XS_PRIVILEGE_GRANTS
DBA_JSON_COLUMNS
DBA_APPLICATIONS
DBA_APP_PATCHES
DBA_APP_VERSIONS
DBA_APP_STATEMENTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_APP_ERRORS
DBA_APP_PDB_STATUS
DBA_HANG_MANAGER_PARAMETERS
DBA_DB_LINK_SOURCES
DBA_JOINGROUPS
DBA_IM_EXPRESSIONS
DBA_HIST_DATABASE_INSTANCE
DBA_HIST_SNAPSHOT
DBA_HIST_SNAP_ERROR
DBA_HIST_COLORED_SQL
DBA_HIST_BASELINE_METADATA

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_BASELINE_TEMPLATE
DBA_HIST_WR_CONTROL
DBA_HIST_TABLESPACE
DBA_HIST_DATAFILE
DBA_HIST_FILESTATXS
DBA_HIST_TEMPFILE
DBA_HIST_TEMPSTATXS
DBA_HIST_COMP_IOSTAT
DBA_HIST_SQLSTAT
DBA_HIST_SQLTEXT
DBA_HIST_SQL_SUMMARY

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_SQL_PLAN
DBA_HIST_SQL_BIND_METADATA
DBA_HIST_OPTIMIZER_ENV
DBA_HIST_EVENT_NAME
DBA_HIST_SYSTEM_EVENT
DBA_HIST_CON_SYSTEM_EVENT
DBA_HIST_BG_EVENT_SUMMARY
DBA_HIST_CHANNEL_WAITS
DBA_HIST_WAITSTAT
DBA_HIST_ENQUEUE_STAT
DBA_HIST_LATCH_NAME

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_LATCH
DBA_HIST_LATCH_CHILDREN
DBA_HIST_LATCH_PARENT
DBA_HIST_LATCH_MISSES_SUMMARY
DBA_HIST_EVENT_HISTOGRAM
DBA_HIST_MUTEX_SLEEP
DBA_HIST_LIBRARYCACHE
DBA_HIST_DB_CACHE_ADVICE
DBA_HIST_BUFFER_POOL_STAT
DBA_HIST_ROWCACHE_SUMMARY
DBA_HIST_SGA

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_SGASTAT
DBA_HIST_PGASTAT
DBA_HIST_PROCESS_MEM_SUMMARY
DBA_HIST_RESOURCE_LIMIT
DBA_HIST_SHARED_POOL_ADVICE
DBA_HIST_STREAMS_POOL_ADVICE
DBA_HIST_SQL_WORKAREA_HSTGRM
DBA_HIST_PGA_TARGET_ADVICE
DBA_HIST_SGA_TARGET_ADVICE
DBA_HIST_MEMORY_TARGET_ADVICE
DBA_HIST_MEMORY_RESIZE_OPS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_INSTANCE_RECOVERY
DBA_HIST_RECOVERY_PROGRESS
DBA_HIST_JAVA_POOL_ADVICE
DBA_HIST_THREAD
DBA_HIST_STAT_NAME
DBA_HIST_SYSSTAT
DBA_HIST_CON_SYSSTAT
DBA_HIST_SYS_TIME_MODEL
DBA_HIST_CON_SYS_TIME_MODEL
DBA_HIST_OSSTAT_NAME
DBA_HIST_OSSTAT

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_PARAMETER_NAME
DBA_HIST_PARAMETER
DBA_HIST_MVPARAMETER
DBA_HIST_UNDOSTAT
DBA_HIST_SEG_STAT
DBA_HIST_SEG_STAT_OBJ
DBA_HIST_METRIC_NAME
DBA_HIST_SYSMETRIC_HISTORY
DBA_HIST_SYSMETRIC_SUMMARY
DBA_HIST_CON_SYSMETRIC_HIST
DBA_HIST_CON_SYSMETRIC_SUMM

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_SESSMETRIC_HISTORY
DBA_HIST_FILEMETRIC_HISTORY
DBA_HIST_WAITCLASSMET_HISTORY
DBA_HIST_DLM_MISC
DBA_HIST_CR_BLOCK_SERVER
DBA_HIST_CURRENT_BLOCK_SERVER
DBA_HIST_INST_CACHE_TRANSFER
DBA_HIST_PLAN_OPERATION_NAME
DBA_HIST_PLAN_OPTION_NAME
DBA_HIST_SQLCOMMAND_NAME
DBA_HIST_TOPLEVELCALL_NAME

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_ACTIVE_SESS_HISTORY
DBA_HIST_TABLESPACE_STAT
DBA_HIST_LOG
DBA_HIST_MTTR_TARGET_ADVICE
DBA_HIST_TBSPC_SPACE_USAGE
DBA_HIST_SERVICE_NAME
DBA_HIST_SERVICE_STAT
DBA_HIST_SERVICE_WAIT_CLASS
DBA_HIST_SESS_TIME_STATS
DBA_HIST_STREAMS_CAPTURE
DBA_HIST_CAPTURE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_STREAMS_APPLY_SUM
DBA_HIST_APPLY_SUMMARY
DBA_HIST_BUFFERED_QUEUES
DBA_HIST_BUFFERED_SUBSCRIBERS
DBA_HIST_RULE_SET
DBA_HIST_PERSISTENT_QUEUES
DBA_HIST_PERSISTENT_SUBS
DBA_HIST_SESS_SGA_STATS
DBA_HIST_REPLICATION_TBL_STATS
DBA_HIST_REPLICATION_TXN_STATS
DBA_HIST_IOSTAT_FUNCTION

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_IOSTAT_FUNCTION_NAME
DBA_HIST_IOSTAT_FILETYPE
DBA_HIST_IOSTAT_FILETYPE_NAME
DBA_HIST_IOSTAT_DETAIL
DBA_HIST_RSRC_CONSUMER_GROUP
DBA_HIST_RSRC_PLAN
DBA_HIST_RSRC_METRIC
DBA_HIST_RSRC_PDB_METRIC
DBA_HIST_CLUSTER_INTERCON
DBA_HIST_MEM_DYNAMIC_COMP
DBA_HIST_IC_CLIENT_STATS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_IC_DEVICE_STATS
DBA_HIST_INTERCONNECT_PINGS
DBA_HIST_DISPATCHER
DBA_HIST_SHARED_SERVER_SUMMARY
DBA_HIST_DYN_REMASTER_STATS
DBA_HIST_LMS_STATS
DBA_HIST_PERSISTENT_QMN_CACHE
DBA_HIST_PDB_INSTANCE
DBA_HIST_PDB_IN_SNAP
DBA_HIST_CELL_CONFIG
DBA_HIST_CELL_CONFIG_DETAIL

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_ASM_DISKGROUP
DBA_HIST_ASM_DISKGROUP_STAT
DBA_HIST_ASM_BAD_DISK
DBA_HIST_CELL_NAME
DBA_HIST_CELL_DISKTYPE
DBA_HIST_CELL_DISK_NAME
DBA_HIST_CELL_GLOBAL_SUMMARY
DBA_HIST_CELL_DISK_SUMMARY
DBA_HIST_CELL_METRIC_DESC
DBA_HIST_CELL_IOREASON_NAME
DBA_HIST_CELL_GLOBAL

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_CELL_IOREASON
DBA_HIST_CELL_DB
DBA_HIST_CELL_OPEN_ALERTS
DBA_HIST_IM_SEG_STAT
DBA_HIST_IM_SEG_STAT_OBJ
DBA_HIST_WR_SETTINGS
DBA_HIST_PROCESS_WAITTIME
DBA_HIST_ASM_DISK_STAT_SUMMARY
DBA_HIST_TABLE_SETTINGS
DBA_SCHEDULER_PROGRAMS
DBA_SCHEDULER_DESTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SCHEDULER_EXTERNAL_DESTS
DBA_SCHEDULER_DB_DESTS
DBA_SCHEDULER_JOB_DESTS
DBA_SCHEDULER_JOBS
DBA_SCHEDULER_JOB_ROLES
DBA_SCHEDULER_JOB_CLASSES
DBA_SCHEDULER_WINDOWS
DBA_SCHEDULER_PROGRAM_ARGS
DBA_SCHEDULER_JOB_ARGS
DBA_SCHEDULER_JOB_LOG
DBA_SCHEDULER_JOB_RUN_DETAILS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SCHEDULER_WINDOW_LOG
DBA_SCHEDULER_WINDOW_DETAILS
DBA_SCHEDULER_WINDOW_GROUPS
DBA_SCHEDULER_WINGROUP_MEMBERS
DBA_SCHEDULER_GROUP_MEMBERS
DBA_SCHEDULER_GROUPS
DBA_SCHEDULER_SCHEDULES
DBA_SCHEDULER_REMOTE_DATABASES
DBA_SCHEDULER_REMOTE_JOBSTATE
DBA_SCHEDULER_GLOBAL_ATTRIBUTE
DBA_SCHEDULER_CHAINS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SCHEDULER_CHAIN_RULES
DBA_SCHEDULER_CHAIN_STEPS
DBA_SCHEDULER_RUNNING_CHAINS
DBA_SCHEDULER_CREDENTIALS
DBA_SCHEDULER_FILE_WATCHERS
DBA_SCHEDULER_NOTIFICATIONS
DBA_SCHEDULER_RESOURCES
DBA_SCHEDULER_RSC_CONSTRAINTS
DBA_SCHEDULER_INCOMPATS
DBA_SCHEDULER_INCOMPAT_MEMBER
DBA_JOBS_RUNNING

TABLE_NAME
--------------------------------------------------------------------------------
DBA_JOBS
DBA_SNAPSHOTS
DBA_SNAPSHOT_LOGS
DBA_RCHILD
DBA_RGROUP
DBA_REFRESH
DBA_REFRESH_CHILDREN
DBA_REGISTERED_SNAPSHOTS
DBA_MVIEWS
DBA_MVIEW_REFRESH_TIMES
DBA_MVIEW_LOGS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_BASE_TABLE_MVIEWS
DBA_REGISTERED_MVIEWS
DBA_MVIEW_LOG_FILTER_COLS
DBA_ZONEMAPS
DBA_ZONEMAP_MEASURES
DBA_SR_GRP_STATUS_ALL
DBA_SR_OBJ_STATUS_ALL
DBA_SR_OBJ_ALL
DBA_WARNING_SETTINGS
DBA_SQL_PLAN_DIRECTIVES
DBA_SQL_PLAN_DIR_OBJECTS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TAB_COL_STATISTICS
DBA_STAT_EXTENSIONS
DBA_TAB_STATISTICS
DBA_IND_STATISTICS
DBA_TAB_HISTOGRAMS
DBA_COL_PENDING_STATS
DBA_TAB_HISTGRM_PENDING_STATS
DBA_EXPRESSION_STATISTICS
DBA_PENDING_TRANSACTIONS
DBA_AWS
DBA_AW_PS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CUBES
DBA_CUBE_SUB_PARTITION_LEVELS
DBA_CUBE_DIMENSIONALITY
DBA_CUBE_MEASURES
DBA_CUBE_DIMENSIONS
DBA_CUBE_HIERARCHIES
DBA_CUBE_HIER_LEVELS
DBA_CUBE_DIM_LEVELS
DBA_CUBE_ATTRIBUTES
DBA_CUBE_ATTR_VISIBILITY
DBA_CUBE_DIM_MODELS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CUBE_CALCULATED_MEMBERS
DBA_CUBE_VIEWS
DBA_CUBE_VIEW_COLUMNS
DBA_CUBE_DIM_VIEWS
DBA_CUBE_DIM_VIEW_COLUMNS
DBA_CUBE_HIER_VIEWS
DBA_CUBE_HIER_VIEW_COLUMNS
DBA_MEASURE_FOLDERS
DBA_MEASURE_FOLDER_CONTENTS
DBA_MEASURE_FOLDER_SUBFOLDERS
DBA_CUBE_BUILD_PROCESSES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CUBE_MAPPINGS
DBA_CUBE_MEAS_MAPPINGS
DBA_CUBE_DIMNL_MAPPINGS
DBA_CUBE_DIM_MAPPINGS
DBA_CUBE_ATTR_MAPPINGS
DBA_CUBE_DESCRIPTIONS
DBA_CUBE_CLASSIFICATIONS
DBA_CUBE_ATTR_UNIQUE_KEYS
DBA_CUBE_NAMED_BUILD_SPECS
DBA_METADATA_PROPERTIES
DBA_CUBE_DEPENDENCIES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_QUEUE_SUBSCRIBERS
DBA_CREDENTIALS
DBA_LOGSTDBY_UNSUPPORTED_TABLE
DBA_LOGSTDBY_UNSUPPORTED
DBA_ROLLING_UNSUPPORTED
DBA_LOGSTDBY_NOT_UNIQUE
DBA_LOGSTDBY_PARAMETERS
DBA_LOGSTDBY_PROGRESS
DBA_LOGSTDBY_LOG
DBA_LOGSTDBY_SKIP_TRANSACTION
DBA_LOGSTDBY_SKIP

TABLE_NAME
--------------------------------------------------------------------------------
DBA_LOGSTDBY_EVENTS
DBA_LOGSTDBY_HISTORY
DBA_LOGSTDBY_EDS_TABLES
DBA_LOGSTDBY_EDS_SUPPORTED
DBA_LOGSTDBY_PLSQL_MAP
DBA_LOGSTDBY_PLSQL_SUPPORT
DBA_EXPORT_OBJECTS
DBA_OUTSTANDING_ALERTS
DBA_ALERT_HISTORY
DBA_ALERT_HISTORY_DETAIL
DBA_THRESHOLDS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TABLESPACE_THRESHOLDS
DBA_AUTOTASK_OPERATION
DBA_AUTOTASK_TASK
DBA_AUTOTASK_SCHEDULE
DBA_AUTOTASK_CLIENT_JOB
DBA_AUTOTASK_WINDOW_CLIENTS
DBA_AUTOTASK_WINDOW_HISTORY
DBA_AUTOTASK_CLIENT_HISTORY
DBA_AUTOTASK_JOB_HISTORY
DBA_AUTOTASK_CLIENT
DBA_AUTOTASK_STATUS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_HIST_BASELINE
DBA_HIST_BASELINE_DETAILS
DBA_HIST_SQLBIND
DBA_TUNE_MVIEW
DBA_FLASHBACK_ARCHIVE
DBA_FLASHBACK_ARCHIVE_TS
DBA_FLASHBACK_ARCHIVE_TABLES
DBA_CAPTURE
DBA_STREAMS_SPLIT_MERGE
DBA_STREAMS_SPLIT_MERGE_HIST
DBA_XSTREAM_SPLIT_MERGE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XSTREAM_SPLIT_MERGE_HIST
DBA_CAPTURE_PARAMETERS
DBA_CAPTURE_PREPARED_DATABASE
DBA_CAPTURE_PREPARED_SCHEMAS
DBA_CAPTURE_PREPARED_TABLES
DBA_SYNC_CAPTURE_PREPARED_TABS
DBA_CAPTURE_EXTRA_ATTRIBUTES
DBA_REGISTERED_ARCHIVED_LOG
DBA_SYNC_CAPTURE
DBA_GG_SUPPORTED_PACKAGES
DBA_GG_PROCEDURE_ANNOTATION

TABLE_NAME
--------------------------------------------------------------------------------
DBA_GG_PROC_OBJECT_EXCLUSION
DBA_GG_SUPPORTED_PROCEDURES
DBA_APPLY
DBA_APPLY_PARAMETERS
DBA_APPLY_INSTANTIATED_OBJECTS
DBA_APPLY_INSTANTIATED_SCHEMAS
DBA_APPLY_INSTANTIATED_GLOBAL
DBA_APPLY_KEY_COLUMNS
DBA_APPLY_CONFLICT_COLUMNS
DBA_APPLY_TABLE_COLUMNS
DBA_APPLY_DML_HANDLERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_APPLY_PROGRESS
DBA_APPLY_ERROR
DBA_APPLY_ERROR_MESSAGES
DBA_APPLY_ENQUEUE
DBA_APPLY_EXECUTE
DBA_APPLY_SPILL_TXN
DBA_XSTREAM_OUTBOUND
DBA_XSTREAM_INBOUND
DBA_GOLDENGATE_INBOUND
DBA_APPLY_CHANGE_HANDLERS
DBA_APPLY_DML_CONF_HANDLERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_APPLY_DML_CONF_COLUMNS
DBA_APPLY_HANDLE_COLLISIONS
DBA_APPLY_REPERROR_HANDLERS
DBA_GG_AUTO_CDR_TABLES
DBA_GG_AUTO_CDR_COLUMNS
DBA_GG_AUTO_CDR_COLUMN_GROUPS
DBA_PROPAGATION
DBA_FILE_GROUPS
DBA_FILE_GROUP_VERSIONS
DBA_FILE_GROUP_EXPORT_INFO
DBA_FILE_GROUP_FILES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_FILE_GROUP_TABLESPACES
DBA_FILE_GROUP_TABLES
DBA_STREAMS_TP_DATABASE
DBA_STREAMS_TP_COMPONENT
DBA_STREAMS_TP_COMPONENT_LINK
DBA_STREAMS_TP_COMPONENT_STAT
DBA_STREAMS_TP_PATH_STAT
DBA_STREAMS_TP_PATH_BOTTLENECK
DBA_STREAMS_MESSAGE_CONSUMERS
DBA_STREAMS_GLOBAL_RULES
DBA_STREAMS_SCHEMA_RULES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_STREAMS_TABLE_RULES
DBA_STREAMS_MESSAGE_RULES
DBA_STREAMS_RULES
DBA_SYNC_CAPTURE_TABLES
DBA_XSTREAM_RULES
DBA_GOLDENGATE_RULES
DBA_GOLDENGATE_CONTAINER_RULES
DBA_REPL_DBNAME_MAPPING
DBA_STREAMS_TRANSFORM_FUNCTION
DBA_STREAMS_ADMINISTRATOR
DBA_XSTREAM_ADMINISTRATOR

TABLE_NAME
--------------------------------------------------------------------------------
DBA_STREAMS_TRANSFORMATIONS
DBA_XSTREAM_TRANSFORMATIONS
DBA_STREAMS_RENAME_SCHEMA
DBA_STREAMS_RENAME_TABLE
DBA_STREAMS_DELETE_COLUMN
DBA_STREAMS_KEEP_COLUMNS
DBA_STREAMS_RENAME_COLUMN
DBA_STREAMS_ADD_COLUMN
DBA_RECOVERABLE_SCRIPT
DBA_RECOVERABLE_SCRIPT_HIST
DBA_RECOVERABLE_SCRIPT_PARAMS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_RECOVERABLE_SCRIPT_BLOCKS
DBA_RECOVERABLE_SCRIPT_ERRORS
DBA_GOLDENGATE_PRIVILEGES
DBA_COMPARISON
DBA_COMPARISON_COLUMNS
DBA_COMPARISON_SCAN
DBA_COMPARISON_SCAN_SUMMARY
DBA_COMPARISON_SCAN_VALUES
DBA_COMPARISON_ROW_DIF
DBA_STREAMS_COLUMNS
DBA_STREAMS_UNSUPPORTED

TABLE_NAME
--------------------------------------------------------------------------------
DBA_STREAMS_NEWLY_SUPPORTED
DBA_XSTREAM_OUT_SUPPORT_MODE
DBA_GOLDENGATE_SUPPORT_MODE
DBA_GOLDENGATE_NOT_UNIQUE
DBA_REPLICATION_PROCESS_EVENTS
DBA_HEAT_MAP_SEG_HISTOGRAM
DBA_HEAT_MAP_SEGMENT
DBA_ILMPOLICIES
DBA_ILMDATAMOVEMENTPOLICIES
DBA_ILMOBJECTS
DBA_ILMTASKS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ILMEVALUATIONDETAILS
DBA_ILMRESULTS
DBA_ILMPARAMETERS
DBA_INMEMORY_AIMTASKS
DBA_INMEMORY_AIMTASKDETAILS
DBA_NETWORK_ACLS
DBA_NETWORK_ACL_PRIVILEGES
DBA_HOST_ACLS
DBA_WALLET_ACLS
DBA_HOST_ACES
DBA_WALLET_ACES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ACL_NAME_MAP
DBA_HIVE_TABLES
DBA_HIVE_COLUMNS
DBA_HIVE_DATABASES
DBA_HIVE_TAB_PARTITIONS
DBA_HIVE_PART_KEY_COLUMNS
DBA_XT_HIVE_TABLES_VALIDATION
DBA_XML_TABLES
DBA_XML_TAB_COLS
DBA_XML_VIEWS
DBA_XML_VIEW_COLS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XML_SCHEMAS
DBA_XML_INDEXES
DBA_XML_SCHEMA_IMPORTS
DBA_XML_SCHEMA_INCLUDES
DBA_XML_SCHEMA_DEPENDENCY
DBA_EPG_DAD_AUTHORIZATION
DBA_JAVA_POLICY
DBA_JAVA_CLASSES
DBA_JAVA_LAYOUTS
DBA_JAVA_IMPLEMENTS
DBA_JAVA_INNERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_JAVA_FIELDS
DBA_JAVA_METHODS
DBA_JAVA_ARGUMENTS
DBA_JAVA_THROWS
DBA_JAVA_DERIVATIONS
DBA_JAVA_RESOLVERS
DBA_JAVA_COMPILER_OPTIONS
DBA_AW_PROP
DBA_AW_OBJ
DBA_PARALLEL_EXECUTE_TASKS
DBA_ADVISOR_TEMPLATES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ADVISOR_SQLW_JOURNAL
DBA_UMF_LINK
DBA_ADVISOR_JOURNAL
DBA_ADVISOR_DIR_DEFINITIONS
DBA_ADVISOR_FINDINGS
DBA_JSON_DATAGUIDES
DBA_XML_SCHEMA_SIMPLE_TYPES
DBA_ADVISOR_SQLW_PARAMETERS
DBA_XTERNAL_LOC_PARTITIONS
DBA_PART_COL_STATISTICS
DBA_XMLTYPE_COLS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_COL_USAGE_STATISTICS
DBA_EXTERNAL_SCN_ACTIVITY
DBA_ADDM_TASKS
DBA_ADVISOR_SQLA_WK_STMTS
DBA_XML_SCHEMA_SUBSTGRP_HEAD
DBA_ADDM_SYSTEM_DIRECTIVES
DBA_USED_PRIVS
DBA_HIST_ASH_SNAPSHOT
DBA_LOB_SUBPARTITIONS
DBA_ADVISOR_DIR_TASK_INST
DBA_LOGMNR_PURGED_LOG

TABLE_NAME
--------------------------------------------------------------------------------
DBA_MVREF_STMT_STATS
DBA_AQ_AGENTS
DBA_WORKLOAD_SQL_MAP
DBA_IND_COLUMNS_V$
DBA_SQLSET_BINDS
DBA_SECUREFILE_LOG_INSTANCES
DBA_ADDM_INSTANCES
DBA_XTERNAL_TAB_SUBPARTITIONS
DBA_SQL_MONITOR_USAGE
DBA_USED_SYSPRIVS
DBA_WI_CAPTURE_FILES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SQLSET_PLANS
DBA_DBFS_HS
DBA_HIST_REPORTS_TIMEBANDS
DBA_REGISTRY_DEPENDENCIES
DBA_TAB_SUBPARTITIONS
DBA_XML_NESTED_TABLES
DBA_SQLTUNE_PLANS
DBA_XML_OUT_OF_LINE_TABLES
DBA_ADVISOR_SQLA_REC_SUM
DBA_LOB_PARTITIONS
DBA_REGISTRY_DATABASE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XTERNAL_PART_TABLES
DBA_WORKLOAD_GROUP_ASSIGNMENTS
DBA_ADVISOR_PARAMETERS_PROJ
DBA_AUTO_INDEX_STATISTICS
DBA_WORKLOAD_CONNECTION_MAP
DBA_DML_LOCKS
DBA_TAB_PARTITIONS
DBA_AUTO_INDEX_IND_ACTIONS
DBA_ADVISOR_COMMANDS
DBA_ADVISOR_SQLPLANS
DBA_ADVISOR_USAGE

TABLE_NAME
--------------------------------------------------------------------------------
DBA_QUEUE_SCHEDULES
DBA_UNUSED_USERPRIVS_PATH
DBA_ADVISOR_SQLA_TABVOL
DBA_MVREF_RUN_STATS
DBA_SQLTUNE_RATIONALE_PLAN
DBA_WORKLOAD_REPLAYS
DBA_WORKLOAD_SCHEDULE_ORDERING
DBA_ADVISOR_OBJECT_TYPES
DBA_UNUSED_SYSPRIVS_PATH
DBA_ADVISOR_SQLSTATS
DBA_JSON_VIEW_COLS_COUNT

TABLE_NAME
--------------------------------------------------------------------------------
DBA_WORKLOAD_TRACKED_COMMITS
DBA_ADVISOR_SQLA_WK_SUM
DBA_SQLSET
DBA_PART_TABLES
DBA_ANALYZE_OBJECTS
DBA_SR_STLOG_STATS
DBA_WORKLOAD_REPLAY_DIVERGENCE
DBA_XDS_ACL_REFSTAT
DBA_SECUREFILE_LOGS
DBA_TRANSFORMATIONS
DBA_SR_PARTN_OPS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XDS_LATEST_ACL_REFSTAT
DBA_AUTO_INDEX_CONFIG
DBA_ADVISOR_EXECUTIONS
DBA_SR_OBJ
DBA_UMF_SERVICE
DBA_AUTO_INDEX_SQL_ACTIONS
DBA_LOGMNR_PROFILE_TABLE_STATS
DBA_UNUSED_PRIVS
DBA_LOGMNR_PROFILE_PLSQL_STATS
DBA_INDEX_USAGE
DBA_LOGMNR_LOG

TABLE_NAME
--------------------------------------------------------------------------------
DBA_CHECKED_ROLES_PATH
DBA_ADVISOR_SQLW_COLVOL
DBA_ADVISOR_SQLW_TABLES
DBA_RAT_CAPTURE_SCHEMA_INFO
DBA_ADDM_TASK_DIRECTIVES
DBA_DBFS_HS_FIXED_PROPERTIES
DBA_XML_SCHEMA_ATTRIBUTES
DBA_ADVISOR_EXECUTION_TYPES
DBA_ADVISOR_DEFINITIONS
DBA_LOCK
DBA_SUBPART_KEY_COLUMNS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SUBPARTITION_TEMPLATES
DBA_WI_STATEMENTS
DBA_XMLSCHEMA_LEVEL_VIEW_DUP
DBA_ADVISOR_SQLW_SUM
DBA_WORKLOAD_SCHEDULE_CAPTURES
DBA_HIST_REPORTS_DETAILS
DBA_QUEUE_PUBLISHERS
DBA_XML_SCHEMA_ELEMENTS
DBA_SUBPART_KEY_COLUMNS_V$
DBA_REGISTRY_PROGRESS
DBA_USED_PUBPRIVS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_WORKLOAD_USER_MAP
DBA_MVREF_CHANGE_STATS
DBA_JSON_COLSTORAGE_STATS
DBA_WORKLOAD_FILTERS
DBA_REGISTRY_SCHEMAS
DBA_USED_USERPRIVS
DBA_WI_OBJECTS
DBA_REGISTRY_SQLPATCH_RU_INFO
DBA_SERVER_REGISTRY
DBA_ADVISOR_FINDING_NAMES
DBA_BLOCKERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XML_SCHEMA_SUBSTGRP_MBRS
DBA_XTERNAL_LOC_SUBPARTITIONS
DBA_PRIV_CAPTURES
DBA_LOB_TEMPLATES
DBA_INVALID_OBJECTS
DBA_ADVISOR_OBJECTS
DBA_DV_STATUS
DBA_SUBPART_HISTOGRAMS
DBA_LOGMNR_SESSION
DBA_WORKLOAD_DIV_SUMMARY
DBA_XMLSCHEMA_LEVEL_VIEW

TABLE_NAME
--------------------------------------------------------------------------------
DBA_SQLTUNE_BINDS
DBA_ADVISOR_RECOMMENDATIONS
DBA_UNUSED_OBJPRIVS
DBA_AQ_AGENT_PRIVS
DBA_PART_LOBS
DBA_USED_OBJPRIVS_PATH
DBA_SQLSET_STATEMENTS
DBA_HIST_REPORTS
DBA_XTERNAL_TAB_PARTITIONS
DBA_REDO_DB
DBA_WAITERS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_ADVISOR_SQLW_TABVOL
DBA_JSON_TABLE_COLS_COUNT
DBA_MVREF_STATS_PARAMS
DBA_ADVISOR_EXEC_PARAMETERS
DBA_HIST_REPORTS_CONTROL
DBA_ADVISOR_SQLW_STMTS
DBA_SQLSET_REFERENCES
DBA_UNUSED_OBJPRIVS_PATH
DBA_PART_KEY_COLUMNS_V$
DBA_WORKLOAD_REPLAY_CLIENTS
DBA_REDO_LOG

TABLE_NAME
--------------------------------------------------------------------------------
DBA_PART_HISTOGRAMS
DBA_PART_KEY_COLUMNS
DBA_AUTO_INDEX_VERIFICATIONS
DBA_ADVISOR_DEF_PARAMETERS
DBA_ADVISOR_PARAMETERS
DBA_ADVISOR_RATIONALE
DBA_ADDM_FINDINGS
DBA_UNUSED_USERPRIVS
DBA_REGISTRY_HISTORY
DBA_IND_SUBPARTITIONS
DBA_REGISTRY_LOG

TABLE_NAME
--------------------------------------------------------------------------------
DBA_TAB_COLS_V$
DBA_WORKLOAD_ACTIVE_USER_MAP
DBA_SQLTUNE_STATISTICS
DBA_WORKLOAD_LONG_SQLTEXT
DBA_MVREF_STATS_SYS_DEFAULTS
DBA_SECUREFILE_LOG_TABLES
DBA_ADVISOR_DIR_INSTANCES
DBA_LOCK_INTERNAL
DBA_ADVISOR_SQLA_TABLES
DBA_CHECKED_ROLES
DBA_ADVISOR_LOG

TABLE_NAME
--------------------------------------------------------------------------------
DBA_KGLLOCK
DBA_SR_GRP_STATUS
DBA_EXPORT_PATHS
DBA_DDL_LOCKS
DBA_XDS_ACL_REFRESH
DBA_ADVISOR_FDG_BREAKDOWN
DBA_ADVISOR_TASKS
DBA_WI_TEMPLATE_EXECUTIONS
DBA_ADDM_FDG_BREAKDOWN
DBA_UNUSED_SYSPRIVS
DBA_REGISTRY_HIERARCHY

TABLE_NAME
--------------------------------------------------------------------------------
DBA_WI_PATTERN_ITEMS
DBA_WI_PATTERNS
DBA_UMF_TOPOLOGY
DBA_ATTRIBUTE_TRANSFORMATIONS
DBA_AUTO_INDEX_EXECUTIONS
DBA_IND_PARTITIONS
DBA_UMF_REGISTRATION
DBA_ADVISOR_ACTIONS
DBA_WORKLOAD_REPLAY_FILTER_SET
DBA_ADVISOR_SQLA_COLVOL
DBA_WORKLOAD_CAPTURE_SQLTEXT

TABLE_NAME
--------------------------------------------------------------------------------
DBA_JSON_DATAGUIDE_FIELDS
DBA_WORKLOAD_CAPTURES
DBA_REGISTRY
DBA_SUBPART_COL_STATISTICS
DBA_FLASHBACK_TXN_REPORT
DBA_REGISTRY_BACKPORTS
DBA_WI_TEMPLATES
DBA_DBFS_HS_PROPERTIES
DBA_USED_OBJPRIVS
DBA_USED_USERPRIVS_PATH
DBA_JAVA_NCOMPS

TABLE_NAME
--------------------------------------------------------------------------------
DBA_XML_SCHEMA_COMPLEX_TYPES
DBA_KEEPSIZES
DBA_MVREF_STATS
DBA_REGISTRY_SQLPATCH
DBA_WI_JOBS
DBA_FLASHBACK_TXN_STATE
DBA_ADVISOR_SQLW_TEMPLATES
DBA_SR_OBJ_STATUS
DBA_XML_SCHEMA_NAMESPACES
DBA_DBFS_HS_COMMANDS
DBA_WORKLOAD_REPLAY_SCHEDULES

TABLE_NAME
--------------------------------------------------------------------------------
DBA_UNUSED_GRANTS
DBA_PARALLEL_EXECUTE_CHUNKS
DBA_ADVISOR_SQLA_WK_MAP
DBA_WORKLOAD_REPLAY_THREAD
DBA_USED_SYSPRIVS_PATH
DBA_SECUREFILE_LOG_PARTITIONS
DBA_PART_INDEXES
DBA_REGISTRY_ERROR
ALL_XML_SCHEMAS
ALL_XML_SCHEMAS2
USER_TABLES

TABLE_NAME
--------------------------------------------------------------------------------
USER_OBJECT_TABLES
USER_ALL_TABLES
ALL_TABLES
ALL_OBJECT_TABLES
ALL_ALL_TABLES
USER_CATALOG
ALL_CATALOG
USER_OBJECTS
USER_OBJECTS_AE
ALL_OBJECTS
ALL_OBJECTS_AE

TABLE_NAME
--------------------------------------------------------------------------------
USER_EDITIONING_VIEWS
USER_EDITIONING_VIEWS_AE
ALL_EDITIONING_VIEWS
ALL_EDITIONING_VIEWS_AE
USER_EDITIONING_VIEW_COLS
USER_EDITIONING_VIEW_COLS_AE
ALL_EDITIONING_VIEW_COLS
ALL_EDITIONING_VIEW_COLS_AE
ALL_EDITIONS
ALL_EDITION_COMMENTS
USER_RESUMABLE

TABLE_NAME
--------------------------------------------------------------------------------
USER_INDEXES
ALL_INDEXES
USER_IND_COLUMNS
ALL_IND_COLUMNS
USER_IND_EXPRESSIONS
ALL_IND_EXPRESSIONS
USER_JOIN_IND_COLUMNS
ALL_JOIN_IND_COLUMNS
USER_LOBS
ALL_LOBS
USER_SEQUENCES

TABLE_NAME
--------------------------------------------------------------------------------
ALL_SEQUENCES
USER_SYNONYMS
ALL_SYNONYMS
USER_CLUSTERS
ALL_CLUSTERS
USER_CLU_COLUMNS
USER_CLUSTER_HASH_EXPRESSIONS
ALL_CLUSTER_HASH_EXPRESSIONS
USER_COL_PRIVS
ALL_COL_PRIVS
USER_COL_PRIVS_MADE

TABLE_NAME
--------------------------------------------------------------------------------
ALL_COL_PRIVS_MADE
USER_COL_PRIVS_RECD
ALL_COL_PRIVS_RECD
USER_ROLE_PRIVS
USER_TAB_PRIVS
ALL_TAB_PRIVS
USER_TAB_PRIVS_MADE
ALL_TAB_PRIVS_MADE
USER_TAB_PRIVS_RECD
ALL_TAB_PRIVS_RECD
USER_TAB_COMMENTS

TABLE_NAME
--------------------------------------------------------------------------------
ALL_TAB_COMMENTS
USER_VIEWS
USER_VIEWS_AE
ALL_VIEWS
ALL_VIEWS_AE
USER_CONSTRAINTS
ALL_CONSTRAINTS
USER_UNUSED_COL_TABS
ALL_UNUSED_COL_TABS
USER_PARTIAL_DROP_TABS
ALL_PARTIAL_DROP_TABS

TABLE_NAME
--------------------------------------------------------------------------------
USER_CONS_COLUMNS
ALL_CONS_COLUMNS
USER_LOG_GROUP_COLUMNS
ALL_LOG_GROUP_COLUMNS
USER_COL_COMMENTS
ALL_COL_COMMENTS
ALL_ENCRYPTED_COLUMNS
USER_ENCRYPTED_COLUMNS
USER_TAB_COLS
ALL_TAB_COLS
USER_TAB_COLUMNS

TABLE_NAME
------------------------------------------------------------------------

GV$ARCHIVE_DEST
GV$ARCHIVE_DEST_STATUS
GV$ARCHIVE_GAP
GV$ARCHIVE_PROCESSES

4690 rows selected.

ALL IN TOTAL 4690 VIEWS IN APPROX

NOW TAKING A DYANAMIC VIEW FROM THIS DATABASE;

SQL> select name,open_mode from v$database; DYNAMIC VIEW NAME STARTS WITH **V$;** --TO KONW THE NAME AND STATUS MODE OF MY DATABASE;

NAME	  OPEN_MODE
--------- --------------------
PROD	  READ WRITE

SQL> 

TAKING AN EXAMPLE OF STATIC VIEW; STATIC VIEW NAME STARTS WITH** DBA_;** TO KNOW THE LOCATION OF MY DATA FILES;
SQL> select file_name from dba_data_files;

FILE_NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf

TO GET THE DYNAMIC VIEW OF MY DATAFILES LOCATION;

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf

NOW TO CHECK WHETHER DYNAMIC VIEW CAN BE READ IN MOUNT STATE AND STATIC VIEW CANT BE READ IN MOUNT STATE;

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount;
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size		    8896832 bytes
Variable Size		  989855744 bytes
Database Buffers	  520093696 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> select file_name from dba_data_files;
select file_name from dba_data_files
                      *
ERROR at line 1:
ORA-01219: database or pluggable database not open: queries allowed on fixed
tables or views only

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf

SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
PROD	  MOUNTED

NOW OPENING THE DATABASE;

SQL> alter database open;

Database altered.

SQL> select file_name from dba_data_files;

FILE_NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf

SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf
/u01/app/oracle/oradata/PROD/sysaux01.dbf
/u01/app/oracle/oradata/PROD/undotbs01.dbf
/u01/app/oracle/oradata/PROD/users01.dbf

SQL> select name,open_mode from v$database;

NAME	  OPEN_MODE
--------- --------------------
PROD	  READ WRITE

SQL> 
   




































 











