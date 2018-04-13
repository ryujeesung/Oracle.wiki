오라클 로그마이너 사용방법 공유드립니다.

 

로그마이너를 이미 사용해보신 분들도 있으시겠지만,

일상적인 작업은 아니라 생소하신 분들이 있을것 같아 공유드립니다.

 

운영서버의 Archive파일을 개발서버에서 오픈하고자 할때

운영서버의 Dictionary정보를 백업하여 로그마이너 Start하면 Archive파일의 내용을 조회할 수 있습니다.

 

아래 내용 참조하시고, 즐거운 추석보내세요~

 

===============================================================

■ 운영 Archive를 개발에서 logmnr에서 오픈하고자 함

- 사전준비 : 운영의 dictionary 정보를 backup 
 . 운영서버의 utl_file_dir 설정되어 있어야 함 
  
SQL> show parameter utl

NAME                                 TYPE        VALUE 
------------------------------------ ----------- ------------------------------ 
create_stored_outlines               string 
utl_file_dir                         string      /Oracle/SVCC/backup 
SQL> !ls -al /Oracle/SVCC/backup 
total 16 
drwxr-xr-x    2 orasvcc  dba             256 Jan 18 2014  . 
drwxr-xr-x  110 orasvcc  dba            8192 Jul 18 16:12 ..

SQL> EXECUTE DBMS_LOGMNR_D.BUILD('svcc_logmnr.ora','/Oracle/SVCC/backup');

PL/SQL procedure successfully completed.

SQL>  !ls -al /Oracle/SVCC/backup 
total 60304 
drwxr-xr-x    2 orasvcc  dba             256 Sep 12 11:01 . 
drwxr-xr-x  110 orasvcc  dba            8192 Jul 18 16:12 .. 
-rw-r--r--    1 orasvcc  dba        30860894 Sep 12 11:01 svcc_logmnr.ora

SQL>


- 개발서버 설정

1) utl_file_dir 설정 
show parameter dir 
show parameter pfile 
alter system set utl_file_dir='/oracle/dump/utldir' scope=spfile;


2) 패키지 설치 
@?/rdbms/admin/dbmslm.sql 
@?/rdbms/admin/dbmslmd.sql

3) 덤프 생성 경로 지정 
EXECUTE DBMS_LOGMNR_D.BUILD('svc_user_mapping','/oracle/dump/utldir');

ex) 
SQL> EXECUTE DBMS_LOGMNR_D.BUILD('svc_user_mapping','/oracle/dump/utldir');

PL/SQL procedure successfully completed.

SQL>

4) archive 파일 추가(오픈할 아카이브 파일 등록) 
EXECUTE DBMS_LOGMNR.ADD_LOGFILE('/oracle/dump/arch3_37367_1_815933070.arc',1); 
EXECUTE DBMS_LOGMNR.ADD_LOGFILE('/oracle/dump/arch3_37368_1_815933070.arc',3); 
EXECUTE DBMS_LOGMNR.ADD_LOGFILE('/oracle/dump/arch3_37369_1_815933070.arc',3); 
....


5) 로그마이너 시작 
EXECUTE DBMS_LOGMNR.START_LOGMNR(dictfilename=>'/oracle/dump/utldir/svcc_logmnr.ora');


6) 로그마이너 종료 
exec dbms_logmnr.end_logmnr();


★ 실행결과 
--- dictionary 파일은 안가꼬오면 DB_ID dismatch Error발생 
SQL> EXECUTE DBMS_LOGMNR.START_LOGMNR(dictfilename=>'/oracle/dump/utldir/svc_user_mapping'); 
BEGIN DBMS_LOGMNR.START_LOGMNR(dictfilename=>'/oracle/dump/utldir/svc_user_mapping'); END;

* 
ERROR at line 1: 
ORA-01295: DB_ID mismatch between dictionary 
/oracle/dump/utldir/svc_user_mapping and logfiles 
ORA-06512: at "SYS.DBMS_LOGMNR", line 58 
ORA-06512: at line 1


★ 쿼리 참고 
--- 현재 사용중인 dictionary정보보기 
select DB_NAME,DB_ID from v$logmnr_dictionary;

--- 분석중인 로그파일 보기 
select filename from v$logmnr_logs;

--- 데이터 조회 
spool svcc_user_mapping_34300.log 
select TIMESTAMP,START_TIMESTAMP,COMMIT_TIMESTAMP,OPERATION,USERNAME,TABLE_NAME, SQL_REDO, SQL_UNDO 
from v$logmnr_contents 
where table_name='SVC_USER_MAPPING';

set lines 250 
set pages 300 
col USERNAME format a30 
col TABLE_NAME format a30 
col SQL_REDO format a50 
col SQL_UNDO format a50

spool svc_user_mapping_34700.log 
select to_char(TIMESTAMP,'YYYY/MM/DD/HH24/MI'),OPERATION,USERNAME,TABLE_NAME, SQL_REDO, SQL_UNDO 
from v$logmnr_contents 
where table_name='SVC_USER_MAPPING' and  operation='DELETE'; 
spool off 
