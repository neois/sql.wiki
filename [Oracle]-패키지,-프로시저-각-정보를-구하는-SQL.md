-- 패키지.프로시저 내용
   SELECT ARGUMENT_NAME,DATA_TYPE,IN_OUT,SEQUENCE  FROM   all_arguments
    WHERE object_id =
    (SELECT object_id FROM all_objects WHERE owner = 'owner명'
    AND object_name ='패키지명'
    AND object_type ='PACKAGE')
    AND OBJECT_NAME='프로시저명'
    ORDER BY Object_Name, Overload, Sequence
   
   -- 프로시저 내용
   SELECT  ARGUMENT_NAME,DATA_TYPE,IN_OUT,SEQUENCE  FROM   all_arguments
    WHERE  object_id =
    (SELECT object_id FROM all_objects WHERE owner = 'owner명'
    AND object_name ='프로시저명'
    AND object_type ='PROCEDURE')
    ORDER BY Object_Name, Overload, Sequence

개인적으로는 이렇게 불러다가
각 파라미터의 정보등을 비교하여 자동으로 패키지, 프로시저를 호출하는 함수를 만들어 쓰고 있다.
