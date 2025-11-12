SQL> desc dba_users;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 USERNAME				   NOT NULL VARCHAR2(128)
 USER_ID				   NOT NULL NUMBER
 PASSWORD					    VARCHAR2(4000)
 ACCOUNT_STATUS 			   NOT NULL VARCHAR2(32)
 LOCK_DATE					    DATE
 EXPIRY_DATE					    DATE
 DEFAULT_TABLESPACE			   NOT NULL VARCHAR2(30)
 TEMPORARY_TABLESPACE			   NOT NULL VARCHAR2(30)
 LOCAL_TEMP_TABLESPACE				    VARCHAR2(30)
 CREATED				   NOT NULL DATE
 PROFILE				   NOT NULL VARCHAR2(128)
 INITIAL_RSRC_CONSUMER_GROUP			    VARCHAR2(128)
 EXTERNAL_NAME					    VARCHAR2(4000)
 PASSWORD_VERSIONS				    VARCHAR2(17)
 EDITIONS_ENABLED				    VARCHAR2(1)
 AUTHENTICATION_TYPE				    VARCHAR2(8)
 PROXY_ONLY_CONNECT				    VARCHAR2(1)
 COMMON 					    VARCHAR2(3)
 LAST_LOGIN					    TIMESTAMP(9) WITH TIME ZONE
 ORACLE_MAINTAINED				    VARCHAR2(1)
 INHERITED					    VARCHAR2(3)
 DEFAULT_COLLATION				    VARCHAR2(100)
 IMPLICIT					    VARCHAR2(3)
 ALL_SHARD					    VARCHAR2(3)
 PASSWORD_CHANGE_DATE				    DATE

SQL> select count(*) as total_user_count from dba_users;
TOTAL_USER_COUNT
	      37
SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD1/system01.dbf
/u01/app/oracle/oradata/PROD1/sysaux01.dbf
/u01/app/oracle/oradata/PROD1/undotbs01.dbf
/u01/app/oracle/oradata/PROD1/users01.dbf

SQL> create user ad1 identified by ad1;

User created.
SQL> create user ad2 identified by ad2 default tablespace users;

User created.
SQL> create tablespace abhishek datafile'/u01/app/oracle/oradata/PROD1/abhishek01.dbf'size 50M autoextend on;
Tablespace created.
SQL> select name from v$datafile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/PROD1/system01.dbf
/u01/app/oracle/oradata/PROD1/sysaux01.dbf
/u01/app/oracle/oradata/PROD1/undotbs01.dbf
/u01/app/oracle/oradata/PROD1/abhishek01.dbf
/u01/app/oracle/oradata/PROD1/users01.dbf

SQL> create user ad3 identified by ad3 default tablespace abhishek;    
User created.

User created.
SQL> grant create session to ad1;
Grant succeeded.
SQL> grant create table to ad2;

SQL> desc dba_tables;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER					   NOT NULL VARCHAR2(128)
 TABLE_NAME				   NOT NULL VARCHAR2(128)
 TABLESPACE_NAME				    VARCHAR2(30)
 CLUSTER_NAME					    VARCHAR2(128)
 IOT_NAME					    VARCHAR2(128)
 STATUS 					    VARCHAR2(8)
 PCT_FREE					    NUMBER
 PCT_USED					    NUMBER
 INI_TRANS					    NUMBER

SQL> desc dba_roles;
 Name														  		 Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ROLE														   		NOT NULL VARCHAR2(128)
 ROLE_ID													  		 NOT NULL NUMBER
 PASSWORD_REQUIRED													    	VARCHAR2(8)
 AUTHENTICATION_TYPE													    	VARCHAR2(11)
 COMMON 														   		 VARCHAR2(3)
 ORACLE_MAINTAINED													    		VARCHAR2(1)
 INHERITED														   		 VARCHAR2(3)
 IMPLICIT														   		 VARCHAR2(3)
 EXTERNAL_NAME														    		VARCHAR2(4000)

create role role1;

Role created.

SQL> select role_id, role,PASSWORD_REQUIRED from dba_roles where role='role1';

no rows selected
SQL> select role_id, role,PASSWORD_REQUIRED from dba_roles where role='ROLE1';

   ROLE_ID ROLE 															    PASSWORD
---------- -------------------------------------------------------------------------------------------------------------------------------- --------
       112 ROLE1															    NO

SQL> grant select,update on scott.emp to role1;

SQL> desc role_tab_privs;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ROLE															    VARCHAR2(128)
 OWNER															    VARCHAR2(128)
 TABLE_NAME														    VARCHAR2(128)
 COLUMN_NAME														    VARCHAR2(128)
 PRIVILEGE														    VARCHAR2(40)
 GRANTABLE														    VARCHAR2(3)
 COMMON 														    VARCHAR2(3)
 INHERITED														    VARCHAR2(3)

SQL> grant role1 to ad1;

SQL> desc dba_roles;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ROLE														   NOT NULL VARCHAR2(128)
 ROLE_ID													   NOT NULL NUMBER
 PASSWORD_REQUIRED													    VARCHAR2(8)
 AUTHENTICATION_TYPE													    VARCHAR2(11)
 COMMON 														    VARCHAR2(3)
 ORACLE_MAINTAINED													    VARCHAR2(1)
 INHERITED														    VARCHAR2(3)
 IMPLICIT														    VARCHAR2(3)
 EXTERNAL_NAME														    VARCHAR2(4000)

SQL> grant select,update on scott.emp to role1;
Grant succeeded.

SQL> desc role_tab_privs;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 ROLE						    VARCHAR2(128)
 OWNER						    VARCHAR2(128)
 TABLE_NAME					    VARCHAR2(128)
 COLUMN_NAME					    VARCHAR2(128)
 PRIVILEGE					    VARCHAR2(40)
 GRANTABLE					    VARCHAR2(3)
 COMMON 					    VARCHAR2(3)
 INHERITED					    VARCHAR2(3)

SQL> select ROLE,OWNER,TABLE_NAME,PRIVILEGE,GRANTABLE from role_tab_privs where role='ROLE1';
ROLE		OWNER		TABLE_NAME	     PRIVILEGE	     GRANTABLE
--------------- --------------- -------------------- --------------- ----------
ROLE1		SCOTT		EMP		     UPDATE	     NO
ROLE1		SCOTT		EMP		     SELECT	     NO
SQL> create user sha_1 identified by sha_1;

User created.

SQL> grant ROLE1 to sha_1;

Grant succeeded.
SQL> grant create session to role2;

Grant succeeded.
SQL> grant role2 to sha_1;

Grant succeeded.

SQL> select * from scott.emp;
EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

revoke ROLE1 from sha_1;

Revoke succeeded.

SQL> create profile profile_1 limit failed_login_attempts 5 inactive_account_time 60;

Profile created.

SQL> alter user ad1 profile profile_1;

User altered.
