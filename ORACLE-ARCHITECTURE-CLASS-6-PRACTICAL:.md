[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 11:13:00 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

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
SQL> create spfile from pfile;

File created.

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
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
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> 

SQL> select name from v$tablespace;

NAME
------------------------------
SYSAUX
SYSTEM
UNDOTBS1
USERS
TEMP
DEV
STOCK

7 rows selected.

SQL> desc v$tablespace
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 TS#						    NUMBER
 NAME						    VARCHAR2(30)
 INCLUDED_IN_DATABASE_BACKUP			    VARCHAR2(3)
 BIGFILE					    VARCHAR2(3)
 FLASHBACK_ON					    VARCHAR2(3)
 ENCRYPT_IN_BACKUP				    VARCHAR2(3)
 CON_ID 					    NUMBER

SQL> 

SQL> col file_name for a20
SQL> col tablespace_name for a20
SQL> select file_id,file_name,tablespace_name,online_status from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME      ONLINE_
---------- -------------------- -------------------- -------
	 1 /u01/app/oracle/orad SYSTEM		     SYSTEM
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX		     ONLINE
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1	     ONLINE
	   ata/PROD/undotbs01.d
	   bf

   FILE_ID FILE_NAME		TABLESPACE_NAME      ONLINE_
---------- -------------------- -------------------- -------

	 7 /u01/app/oracle/orad USERS		     ONLINE
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad DEV		     ONLINE
	   ata/PROD/dev01.dbf

	 2 /u01/app/oracle/orad DEV		     ONLINE
	   ata/PROD/dev02.dbf

	 8 /u01/app/oracle/orad DEV		     ONLINE

   FILE_ID FILE_NAME		TABLESPACE_NAME      ONLINE_
---------- -------------------- -------------------- -------
	   ata/PROD/dev03.dbf

	 9 /u01/app/oracle/orad STOCK		     ONLINE
	   ata/PROD/stock01.dbf


8 rows selected.

SQL> 

SQL> alter tablespace dev offline;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,online_status from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME      ONLINE_
---------- -------------------- -------------------- -------
	 1 /u01/app/oracle/orad SYSTEM		     SYSTEM
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX		     ONLINE
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1	     ONLINE
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS		     ONLINE
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad DEV		     OFFLINE
	   ata/PROD/dev01.dbf

	 2 /u01/app/oracle/orad DEV		     OFFLINE
	   ata/PROD/dev02.dbf

	 8 /u01/app/oracle/orad DEV		     OFFLINE
	   ata/PROD/dev03.dbf

	 9 /u01/app/oracle/orad STOCK		     ONLINE
	   ata/PROD/stock01.dbf


8 rows selected.

SQL> alter tablespace dev online;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,online_status from dba_data_files;

   FILE_ID FILE_NAME		TABLESPACE_NAME      ONLINE_
---------- -------------------- -------------------- -------
	 1 /u01/app/oracle/orad SYSTEM		     SYSTEM
	   ata/PROD/system01.db
	   f

	 3 /u01/app/oracle/orad SYSAUX		     ONLINE
	   ata/PROD/sysaux01.db
	   f

	 4 /u01/app/oracle/orad UNDOTBS1	     ONLINE
	   ata/PROD/undotbs01.d
	   bf

	 7 /u01/app/oracle/orad USERS		     ONLINE
	   ata/PROD/users01.dbf

	 5 /u01/app/oracle/orad DEV		     ONLINE
	   ata/PROD/dev01.dbf

	 2 /u01/app/oracle/orad DEV		     ONLINE
	   ata/PROD/dev02.dbf

	 8 /u01/app/oracle/orad DEV		     ONLINE
	   ata/PROD/dev03.dbf

	 9 /u01/app/oracle/orad STOCK		     ONLINE
	   ata/PROD/stock01.dbf


8 rows selected.

SQL> 

_**TO FIND OUT THE SIZE OF MY DATABASE:**_

8 rows selected.

SQL> select sum(bytes)/1024/1024/1024 "size in GB" from dba_data_files;

size in GB
----------
2.04589844

_**TO SEE TEMP TABLESPACE AND THE DATA FILES IN IT:**_

SQL> desc dba_temp_files        
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 FILE_NAME												    VARCHAR2(513)
 FILE_ID												    NUMBER
 TABLESPACE_NAME											    VARCHAR2(30)
 BYTES													    NUMBER
 BLOCKS 												    NUMBER
 STATUS 												    VARCHAR2(7)
 RELATIVE_FNO												    NUMBER
 AUTOEXTENSIBLE 											    VARCHAR2(3)
 MAXBYTES												    NUMBER
 MAXBLOCKS												    NUMBER
 INCREMENT_BY												    NUMBER
 USER_BYTES												    NUMBER
 USER_BLOCKS												    NUMBER
 SHARED 												    VARCHAR2(13)
 INST_ID												    NUMBER

SQL> col file_id for 99999
SQL> col file_name for a15
SQL> col tablespace_name for a15
SQL> select file_id,file_name,tablespace_name from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME
------- --------------- ---------------
      1 /u01/app/oracle TEMP
	/oradata/PROD/t
	emp01.dbf


SQL> 

SQL> create tablespace Udoy datafile '/u01/app/oracle/oradata/PROD/udoy01.dbf' size 20M;

Tablespace created.

SQL> alter database datafile '/u01/app/oracle/oradata/PROD/udoy01.dbf' resize 30M;

Database altered.

SQL> alter tablespace Udoy add datafile '//u01/app/oracle/oradata/PROD/udoy02.dbf' size 20M;

Tablespace altered.

SQL> alter tablespace Udoy add datafile '//u01/app/oracle/oradata/PROD/udoy03.dbf' size 20M autoextend o 
  2  
SQL> alter tablespace Udoy add datafile '/u01/app/oracle/oradata/PROD/udoy03.dbf' size 20M autoextend on
  2  next 8M maxsize 100M;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB",status,online_status from dbva
  2  
SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB",status,online_status from dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME Size in MB STATUS    ONLINE_
------- --------------- --------------- ---------- --------- -------
      1 /u01/app/oracle SYSTEM		       910 AVAILABLE SYSTEM
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX		       580 AVAILABLE ONLINE
	/oradata/PROD/s
	ysaux01.dbf

      4 /u01/app/oracle UNDOTBS1	       340 AVAILABLE ONLINE
	/oradata/PROD/u
	ndotbs01.dbf

      7 /u01/app/oracle USERS			 5 AVAILABLE ONLINE
	/oradata/PROD/u
	sers01.dbf

      5 /u01/app/oracle DEV			30 AVAILABLE ONLINE
	/oradata/PROD/d
	ev01.dbf

      2 /u01/app/oracle DEV			10 AVAILABLE ONLINE
	/oradata/PROD/d
	ev02.dbf

      8 /u01/app/oracle DEV			20 AVAILABLE ONLINE
	/oradata/PROD/d
	ev03.dbf

      9 /u01/app/oracle STOCK		       200 AVAILABLE ONLINE
	/oradata/PROD/s
	tock01.dbf

     10 /u01/app/oracle UDOY			30 AVAILABLE ONLINE
	/oradata/PROD/u
	doy01.dbf

     11 /u01/app/oracle UDOY			20 AVAILABLE ONLINE
	/oradata/PROD/u
	doy02.dbf

     12 /u01/app/oracle UDOY			20 AVAILABLE ONLINE
	/oradata/PROD/u
	doy03.dbf


11 rows selected.

SQL> 

TO DELETE A DATA FILE FROM A TABLESPACE:

SQL> alter tablespace Udoy offline;

Tablespace altered.

SQL> alter tablespace Udoy drop datafile '/u01/app/oracle/oradata/PROD/udoy01.dbf';
alter tablespace Udoy drop datafile '/u01/app/oracle/oradata/PROD/udoy01.dbf'
*
ERROR at line 1:
ORA-03263: cannot drop the first file of tablespace UDOY


SQL> alter tablespace Udoy drop datafile '/u01/app/oracle/oradata/PROD/udoy02.dbf';
alter tablespace Udoy drop datafile '/u01/app/oracle/oradata/PROD/udoy02.dbf'
*
ERROR at line 1:
ORA-03264: cannot drop offline datafile of locally managed tablespace

SQL> alter tablespace Udoy online;

Tablespace altered.

SQL> alter tablespace Udoy drop datafile '/u01/app/oracle/oradata/PROD/udoy02.dbf'
  2  ;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB",status,online_status from
  2  dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME Size in MB STATUS    ONLINE_
------- --------------- --------------- ---------- --------- -------
      1 /u01/app/oracle SYSTEM		       910 AVAILABLE SYSTEM
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX		       580 AVAILABLE ONLINE
	/oradata/PROD/s
	ysaux01.dbf

      4 /u01/app/oracle UNDOTBS1	       340 AVAILABLE ONLINE
	/oradata/PROD/u
	ndotbs01.dbf

      7 /u01/app/oracle USERS			 5 AVAILABLE ONLINE
	/oradata/PROD/u
	sers01.dbf

      5 /u01/app/oracle DEV			30 AVAILABLE ONLINE
	/oradata/PROD/d
	ev01.dbf

      2 /u01/app/oracle DEV			10 AVAILABLE ONLINE
	/oradata/PROD/d
	ev02.dbf

      8 /u01/app/oracle DEV			20 AVAILABLE ONLINE
	/oradata/PROD/d
	ev03.dbf

      9 /u01/app/oracle STOCK		       200 AVAILABLE ONLINE
	/oradata/PROD/s
	tock01.dbf

     10 /u01/app/oracle UDOY			30 AVAILABLE ONLINE
	/oradata/PROD/u
	doy01.dbf

     12 /u01/app/oracle UDOY			20 AVAILABLE ONLINE
	/oradata/PROD/u
	doy03.dbf


10 rows selected.

SQL> 
 _**IT CAN BE CLEARLY SEEN THAT DATAFILE UDOY02 IS NOW DROPPED**_

THE ERROR OF UNABLE TO DELETE OFFLINE TABLESPACE OCCURED DUE TO THE LOCALLY MANAGED FILE MANAGEMENT

_**THERE ARE TWO TYPES OF  FILE MANAGEMENT SYSTEM**_

_**1.LOCALLY MANAGED FILE SYSTEM**_ (LSM)
_**2.AUTOMATICALLY MANAGED FILE SYSTEM**_(ASM)

WE CAN EASILY RECOGNISE BY RUNNING A COMMAND FOR DROPPING A DATAFILE ,THAT WHETHER OUR DB FILE SYSTEMS ARE LSN OR ASM..THE COMMAND IS:

SQL> alter database datfile '/u01/app/oracle/oradata/PROD/Udoy03.dbf' drop;
alter database datfile '/u01/app/oracle/oradata/PROD/Udoy03.dbf' drop
                       *
ERROR at line 1:
ORA-02231: missing or invalid option to ALTER DATABASE


SQL> alter database datfile '/u01/app/oracle/oradata/PROD/udoy03.dbf' drop;
alter database datfile '/u01/app/oracle/oradata/PROD/udoy03.dbf' drop
                       *
ERROR at line 1:
ORA-02231: missing or invalid option to ALTER DATABASE

_**THIS CLEARLY SHOWS THAT THE DATAFILES ARE UNDER LSM**_

_**HOW TO DELETE A TABLESPACE INCLUDING ALL CONTENTS**_

SQL> drop tablespace Udoy including contents and datafiles;

Tablespace dropped.

TO CHECK IT BOTH BY SQLPLUS AND PHYSICALLY:


SQL> select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB",status,online_status from
  2  dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME Size in MB STATUS    ONLINE_
------- --------------- --------------- ---------- --------- -------
      1 /u01/app/oracle SYSTEM		       910 AVAILABLE SYSTEM
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX		       580 AVAILABLE ONLINE
	/oradata/PROD/s
	ysaux01.dbf

      4 /u01/app/oracle UNDOTBS1	       340 AVAILABLE ONLINE
	/oradata/PROD/u
	ndotbs01.dbf

      7 /u01/app/oracle USERS			 5 AVAILABLE ONLINE
	/oradata/PROD/u
	sers01.dbf

      5 /u01/app/oracle DEV			30 AVAILABLE ONLINE
	/oradata/PROD/d
	ev01.dbf

      2 /u01/app/oracle DEV			10 AVAILABLE ONLINE
	/oradata/PROD/d
	ev02.dbf

      8 /u01/app/oracle DEV			20 AVAILABLE ONLINE
	/oradata/PROD/d
	ev03.dbf

      9 /u01/app/oracle STOCK		       200 AVAILABLE ONLINE
	/oradata/PROD/s
	tock01.dbf


8 rows selected.

IT CAN BE SEEN THAT TABLESPACE UDOY ALONG WITH ALL ITS CONTENTS AND DATAFILES ARE NOW DROPPED.

[oracle@localhost PROD]$ ls -ltr
total 2806820
-rw-r-----. 1 oracle oinstall 209715712 Oct  5 11:20 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  5 11:20 redo02.log
-rw-r-----. 1 oracle oinstall  31457792 Oct  5 11:20 redo04.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  5 11:20 users01.dbf
-rw-r-----. 1 oracle oinstall 209723392 Oct  5 11:20 stock01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  5 12:11 dev01.dbf
-rw-r-----. 1 oracle oinstall  10493952 Oct  5 12:11 dev02.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  5 12:11 dev03.dbf
-rw-r-----. 1 oracle oinstall  33562624 Oct  5 12:30 temp01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  5 12:49 system01.dbf
-rw-r-----. 1 oracle oinstall 608182272 Oct  5 12:55 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  5 13:00 undotbs01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  5 13:01 redo03.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  5 13:01 control01.ctl
[oracle@localhost PROD]$ 
 PHYSICALLY ALL CONTENTS OF UDOY TABLESPACE(DATAFILES) ARE DELETED ALSO

_**HOW TO RENAME ANY TABLESPACE:**_


SQL> alter tablespace stock offline;

Tablespace altered.

SQL> alter tablespace stock rename to stocksha;
alter tablespace stock rename to stocksha
*
ERROR at line 1:
ORA-01135: file 9 accessed for DML/query is offline
ORA-01110: data file 9: '/u01/app/oracle/oradata/PROD/stock01.dbf'

IT IS SHOWING ERROR BECAUSE WE CANT DO ANY OPERATIONS WITH OFFLINE LMS TABLESPACE:

SQL> alter tablespace stock online;

Tablespace altered.

SQL> alter tablespace stock rename to stocksha;

Tablespace altered.

TO CHECK IT 

SQL>  select file_id,file_name,tablespace_name,bytes/1024/1024 "Size in MB",status,online_status from
  2   dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME Size in MB STATUS    ONLINE_
------- --------------- --------------- ---------- --------- -------
      1 /u01/app/oracle SYSTEM		       910 AVAILABLE SYSTEM
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX		       580 AVAILABLE ONLINE
	/oradata/PROD/s
	ysaux01.dbf

      4 /u01/app/oracle UNDOTBS1	       340 AVAILABLE ONLINE
	/oradata/PROD/u
	ndotbs01.dbf

      7 /u01/app/oracle USERS			 5 AVAILABLE ONLINE
	/oradata/PROD/u
	sers01.dbf

      5 /u01/app/oracle DEV			30 AVAILABLE ONLINE
	/oradata/PROD/d
	ev01.dbf

      2 /u01/app/oracle DEV			10 AVAILABLE ONLINE
	/oradata/PROD/d
	ev02.dbf

      8 /u01/app/oracle DEV			20 AVAILABLE ONLINE
	/oradata/PROD/d
	ev03.dbf

      9 /u01/app/oracle STOCKSHA	       200 AVAILABLE ONLINE
	/oradata/PROD/s
	tock01.dbf


8 rows selected.


8 rows selected.

SQL> alter tablespace stocksha rename to stock;

Tablespace altered.


HOW TO CREATE A TEMP TABLE SPACE ALONG WITH DATAFILE:

SQL> desc dba_temp_files
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 FILE_NAME												    VARCHAR2(513)
 FILE_ID												    NUMBER
 TABLESPACE_NAME											    VARCHAR2(30)
 BYTES													    NUMBER
 BLOCKS 												    NUMBER
 STATUS 												    VARCHAR2(7)
 RELATIVE_FNO												    NUMBER
 AUTOEXTENSIBLE 											    VARCHAR2(3)
 MAXBYTES												    NUMBER
 MAXBLOCKS												    NUMBER
 INCREMENT_BY												    NUMBER
 USER_BYTES												    NUMBER
 USER_BLOCKS												    NUMBER
 SHARED 												    VARCHAR2(13)
 INST_ID												    NUMBER

SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf


SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf


SQL> create temporary tablespace temp_new tempfile '/u01/app/oracle/oradata/PROD/temp_new01.dbf' size
  2  100M autoextend on next 10M maxsize unlimited;

Tablespace created.

TO CHECK ITS CREATION

SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf

      2 /u01/app/oracle TEMP_NEW	ONLINE	       100
	/oradata/PROD/t
	emp_new01.dbf

HOW TO ADD/DELETE TEMP DATAFILE IN TEMPORARY TABLESPACE:

SQL> alter tablespace temp add tempfile '/u01/app/oracle/oradata/PROD/temp_02.dbf'size 20M;

Tablespace altered.

SQL> alter tablespace temp_new add tempfile '/u01/app/oracle/oradata/PROD/temp_new02.dbf'size 10M;

Tablespace altered.

SQL> alter tablespace temp_new add tempfile '/u01/app/oracle/oradata/PROD/temp_new03.dbf'size 10M
  2  autoextend on next 5M maxsize 100M;

Tablespace altered.

SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf

      3 /u01/app/oracle TEMP		ONLINE		20
	/oradata/PROD/t
	emp_02.dbf

      2 /u01/app/oracle TEMP_NEW	ONLINE	       100
	/oradata/PROD/t
	emp_new01.dbf

      4 /u01/app/oracle TEMP_NEW	ONLINE		10
	/oradata/PROD/t
	emp_new02.dbf

      5 /u01/app/oracle TEMP_NEW	ONLINE		10
	/oradata/PROD/t
	emp_new03.dbf


_**TO DROP A TEMP DATA FILE:**_

SQL> alter tablespace temp_new drop tempfile '/u01/app/oracle/oradata/PROD/temp_new03.dbf';

Tablespace altered.

SQL> alter tablespace temp drop tempfile '/u01/app/oracle/oradata/PROD/temp_02.dbf';

Tablespace altered.

TO CHECK WHTHER IT IS DROPPED:


SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf

      2 /u01/app/oracle TEMP_NEW	ONLINE	       100
	/oradata/PROD/t
	emp_new01.dbf

      4 /u01/app/oracle TEMP_NEW	ONLINE		10
	/oradata/PROD/t
	emp_new02.dbf

THE REQUIRED FILES ARE DROPPED.

_**TO DROP A TEMP TABLESPACE ALONG WITH ALL ITS CONTENTS AND DATFILES:**_


SQL> drop tablespace temp_udoy including contents and datafiles;

Tablespace dropped.

TO CHECK AND CONFIRM IT:

SQL> select file_id,file_name,tablespace_name,status,bytes/1024/1024 "size in MB" from dba_temp_files;

FILE_ID FILE_NAME	TABLESPACE_NAME STATUS	size in MB
------- --------------- --------------- ------- ----------
      1 /u01/app/oracle TEMP		ONLINE		32
	/oradata/PROD/t
	emp01.dbf

      2 /u01/app/oracle TEMP_NEW	ONLINE	       100
	/oradata/PROD/t
	emp_new01.dbf

      4 /u01/app/oracle TEMP_NEW	ONLINE		10
	/oradata/PROD/t
	emp_new02.dbf

TEMPORARY TABLESPACE TEMP_UDOY DROPPED.




























