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