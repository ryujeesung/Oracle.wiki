<FLASHBACK TABLE & FLASHBACK QUERY TEST>
show parameter undo_

NAME				     TYPE
------------------------------------ ----------------------
VALUE
------------------------------
undo_management 		     string
AUTO
undo_retention			     integer
900
undo_tablespace 		     string
UNDOTBS1

10:44:28 SQL> show user
USER is "HCHKER"
10:44:36 SQL> create table testobj as select * from dba_objects;

Table created.

Elapsed: 00:00:00.39
10:45:06 SQL> select count(*) from testobj;

  COUNT(*)
----------
     14516

Elapsed: 00:00:00.06
10:45:20 SQL> !date
Wed Apr 27 10:45:25 KST 2016

10:45:25 SQL> delete from testobj;

14516 rows deleted.

Elapsed: 00:00:00.48
10:45:34 SQL> commit;

Commit complete.

SQL> alter session set nls_date_format='yyyy mm dd hh24:mi:ss';

Session altered.

SQL> SELECT start_scn,start_timestamp, commit_scn,table_name,operation, undo_sql
FROM flashback_transaction_query
WHERE start_timestamp >= TO_DATE('2016-04-27 10:45:00','YYYY-MM-DD HH24:MI:SS')
AND commit_timestamp <= TO_DATE('2016-04-27 10:46:00','YYYY-MM-DD HH24:MI:SS')
AND table_name='TESTOBJ'  2    3    4    5  
  6  and rownum=1;

 START_SCN START_TIMESTAMP     COMMIT_SCN
---------- ------------------- ----------
TABLE_NAME
--------------------------------------------------------------------------------
OPERATION
----------------------------------------------------------------
UNDO_SQL
--------------------------------------------------------------------------------
    290731 2016 04 27 10:45:05	   290747	 => delete operation scn 확인
TESTOBJ
UNKNOWN



SQL> ALTER TABLE testobj ENABLE ROW MOVEMENT;

Table altered.

SQL> select count(*) from testobj;

  COUNT(*)
----------
	 0

SQL> FLASHBACK TABLE testobj TO SCN 290746;  => delete 직전 scn 으로 flashback table 

Flashback complete.

SQL> select count(*) from testobj;

  COUNT(*)
----------
     14516


11:17:31 SQL> insert into testobj select * from dba_objects;

14517 rows created.

Elapsed: 00:00:00.19
11:18:02 SQL> commit;

Commit complete.

Elapsed: 00:00:00.03
11:18:05 SQL> !date
Wed Apr 27 11:18:08 KST 2016

11:18:08 SQL> delete from testobj;

14517 rows deleted.

Elapsed: 00:00:00.46
11:18:38 SQL> commit;

Commit complete.

Elapsed: 00:00:00.06
11:18:40 SQL> FLASHBACK TABLE testobj TO TIMESTAMP TO_TIMESTAMP('2016-04-27 11:18:07' , 'YYYY-MM-DD HH:MI:SS'); =>timestamp base flashback table 

Flashback complete.

Elapsed: 00:00:00.59
11:19:20 SQL> select count(*) from testobj;

  COUNT(*)
----------
     14517

Elapsed: 00:00:00.02

11:19:20 SQL> select count(*) from testobj;

  COUNT(*)
----------
     14517

Elapsed: 00:00:00.02
11:19:29 SQL> truncate table testobj;

Table truncated.

Elapsed: 00:00:00.21
11:20:42 SQL> FLASHBACK TABLE testobj TO TIMESTAMP TO_TIMESTAMP('2016-04-27 11:19:28' , 'YYYY-MM-DD
HH:MI:SS') ;
FLASHBACK TABLE testobj TO TIMESTAMP TO_TIMESTAMP('2016-04-27 11:19:28' , 'YYYY-MM-DD HH:MI:SS')
                *
ERROR at line 1:
ORA-01466: unable to read data - table definition has changed


Elapsed: 00:00:00.02
11:21:21 SQL> select count(*) from TESTOBJ AS OF TIMESTAMP TO_TIMESTAMP('2016-04-27 11:19:28', 'YYYY-MM-DD HH24:MI:SS');
select count(*) from TESTOBJ AS OF TIMESTAMP TO_TIMESTAMP('2016-04-27 11:19:28', 'YYYY-MM-DD HH24:MI:SS')
                     *
ERROR at line 1:
ORA-01466: unable to read data - table definition has changed =>truncate 에 대해서는 flashback table & flashback query 적용 실패 


Elapsed: 00:00:00.01


11:29:11 SQL> insert into testobj select * from dba_objects;

14517 rows created.

Elapsed: 00:00:00.21
11:29:24 SQL> commit;

Commit complete.

Elapsed: 00:00:00.02
11:29:28 SQL>
11:29:57 SQL> delete from testobj;

14517 rows deleted.

Elapsed: 00:00:00.43
11:30:05 SQL> commit;

Commit complete.

Elapsed: 00:00:00.09
11:30:07 SQL> select count(*) from TESTOBJ AS OF TIMESTAMP TO_TIMESTAMP('2016-04-27 11:29:28', 'YYYY-MM-DD HH24:MI:SS'); => insert & commit 시점 data 확인 

  COUNT(*)
----------
     14517
11:30:10 SQL> select count(*) from TESTOBJ;

  COUNT(*)
----------
         0

Elapsed: 00:00:00.02

11:30:38 SQL> insert into TESTOBJ select * from TESTOBJ AS OF TIMESTAMP TO_TIMESTAMP('2016-04-27 11:29:28', 'YYYY-MM-DD HH24:MI:SS'); => delete 전 data insert

14517 rows created.

Elapsed: 00:00:00.07
11:31:05 SQL> commit;

Commit complete.

Elapsed: 00:00:00.01
11:31:09 SQL> select count(*) from TESTOBJ;

  COUNT(*)
----------
     14517

Elapsed: 00:00:00.03
