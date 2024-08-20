## 자바07
* 자바 입출력
* 스트림이란?
    * Data source(File, Keyboard, 원격 컴퓨터): 데이터의 근원(소스)
    * Data Destination(파일, 모니터, 프린터, 메모리): 데이터가 최종적으로 도착하는 곳
    * 데이터 소스 ㅇ=====>ㅇ프로그램ㅇ=======>ㅇ 데이터 목적지
                    입력스트림                         출력스트림
ex)System클래스의 InputStream클래스 변수 -> in
                 PrintStream 클래스 변수 -> out/err
* 스트림의 특징
* Fifo구조
    * 단방향(읽는 스트림/쓰는 스트림 엄격히 구분)
    * 스트림에 들어간 데이터가 처리되기 전에는 스트림을 사용하는 스레드는 블럭킹에 빠진다.
* 유연한 구조
*스트림의 구분
    * 스트림에서 다루는 데이터가 무엇이냐에 따른 구분
+--바이트기반 스트림(1바이트 단위로 데이터가 이동)
+--케릭터기반 스트림(2바이트 단위로 데이터가 이동)
--> XXXWriter/Reader 한글등 텍스트 기반의 데이터
## 자바08
*  자바 네트워크 멀티 채팅 프로그램 완성
*  자바 컬렉션
    * List 컬렉션 : 순서가 있고, 중복 허용 함
         * ArrayList, Vector, LinkedList
    * Set 컬렉션 : 순서가 없고, 중복 허용 하지 않는다.
         * HashSet, HashTable
## 자바09
* 데이터베이스 입출력
* JDBC 프로그래밍
  * 드라이버 설치
    * Mysql.com - https://dev.mysql.com/downloads/installer/
       * 데이터 베이스 생성
       *  ex) create database contacts
       *  person 테이블 생성
       *  ex) create table person (name varchar(20), phone varchar(20), email varchar(20), age int(4));