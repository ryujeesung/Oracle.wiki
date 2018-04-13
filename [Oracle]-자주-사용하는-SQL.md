★ sql 설정 

set time on

set timing on

 

set lin 200

set pages 100

 

col file_name format a55

col filename format a55

col tablespace_name format a20

col Tablespace format a20

col owner format a20

col name format a40

col index_name format a50

col index_owner format a20

col username format a20

col object_name format a30

col segment_name format a30

col synonym_name format a30

col db_link format a30

col member format a50

col name format a45

col host format a30

col path format a50

col status format a15

col TRAN_COMMENT format a30

col GLOBAL_TRAN_ID format a4

col OS_USER format a30

col DB_USER format a10

col SID format 9999999

col COLUMN_NAME format a40

col TABLE_OWNER  format a30

col STAT_NAME  format a50

col GROUP_NAME  format a30

col METRIC_NAME  format a30

col METRIC_UNIT  format a30

col test format a40

col VERSIONS_STARTTIME format a40

col VERSIONS_ENDTIME format a40

col PROPERTY_VALUE format a30

col PROPERTY_NAME format a30

col SCHEMA_NAME format a30

col ORACLE_USERNAME format a10

col OS_USER_NAME format a30

col COLUMN_NAME format a30

col SQL_TEXT format a100

 

 

★ DB 작업 후 반드시 확인할 것 

select owner,index_name,table_name,status,degree from dba_indexes where status like 'UN%';
select owner,index_name,table_name,status,degree from dba_indexes where degree > '1';
select owner, table_name, status, degree from dba_tables where degree >'1';

 

select index_owner,index_name,partition_name,status from dba_ind_partitions where  status like 'UN%';

select owner,object_name,object_type,status from dba_objects where status <> 'VALID' order by 1,2,3;
select INDEX_OWNER,INDEX_NAME,LOGGING from dba_ind_partitions where status <> 'USABLE' order by 1,2,3;

 

select TABLE_OWNER,TABLE_NAME,PARTITION_NAME,LOGGING from dba_tab_partitions where LOGGING like 'NO%' order by 1,2,3;
select INDEX_OWNER,INDEX_NAME, PARTITION_NAME,LOGGING from dba_ind_partitions where LOGGING like 'NO%' order by 1,2,3;


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

──────────────────────────────────────────────────── 

 

select owner,index_name,index_type,degree,LOGGING from dba_indexes where degree not in ('0','1');

select owner,index_name,index_type,degree,LOGGING from dba_indexes where LOGGING='NO';

 

 

★ DB 작업 후 반드시 확인할 것 

select b.object_name,b.object_type,b.owner,a.SESSION_ID,a.OS_USER_NAME from v$locked_object a, dba_objects b where a.OBJECT_ID=b.OBJECT_ID;

 

transparent gateway for MSSQL

IP 등록 → Listener Restart

 

★ 테이블스페이스 생성

create tablespace RPESN_INDEX

datafile '/oracle/TMES/oraidx06/rpesn_index01.dbf' size 10G,

         '/oracle/TMES/oraidx07/rpesn_index02.dbf' size 10G

EXTENT MANAGEMENT LOCAL AUTOALLOCATE

SEGMENT SPACE MANAGEMENT AUTO

/

 

create tablespace TSUSER_DATA

datafile '/oracle/SMPSHQ/ORADATA02/tsuser_data01.dbf' size 2g

EXTENT MANAGEMENT LOCAL AUTOALLOCATE

SEGMENT SPACE MANAGEMENT AUTO

/

 

create undo tablespace UNDOTBS

datafile '/oracle/TSTCGSM/oradata6/undotbs1.dbf' size 5g

EXTENT MANAGEMENT LOCAL AUTOALLOCATE

/

 

★ datafile resize 가능 용량 확인

select file_name, tablespace_name,

ceil( (nvl(hwm,1)*8192)/1024/1024 ) smallest, 

ceil( blocks*8192/1024/1024) currsize, 

ceil( blocks*8192/1024/1024) - 

ceil( (nvl(hwm,1)*8192)/1024/1024 ) savings 

from dba_data_files a, 

( select file_id, max(block_id+blocks-1) hwm 

from dba_extents 

group by file_id ) b 

where a.file_id = b.file_id(+) 

and tablespace_name='TS_IMSI_TBL';

 

- DB 정보 

select tablespace_name,sum(bytes)/1024/1024 from dba_data_files group by tablespace_name; 

select tablespace_name,sum(bytes)/1024/1024 from dba_free_space group by tablespace_name; 

select file_name,bytes/1024/1024,tablespace_name from dba_data_files;

select file_name,bytes/1024/1024,tablespace_name from dba_data_files where tablespace_name like 'HHP%'; 

select file_name,bytes/1024/1024,tablespace_name from dba_data_files where tablespace_name='

