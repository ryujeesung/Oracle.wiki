drop 시에 실제 데이터는 존재하기 때문에

오라클 공식적으로 복구는 불가능하나 블록 구조로 데이터 유추는 가능하여

free space 를 모두 format 하는 임시테이블을 99%로 가득 빈데이터를 채우는 방법정도로 권고하였습니다.  





 

감사합니다. 




 

-----------------------------------------------------------------------------------------------------------------------------------------
1. drop 또는 truncate 를 통해 삭제된 table 의 실제 데이터 자체가 reformat 되는가? 
: 
drop table ~ purge 또는 truncate table 그리고 drop tablespace 나 drop user 와 같은 명령 모두 
관련된 segment 의 header 를 변경 그리고 딕셔너리의 정보만 변경함으로써 매우 빠른 삭제가 될 수 있도록 합니다. 
즉, 실제 데이터가 존재하는 extent 의 정보들은 free space 로 돌려버리고 실제로 zero-out 시킨다던지 하여 정리하지 않습니다. 

* truncate table: truncate table 은 내부적으로 extent 에 대한 deallocate 만 수행합니다. 
+++ https://docs.oracle.com/database/121/SQLRF/statements_10007.htm#SQLRF01707 
== 
Deallocates all space used by the removed rows except that specified by the MINEXTENTS storage parameter 
Sets the NEXT storage parameter to the size of the last extent removed from the segment by the truncation process 
== 

* drop table ~ purge: 이것도 extent 에 대한 release 로 보시면 됩니다. 
+++ https://docs.oracle.com/database/121/SQLRF/statements_9003.htm#SQLRF01806 
== 
Specify PURGE if you want to drop the table and release the space associated with it in a single step. If you specify PURGE, then the database does not place the table and its dependent objects into the recycle bin. 
== 

이는 OS 에서 파일 삭제와 비슷합니다. windows 나 unix/linux 환경 모두 파일에 대한 link 만 끊어버려 빠른 삭제가 되도록 합니다. 
그래서 undelete 관련 툴을 이용하면 복구가 되는 것도 끊어진 link 를 다시 연결함으로써 되는 것입니다. 

즉, 실제 데이터파일 내에서는 오라클 내에서는 free space 이나 실제 hex 데이터 자체는 데이터가 남아 있게 됩니다. 


2. drop / truncate 후 남아 있는 데이터를 이용하여 복구할 수 있는 방법은 있는지? 
: 
공식적으로는 삭제된 segment 의 남아 있는 정보를 이용한 복구 방법은 존재하지 않습니다. 

아래의 방법들은 백업을 이용한 방법이며, 삭제된 segment 의 extent 를 통해 복구하는 것은 아닙니다. 
+++ How to Recover From a DROP / TRUNCATE / DELETE TABLE with RMAN ( Doc ID 223543.1 ) 
+++ RMAN RECOVER TABLE Feature New to Oracle Database 12c ( Doc ID 1521524.1 ) 

3. drop / truncate 후 남아 있는 데이터를 이용하여 데이터를 엿볼수 있는지? 
: 
해당 블록의 실제 데이터 자체는 format 되지 않은 상태이므로 hex tool 등을 이용하면 내용을 볼수는 있을 것입니다. 
그리고 만약 삭제된 테이블의 구조를 알고 오라클 블록 내부 구조에 대해 지식이 있는 사람이라면 그 정보를 조합하여 데이터를 알아낼수도 있습니다. 

실제 alter system dump 와 같은 오라클 블록 덤프 명령을 떠보시더라도 정형화된 구조로 저장된 부분을 아실 수 있습니다. 

오라클 블록 구조는 다음에서 참고하실 수 있습니다. "Row Data" 부분이 실제 데이터 부분이며, 이 부분의 hex 툴로 직접적인 조회를 한다면 데이터를 엿볼수 있습니다. 
+++ https://docs.oracle.com/database/121/CNCPT/logical.htm#CNCPT250 


4. 세그먼트를 삭제할때 데이터까지 zero-out 시키는 방법 
: 
drop 또는 truncate 구문에서 직접적으로 free space 를 모두 format 시키는 방법은 없습니다. 

이에 가능한 방법이라면 해당 테이블스페이스의 free space 를 Manual 하게 format 하는 형태로 가면 됩니다. 
다음 문서에서 비슷하게 가이드 되고 있습니다. free space 에서 corrupt block 이 있을 때 format 시켜 corruption 을 해결하는 형태입니다. 
+++ How to Format Corrupted Block Not Part of Any Segment ( Doc ID 336133.1 ) 

위와 비슷한 형태로 이용하시면 되겠습니다. 즉, 다음과 같이 강제로 extent 를 할당하여 format 시키는 형태입니다. 빈 테이블을 만든 후 이것을 다시 purge 하는 형태로 가시면 됩니다. 
== 
Step 5 - Create a dummy table as user other than SYS and SYSTEM 
Step 7- Allocate space to the table from the affected datafile 
== 

위 방법 이외에는 확인되지 않습니다. 


5. 데이터파일 유출과 관련하여 권고하는 부분 
: 
데이터파일이 유출되면 어떠한 형태로든 파일 내의 데이터를 엿볼수 있습니다. 그래서 데이터파일 자체에 대한 암호화를 권고합니다. 
오라클 제품 내에서는 TDE(Transparent Data Encryption)가 있습니다. 제품 사용을 권고드립니다. 
+++ https://docs.oracle.com/database/121/ASOAG/introduction-to-transparent-data-encryption.htm#ASOAG10117 
