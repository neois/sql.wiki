ORA-00600[4193] 장애 해결 방안 ->https://adbancedteam.tistory.com/147

Startup
Database mounted.
1.ORA-01589: must use RESETLOGS or NORESETLOGS option for database open
-> Alter database open resetlogs;
2.ORA-01248:
-> alter database recover datafile 24;

-- Recovery시도 했으나 실패
SQL> RECOVER DATABASE;
ORA-00283: recovery session canceled due to errors
ORA-00264: no recovery required

-- 기존의 Controlfile을 가지고 복구 수행
SQL> RECOVER DATABASE USING BACKUP CONTROLFILE;
ORA-00279: change 922690 generated at 04/29/2008 15:25:51 needed for thread 1
ORA-00289: suggestion : D:\ARCHIVE\ARC00027.001
ORA-00280: change 922690 for thread 1 is in sequence #27

****ORA-00289:
SQL> alter database recover datafile 24;
alter database recover datafile 24
*
ERROR at line 1:
ORA-00279: change 818332336 generated at 04/05/2007 05:15:16 needed for thread
ORA-00289: suggestion : J:\ARCHIVE_DEST2\ARCRECON_S358351594984777.ARC
ORA-00280: change 818332336 for thread 1 is in sequence #35835

After it proposes you an archived log either:
1/ accept it with: alter database recover continue;
2/ change the name with: alter database recover logfile '<name>';
3/ stop with: alter database recover cancel;
 
You can also say it continues automatically without asking you for each log file, answer:
 
4/ alter database recover continue default;
Or start with:
5/ alter database recover automatic datafile 24;

RECOVER DATABASE USING BACKUP CONTROLFILE;
 CANCEL

http://blog.naver.com/PostView.nhn?blogId=blacksmail&logNo=150097888142

1. 에러 상황
  * Oracle 상당한 부하 중에강제 종료
  * 이후 서버 reboot 후 startup 실패
  * ORA-03113 에러 발생

$ sqlplus '/as sysdba'

SQL*Plus: Release 11.2.0.1.0 Production on Fri Jun 22 09:45:01 2018

Copyright (c) 1982, 2009, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area  784998400 bytes
Fixed Size                  2217464 bytes
Variable Size             432015880 bytes
Database Buffers          348127232 bytes
Redo Buffers                2637824 bytes
Database mounted.
ORA-03113: end-of-file on communication channel
Process ID: 2727
Session ID: 1 Serial number: 5

2. 문제파악

  * 다시 접속 후 startup 명령을 단계별로 수행하여 어느 부분이 문제 인지 파악

$ sqlplus '/as sysdba'

SQL*Plus: Release 11.2.0.1.0 Production on Fri Jun 22 09:47:02 2018

Copyright (c) 1982, 2009, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount
ORACLE instance started.

Total System Global Area  784998400 bytes
Fixed Size                  2217464 bytes
Variable Size             432015880 bytes
Database Buffers          348127232 bytes
Redo Buffers                2637824 bytes
SQL> alter database mount
  2  ;

Database altered.

SQL> alter database open;
alter database open
*
ERROR at line 1:
ORA-03113: end-of-file on communication channel
Process ID: 2824
Session ID: 1 Serial number: 3

3. 조치

  * 다시 접속하여 조치

$ sqlplus '/as sysdba'

SQL*Plus: Release 11.2.0.1.0 Production on Fri Jun 22 09:47:56 2018

Copyright (c) 1982, 2009, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount
ORACLE instance started.

Total System Global Area  784998400 bytes
Fixed Size                  2217464 bytes
Variable Size             432015880 bytes
Database Buffers          348127232 bytes
Redo Buffers                2637824 bytes
SQL> alter database mount;

Database altered.

SQL> recover database until cancel;
Media recovery complete.
SQL> alter database open resetlogs;

Database altered.

SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area  784998400 bytes
Fixed Size                  2217464 bytes
Variable Size             432015880 bytes
Database Buffers          348127232 bytes
Redo Buffers                2637824 bytes
Database mounted.
Database opened.
SQL>