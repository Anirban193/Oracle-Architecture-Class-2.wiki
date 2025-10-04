                                              * _** HIRERACHY OF AN ORACLE DATABASE**_

THERE ARE TWO PARTS IN OUR DATABASE:

1.PHYSICAL
2.LOGICAL

_**LOGICAL PART**_

1.DATABASE ----COMBINATION OF MULTIPLE TABLESPACES

2.TABLESPACES ---- COMBINATION OF MULTIPLE SEGMENTS / UNDER TABLESPACES WE HAVE DATAFILES/STORAGE OF DATAFILES ARE WITHIN TABLESPACES
 
3.SEGMENT ---- COMBINATION OF MULTIPLE EXTENDS 

4.EXTENDS---- COMBINATION OF MULTIPLE ORACLE DATA BLOKS FORM EXTENDS


_**PHYSTCAL PART**_

1.DATA FILES

2.OS DATA BLOCKS

NOW IF I WANT TO KNOW HOW MANY TABLESPACES ARE THEIR IN MY DATABASE:

						 l, /u01/app/ctrl/control04.ctl
SQL> desc v$tablespace
 Name						       Null?	Type
 ----------------------------------------------------- -------- ------------------------------------
 TS#								NUMBER
 NAME								VARCHAR2(30)
 INCLUDED_IN_DATABASE_BACKUP					VARCHAR2(3)
 BIGFILE							VARCHAR2(3)
 FLASHBACK_ON							VARCHAR2(3)
 ENCRYPT_IN_BACKUP						VARCHAR2(3)
 CON_ID 							NUMBER

SQL> 

TO SEE THE TABLESPACES IN MY DATABASE;

SQL> select ts#,name,BIGFILE from v$tablespace;

       TS# NAME 			  BIG
---------- ------------------------------ ---
	 1 SYSAUX			  NO
	 0 SYSTEM			  NO
	 2 UNDOTBS1			  NO
	 4 USERS			  NO
	 3 TEMP 			  NO

THESE ARE THE 5 MAIN AND IMPORTANT TABLESPACES UNDER WHICH  THE DATAFILES ARE STORED;

NOW IF I EANT TO SEE UNDER WHICH TABLESPACE WHAT DATA FILES ARE STORED:


SQL> desc dba_data_files
 Name						       Null?	Type
 ----------------------------------------------------- -------- ------------------------------------
 FILE_NAME							VARCHAR2(513)
 FILE_ID							NUMBER
 TABLESPACE_NAME						VARCHAR2(30)
 BYTES								NUMBER
 BLOCKS 							NUMBER
 STATUS 							VARCHAR2(9)
 RELATIVE_FNO							NUMBER
 AUTOEXTENSIBLE 						VARCHAR2(3)
 MAXBYTES							NUMBER
 MAXBLOCKS							NUMBER
 INCREMENT_BY							NUMBER
 USER_BYTES							NUMBER
 USER_BLOCKS							NUMBER
 ONLINE_STATUS							VARCHAR2(7)
 LOST_WRITE_PROTECT						VARCHAR2(7)

SQL> 

SQL> select FILE_ID,FILE_NAME,TABLESPACE_NAME,bytes/1024/1024 "size in MB" from dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME 	       size in MB
------- --------------- ------------------------------ ----------
      1 /u01/app/oracle SYSTEM				      910
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX				      570
	/oradata/PROD/s
	ysaux01.dbf

      7 /u01/app/oracle USERS					5
	/oradata/PROD/u
	sers01.dbf

      4 /u01/app/oracle UNDOTBS1			      340
	/oradata/PROD/u
	ndotbs01.dbf


_**EVERY DATAFILE WE CREATE MUST BE UNDER A PARTICULAR TABLESPACE.WITHOUT TABLESPACE NO DATAFILE CAN EXSIST.WE CANT STORE ANY DATA UNDER ANY DATAFILE WHICH IS NOT UNDER ANY TABLESPACE**_

_**WE CAN HAVE MULTIPLE DATAFILES UNDER ONE TABLESPACE AND TABLESPACES ARE LOGICAL ENTITIES**_

_**DATA FILES ARE OF TWO TYPES**_

_**1.SMALL DATAFILE**_
_**2.BIG DATAFILE**_

_**IF MY TABLESPACE HAS GOT ANY BIG DATA FILE THEN IT WILL HAVE ONLY ONE DATA FILE**_

_**BUT IF MY TABLESPACE HAS GOT SMALL DATAFILES THEN I CAN HAVE A MAXIMUM OF 1022 DATAFILES IN MY TABLESPACE.**_

_**SIZE OF ONE DATAFILE WILL OBVIOUSLY DEPWND ON THE SIZE OF THE DATABLOCK**_

_**DB SIZE = 4 KB   DATFILE SIZE=16 GB**_
_**DB SIZE = 8 KB   DATFILE SIZE=32 GB**_
_**DB SIZE = 2KB    DATAFILE SIZE=8 GB**_

BY DEFAULT THE ORACLE DATABLOCK SIZE IS 32 GB AND THE DATAFILE SIZE IS 8KB


