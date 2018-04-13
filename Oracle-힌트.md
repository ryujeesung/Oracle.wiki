-  USE_CONCAT은 테이블 join merge 시에 union all 를 통해 중복제거 없이 JOIN하는 힌트

 -  USE_NL은 테이블 명을 넣고 Full Scan 안될(innertable) Table을 적음

 

  AUTH 테이블을 을 먼저 FullScan 하고 CNSD에서 검색한다.

 

  CNSD : 45618개

  AUTHREQ : 13643개 -> 조건절까지!!!

 

 

/*+ USE_CONCAT USE_NL(CNSD AUTHREQ) */

 
