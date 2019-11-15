### Delimiter 구분자로 임시 테이블 생성 반환하는 function

CREATE FUNCTION [dbo].[uFn_Split]  
 (@ListStr VARCHAR(8000)         
 ,@Delimiter VARCHAR(8000) = ',')   
/*  
SELECT * from dbo.uFn_Split('1,2,34,55',',')  
*/  
RETURNS @List TABLE (item bigint)  
  
BEGIN  
 DECLARE @sItem VARCHAR(8000)  
 SET @ListStr = REPLACE(@ListStr, '  
','')  
  
 WHILE CHARINDEX(@Delimiter,@ListStr,0) <> 0  
  BEGIN  
   SELECT  
    @sItem=RTRIM(LTRIM(SUBSTRING(@ListStr,1,CHARINDEX(@Delimiter,@ListStr,0)-1))),  
    @ListStr=RTRIM(LTRIM(SUBSTRING(@ListStr,CHARINDEX(@Delimiter,@ListStr,0)+LEN(@Delimiter),LEN(@ListStr))))  
  
    IF LEN(@sItem) > 0  
    INSERT INTO @List SELECT @sItem  
    END  
  
   IF LEN(@ListStr) > 0  
   INSERT INTO @List SELECT @ListStr --마지막 멤버 입력  
 RETURN  
END  
