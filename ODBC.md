# ODBC

ODBC는 윈도우에서 정해진 데이터베이스에 접근하는 표준 규격이다. ODBC는 SQL 표준 인터페이스에 근간을 두고 서로다른 데이터 베이스에 맞는 요청으로 자동 변환하여 사용할 수 있게 만들어 준다. 따라서 서로 다른 데이터 베이스의 API를 몰라도 ODBC 인터페이스에서 정해진 방식만 따라가면 그 데이터 베이스를 사용할 수 있다. 이를 위해 각 DB별로 별도의 모듈 및 드라이버가 필요하다.
대부분의 DBMS들이 ODBC를 지원하기 위한 드라이버를 제공하고 있다.

### ODBC에 DB 등록하기
ODBC로 데이터베이스에 접근하기 위해서는, 사용하고자 하는 DBMS를 ODBC관리자에서 추가한 뒤에 사용해야 한다. 
자세한 내용은 [링크](http://blog.danggun.net/1003)

### ODBC 준비하기

DB에 연결하기 위해서 먼저 ODBC에 사용되는 핸들을 생성해야 한다. 
```
SQL_HANDLE_ENV  - ENVIRONMENT 환경 핸들
SQL_HANDLE_DBC  - CONNECTION 연결 핸들
SQL_HANDLE_STMT – STATEMENT 명령문 핸들
SQL_HANDLE_DESC – DESCRIPTOR 표현 핸들
```

* ODBC 핸들 할당받기

```c++
SQLRETURN SQLAllocHandle( //핸들 할당하는 함수
    SQLSMALLINT HandleType, //핸들의 타입
    SQLHANDLE InputHandle,  //새로 만들어질 핸들의 부모 핸들
    SQLHANDLE* OutputHandlePtr //핸들을 저장할 핸들변수
); 
```

* DB 연결 : 생성된 핸들을 가지고 디비에 접속한다.

```c++
SQLRETURN SQLDriverConnect(
        SQLHDBC         ConnectionHandle,      // DB 연결 핸들
        SQLHWND         WindowHandle,         // 윈도우 핸들 (사용안함)
        SQLCHAR *       InConnectionString,     // 연결 디비 이름
        SQLSMALLINT     StringLength1,          // 연결 문자열의 길이
        SQLCHAR *       OutConnectionString,    //   ID
        SQLSMALLINT     BufferLength,           //   연결 완료된 문자열의 크기 
        SQLCHAR *       OutConnectionString,    //   PW
        SQLSMALLINT *   StringLength2Ptr,       //   연결 완료된 문자열의 길이         
        SQLUSMALLINT    DriverCompletion       // 연결 옵션
);
```

### DB 명령어 실행하기

1. 생성된 명령문 핸들에 받을 데이터 형식(속성, 값 저장 변수 등)을 바인딩한다.
2. 바인딩한 명령어 핸들로 명령어를 실행하고 값을 받아온다.

* 명령어 핸들 바인딩

```c++
SQLRETURN SQLBindCol(
        SQLHSTMT     StatementHandle,  // SQL 명령문 핸들
        SQLUSMALLINT ColumnNumber,     // 열 값의 순서 (1부터 시작)
        SQLSMALLINT  TargetType,       // 열 값의 데이터형 (C Data Type)
        SQLPOINTER   TargetValuePtr,   // 바인딩될 변수
        SQLINTEGER   BufferLength,     // 바인딩될 변수의 크기       
        SQLLEN *     StrLen_or_Ind     // 열 값의 길이OR상태값을 반환 받을 변수
); 
```

* 쿼리 실행

```c++
SQLRETURN SQLExecDirect(
        SQLHSTMT        StatementHandle,        // SQL 명령문 핸들
        SQLCHAR *       StatementText,          // 실행될 SQL 문
        SQLINTEGER      TextLength              // 실행될 SQL 문의 길이
); 
```

* 쿼리 결과 값 받기
```c++
SQLRETURN SQLFetch(
        SQLHSTMT        StatementHandle         // SQL 명령문 핸들
);
```

### 연결 종료

1. 명령문 핸들 종료, 할당 해제
2. 연결 핸들을 끊고 할당 해제
3. 다른 핸들 할당 해제
4. 순서대로 실행 코드

```c++
SQLCloseCursor( hStmt );                        // STEP 1
SQLFreeHandle( SQL_HANDLE_STMT, hStmt );        // STEP 2
SQLDisconnect( hDBC );                          // STEP 3
SQLFreeHandle( SQL_HANDLE_DBC, hDBC );          // STEP 4
SQLFreeHandle( SQL_HANDLE_ENV, hENV );
```

# ADO

ADO(ActiveX Data Object)는 ODBC에 접근하기 위해 마이크로소프트에서 표준으로 제작된 컴포넌트 오브젝트 모델 객체/API들의 
집합을 말한다. 프로그래밍 언어와 ODBC사이에 원활한 접근을 위해 만들어진 객체 지향형 인터페이스라고 생각하면 될듯. 사용자는 SQL또는 ODBC 접근 방식을 잘 몰라도 좀 더 간단하게 DB에 요청을 날릴 수 있다. 

### 