_**TO CREATE A TABLESPACE THE COMMAND IS**_:

SQL> create tablespace dev datafile '/u01/app/oracle/oradata/PROD/dev01.dbf' size 20M;

Tablespace created.

TO CHECK WHETHER MY TABLESPACE IS CREADTED OR NOT THE SQL COMMAND IS:

SQL> select FILE_ID,FILE_NAME,TABLESPACE_NAME,bytes/1024/1024 "size in MB" from dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME 	       size in MB
------- --------------- ------------------------------ ----------
      1 /u01/app/oracle SYSTEM				      910
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX				      570
	/oradata/PROD/s
	ysaux01.dbf

     _** 5 /u01/app/oracle DEV				       20**_
	_**/oradata/PROD/d**_
	_**ev01.dbf**_

      7 /u01/app/oracle USERS					5
	/oradata/PROD/u
	sers01.dbf

      4 /u01/app/oracle UNDOTBS1			      340
	/oradata/PROD/u
	ndotbs01.dbf


TABLESPACE DEV IS NOW CREATED 

TO CHECK IT PHYSICALLY WHETHER THIS DATAFILE IS CREATED OR NOT:

[oracle@localhost dbs]$ cd /u01/app/oracle/oradata/PROD/
\[oracle@localhost PROD]$ ls -ltr
total 2550796
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo03.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 22:21 users01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 22:56 system01.dbf
_**-rw-r-----. 1 oracle oinstall  20979712 Oct  4 23:03 dev01.dbf**_
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 23:06 undotbs01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  4 23:07 sysaux01.dbf
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 23:07 redo04.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 23:07 control01.ctl
[oracle@localhost PROD]$ 

HOW WE CAN RESIZE THE DATAFILE IF THE DATAFILE IS FULL:

SQL> alter database datafile '/u01/app/oracle/oradata/PROD/dev01.dbf' resize 30M;

Database altered.

TO CHECK WHETHER IT IS RESIZED OR NOT:

SQL> select FILE_ID,FILE_NAME,TABLESPACE_NAME,bytes/1024/1024 "size in MB" from dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME 	       size in MB
------- --------------- ------------------------------ ----------
      1 /u01/app/oracle SYSTEM				      910
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX				      570
	/oradata/PROD/s
	ysaux01.dbf

    _**  5 /u01/app/oracle DEV				       30**_
	_**/oradata/PROD/d**_
	_**ev01.dbf**_

      7 /u01/app/oracle USERS					5
	/oradata/PROD/u
	sers01.dbf

      4 /u01/app/oracle UNDOTBS1			      340
	/oradata/PROD/u
	ndotbs01.dbf

WE CAN CLEARLY SEE THAT DATAFILE DEV IS RESIZED:

TO CREATE A DATAFILE WITH AUTO EXTEND:

SQL> alter tablespace dev add datafile '/u01/app/oracle/oradata/PROD/dev02.dbf'size 10M autoextend on
  2  maxsize 100M;

Tablespace altered.

TO CHECK WHETHER IT IS EXECUTED PROPERLY OR NOT:


SQL> select FILE_ID,FILE_NAME,TABLESPACE_NAME,bytes/1024/1024 "size in MB" from dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME 	       size in MB
------- --------------- ------------------------------ ----------
      1 /u01/app/oracle SYSTEM				      910
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX				      570
	/oradata/PROD/s
	ysaux01.dbf

      5 /u01/app/oracle DEV				       30
	/oradata/PROD/d
	ev01.dbf

      7 /u01/app/oracle USERS					5
	/oradata/PROD/u
	sers01.dbf

      _**2 /u01/app/oracle DEV				       10**_
	_**/oradata/PROD/d**_
	_**ev02.dbf**_

      4 /u01/app/oracle UNDOTBS1			      340
	/oradata/PROD/u
	ndotbs01.dbf


6 rows selected.

NOW TO CREATE A DATAFILE WHICH WILL EXTEND TO A SPECIFIC GIVEN SIZE ON EACH AUTOEXTEND UPTO AN ASSIGNED SIZE:

SQL> alter tablespace dev add datafile '/u01/app/oracle/oradata/PROD/dev03.dbf' size 20M autoextend on
  2  next 5M maxsize 200M;

Tablespace altered.

EVERYTIME IT AUTO EXTENDS IT WILL AUTOEXTEND WITH 5MB TILL IT REACHES 200MB.

TO CHECK PHYSICALLY THE STRUCTURE:

[oracle@localhost PROD]$ ls -ltr
total 2591772
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo03.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 22:21 users01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  4 23:16 dev01.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  4 23:22 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 23:22 system01.dbf
-rw-r-----. 1 oracle oinstall  10493952 Oct  4 23:22 dev02.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 23:22 undotbs01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  4 23:23 dev03.dbf
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 23:25 redo04.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 23:25 control01.ctl
[oracle@localhost PROD]$ 

SQL> alter tablespace dev add datafile '/u01/app/oracle/oradata/PROD/dev04.dbf' size 30M autoextend on
  2  next 5M maxsize 200M;