select owner,segment_type,segment_name,round(bytes/1024/1024),partition_name from dba_segments where tablespace_name='

 

select piece,SQL_TEXT from v$sqltext where ADDRESS='07000000F678A690' order by piece;

select SQL_TEXT from v$sqltext where HASH_VALUE='3379182086' order by piece;

 

col sid for 9999999

select a.spid, b.sid, b.SERIAL# from v$process a, v$session b where a.spid='18055548' and a.addr=b.paddr;

select c.sql_text from v$process a, v$session b, v$sqlarea c where b.sid='4874' and a.addr=b.paddr and b.sql_address=c.address;

select a.spid from v$process a, v$session b where b.sid='4113' and a.addr=b.paddr;

 select blocking_session_status, blocking_session from v$session where sid='290';

select blocking_session_status, blocking_session from v$session where sid='66';

 

select file_name,bytes/1024/1024,tablespace_name from dba_data_files where tablespace_name='UNDOTBS';  

select member from v$logfile;

select name from v$controlfile;

select sum(bytes)/1024/1024/1024 from sys.dba_data_files;

select sum(bytes)/1024/1024/1024 from dba_free_space;

select owner,segment_name,segment_type,bytes,tablespace_name from dba_segments where owner='SDB' and bytes>1000000000 order by bytes;

select owner,segment_name,segment_type,bytes,tablespace_name from dba_segments where owner='SYS' and bytes>100000000 order by bytes;

select owner,db_link,username from dba_db_links

 

- segment 정보 

select OWNER,SEGMENT_NAME,SEGMENT_TYPE,NEXT_EXTENT,MAX_EXTENTS,PCT_INCREASE,BYTES from dba_segments where owner='ODS' and segment_name like 'SYS_C0013%'; 

select owner,segment_name,segment_type,bytes from dba_segments where tablespace_name='PLUMTABLE';  

select owner,segment_name,segment_type,bytes from dba_segments where tablespace_name='TS_MAXIWEB' order by bytes;

select distinct a.SEGMENT_NAME,b.name from dba_extents a, v$datafile b where a.file_id=b.file# and segment_name='EXP_DISTRIBUTIONPLAN';

 

- partition key 알아내기 

select owner,name,OBJECT_TYPE,COLUMN_NAME from dba_part_key_columns; 

select owner,name,OBJECT_TYPE,COLUMN_NAME from dba_part_key_columns where owner='CIIADM';  

 

- lock관련 

select a.ORACLE_USERNAME, a.OS_USER_NAME, a.SESSION_ID, b.object_name  from v$locked_object a, dba_objects b where a.object_id=b.object_id;  

 

- 세션 정보 

select SID,VALUE from v$sesstat where STATISTIC# = 25; 

select tablespace_name, sum(total_extents), sum(used_extents), sum(current_users) from  v$sort_segment group by tablespace_name;  

select c.sql_text from v$process a, v$session b, v$sqlarea c where b.sid='5894' and a.addr=b.paddr and b.sql_address=c.address;

 

- Table 관련 

create table test_t as select * from CALENDARMASTER@DAPS;  

 

- SYSAUX 관련 

select OCCUPANT_NAME,SCHEMA_NAME,SPACE_USAGE_KBYTES from  V$SYSAUX_OCCUPANTS;

 

- 뷰 관련 

select name from v$fixed_table where name like '%LINK%'; 

select table_name from dictionary where table_name like '%RES - %';

select table_name from dictionary where table_name like '%COLUMN%';

 

 

SQL> select session_id from v$locked_object;

SQL> select username,sid,serial#,process,status from v$session where sid=27;

 

- 기타

ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY/MM/DD HH24:MI:SS';

TRUNCATE TABLE mst_tacttime;

ALTER TABLE mst_tacttime nologging;      

INSERT /*+append*/ INTO mst_tacttime nologging (SELECT * FROM  mst_tacttime@haps);              

 

TRUNCATE TABLE mst_tacttime;

INSERT INTO mst_tacttime (SELECT * FROM  mst_tacttime@haps);         

 

select a.job,a.sid,b.log_user,b.what from dba_jobs_running a,dba_jobs b where a.job=b.job;

 

grant select on v_$session to gmes;

 

alter user user_name account unlock;

 

imp system/xxxxx buffer=1024000 fromuser=SDB touser=SDB ignore=y file=D:\Admin\xxx_EXP1_0509.dmp log=D:\Admin\xxx_IMP_0509.log

 

select segment_name,tablespace_name,status from dba_rollback_segs;

 

 

 

select file_name, tablespace_name, ceil( (nvl(hwm,1)*8192)/1024/1024 ) smallest, ceil( blocks*8192/1024/1024) currsize

from dba_data_files a, ( select file_id, max(block_id+blocks-1) hwm from dba_extents group by file_id ) b 

where a.file_id = b.file_id(+) and file_name like '%oraidx3%';

