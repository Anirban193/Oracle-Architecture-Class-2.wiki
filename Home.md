Welcome to the Oracle-Architecture-Class-2 wiki!
# # Architecture of oracle data base.
![Capture 1](https://github.com/user-attachments/assets/36852709-8354-4cd2-b298-6ba6bde23294)

**Instance = Shared Global Area/System Global Area + Background Process.** where the users connects.

![Capture 2](https://github.com/user-attachments/assets/9c7c49c2-9fab-4f35-834c-cdc08de7e010)

**Physical Files :--**

**1.Data File**
**2.Control File**
**3.Redo Log File.**

User Connects to instance ,
Instance generates a server Process which brings the query from the useer process

Steps of processing the query

**1.Parsing**
**a.Soft Parsing B.Hard Parsing**

**Soft Parsing --- If the hash code is already existing in the sql area of the library cache from any previously executed query**

**Hard Parsing ---- Fresh Parsing of any query fired/executed by any user**

2.Generating a Hash Code.

3.Syntax Check in Libray Cache

4.Symentic Check

5.Execution of Multiple Plans by Optimizer.

6.Server Process brings the query to the Data File section of the physical files from where it takes the copy of the data blocks

7.Brings the copy of the data blocks to the data base buffer cache from the final output of the query is generated to the user.

Size of the data blocks in general:-
1.2 kb
2.4 kb
3.8 kb
4.32 kb.

**Initially the blocks bought from Data Files to the Data Base Buffer Cache is a Clean Block**

**It becomes a Dirty Block once changes are made to it according to the user requirements in the queries.**

![Capture 3](https://github.com/user-attachments/assets/b9edff35-e5cf-40ec-8b93-0424a6c6c177)

All DML,DDL,DCl statements are written into Redo Log Buffer Cache.

Since Redo log Buffer Cache is the part of the logical area and not physical hence anyrthing stored in it will not be permanent

Therefore to make it permanent the contents should be stored in Redo -Log-File.

****The Four(4) scenarios when Redo Log Buffer Cache writes it in Redo Log File.** by LGWR.**

**1.Every 3 seconds by LGWR-log writer.**
**2.when the redo log buffer cache is 1/3 full.**
**3.when user fires commit statement.**
**4.if the size of the contents is equal to 1 mb.**

![Capture 4](https://github.com/user-attachments/assets/d44b94da-5a98-4a65-8513-3adedbe8ff47)

Number of queries that will fit in Data Base Buffer Cache,according to the size of the query.

Size of Redo Log Buffer Cache *1024*1024/no bytes in the query size.

SCN number generates each time we startup the database. SCN =System Change Number.

System/server understands by SCN number prefix which statements are committed by users for restoring database in case of crash.

CHECK POINTS

1.Incremental Check Point.---comes to redo log file every 3 seconds for checking the generation of any new SCN number.

2.Full Check Point.---- It executes during log-switch and database shut down.

DBWN :---Known as Lazy Writer.

DBWN :--- it writes n not r,because it allotes one number of data base for each and every writter.

Redo Log File acts as a backup file for restoring the database in case of crash.

![Capture 5](https://github.com/user-attachments/assets/4169d09a-dcf3-47fe-b91b-6ca843b22ae6)
![Capture 6](https://github.com/user-attachments/assets/d1bcf448-8a2b-4460-92bb-9a0bde1d640a)
![Capture 7](https://github.com/user-attachments/assets/67c1abcb-bd0c-4099-af29-4a691ae53073)

Three tyre architecture of any Data Base

1.Front End :-- where the users type the queries

2.Business Logic : -- where logically data base is checked whether anything has to be taken from the database in order to provide solution for the quries.

3.Data Base :-- where all datas are stored for all purpose and uses.

![Capture 8](https://github.com/user-attachments/assets/6fcd1288-c115-4a4a-a390-5ed3c9b294da)