Tablespace altered.

TO DROP/DELETE A DATAFILE THE COMMAND IS:

SQL> alter tablespace dev drop datafile '/u01/app/oracle/oradata/PROD/dev04.dbf';

Tablespace altered.

DATAFILE DEV04.DBF IS NOW DELETED.

TO CHECK WHETHER IT IS DROPPED OR NOT:

[oracle@localhost PROD]$ ls -rtl
total 2591772
-rw-r-----. 1 oracle oinstall  33562624 Oct  4 16:57 temp01.dbf
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo01.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo02.log
-rw-r-----. 1 oracle oinstall 209715712 Oct  4 22:21 redo03.log
-rw-r-----. 1 oracle oinstall   5251072 Oct  4 22:21 users01.dbf
-rw-r-----. 1 oracle oinstall  31465472 Oct  4 23:16 dev01.dbf
-rw-r-----. 1 oracle oinstall  10493952 Oct  4 23:22 dev02.dbf
-rw-r-----. 1 oracle oinstall 954212352 Oct  4 23:28 system01.dbf
-rw-r-----. 1 oracle oinstall  20979712 Oct  4 23:28 dev03.dbf
-rw-r-----. 1 oracle oinstall 597696512 Oct  4 23:32 sysaux01.dbf
-rw-r-----. 1 oracle oinstall 356524032 Oct  4 23:32 undotbs01.dbf
-rw-r-----. 1 oracle oinstall  31457792 Oct  4 23:32 redo04.log
-rw-r-----. 1 oracle oinstall  10600448 Oct  4 23:32 control01.ctl
[oracle@localhost PROD]$ 

SQL> desc dba_data_files 
 Name						       Null?	Type
 ----------------------------------------------------- -------- ------------------------------------
 FILE_NAME							VARCHAR2(513)
 FILE_ID							NUMBER
 TABLESPACE_NAME						VARCHAR2(30)
 BYTES								NUMBER
 BLOCKS 							NUMBER
 STATUS 							VARCHAR2(9)
 RELATIVE_FNO							NUMBER
 AUTOEXTENSIBLE 						VARCHAR2(3)
 MAXBYTES							NUMBER
 MAXBLOCKS							NUMBER
 INCREMENT_BY							NUMBER
 USER_BYTES							NUMBER
 USER_BLOCKS							NUMBER
 ONLINE_STATUS							VARCHAR2(7)
 LOST_WRITE_PROTECT						VARCHAR2(7)

TO CHECK THE STATUS OF THE TABLESPACE:

SQL> select FILE_ID,FILE_NAME,TABLESPACE_NAME,bytes/1024/1024 "Size in MB",status,ONLINE_STATUS from
  2  dba_data_files;

FILE_ID FILE_NAME	TABLESPACE_NAME 	       Size in MB STATUS    ONLINE_
------- --------------- ------------------------------ ---------- --------- -------
      1 /u01/app/oracle SYSTEM				      910 AVAILABLE SYSTEM
	/oradata/PROD/s
	ystem01.dbf

      3 /u01/app/oracle SYSAUX				      570 AVAILABLE ONLINE
	/oradata/PROD/s
	ysaux01.dbf

      4 /u01/app/oracle UNDOTBS1			      340 AVAILABLE ONLINE
	/oradata/PROD/u
	ndotbs01.dbf

      7 /u01/app/oracle USERS					5 AVAILABLE ONLINE
	/oradata/PROD/u
	sers01.dbf

      5 /u01/app/oracle DEV				       30 AVAILABLE ONLINE
	/oradata/PROD/d
	ev01.dbf

      2 /u01/app/oracle DEV				       10 AVAILABLE ONLINE
	/oradata/PROD/d
	ev02.dbf

      8 /u01/app/oracle DEV				       20 AVAILABLE ONLINE
	/oradata/PROD/d
	ev03.dbf


7 rows selected.

TO OFFLINE ANY PARTICULAR TABLESPACE:


SQL> alter tablespace dev offline;

Tablespace altered.

AGAIN TO ONLINE THE TABLESPACE:


SQL> alter tablespace dev online;

Tablespace altered.


TO CREATE A BIGFILE TABLESPACE THE COMMAND IS 

SQL> create bigfile tablespace stock datafile '/u01/app/oracle/oradata/PROD/stock01.dbf' size 500M;

Tablespace created.

TO VERIFY WHETHER THE BIGFILE TABLESPACE IS CREATED OR NOT:

SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME 			  BIG
---------- ------------------------------ ---
	 1 SYSAUX			  NO
	 0 SYSTEM			  NO
	 2 UNDOTBS1			  NO
	 4 USERS			  NO
	 3 TEMP 			  NO
	 6 DEV				  NO
	 7 STOCK			  YES

7 rows selected.

TO RESIZE A BIG DATAFILE THE COMMAND IS:

SQL> alter database datafile '/u01/app/oracle/oradata/PROD/stock01.dbf'resize 200M;

Database altered.


 






































