# Backend Interview Bible Index

> [!info]
> 이 문서는 실제로 생성된 핸드북 문서를 분야별로 탐색하기 위한 통합 목차입니다.
> 앞으로 작성할 문서와 진행 상태는 [[ROADMAP]]에서 관리합니다.

## Quick Navigation

- [[HANDBOOK-INDEX#01 Java Core|01 Java Core]]
- [[HANDBOOK-INDEX#02 Spring|02 Spring]]
- [[HANDBOOK-INDEX#03 Database|03 Database]]
- [[HANDBOOK-INDEX#04 Data Structure|04 Data Structure]]
- [[HANDBOOK-INDEX#05 Algorithm|05 Algorithm]]
- [[HANDBOOK-INDEX#06 JVM|06 JVM]]
- [[HANDBOOK-INDEX#07 Network|07 Network]]
- [[HANDBOOK-INDEX#08 Operating System|08 Operating System]]
- [[HANDBOOK-INDEX#09 System Design|09 System Design]]
- [[HANDBOOK-INDEX#10 Project Experience|10 Project Experience]]
- [[HANDBOOK-INDEX#11 Behavioral|11 Behavioral]]

## Project Navigation

- [[README|프로젝트 소개]]
- [[ROADMAP|전체 로드맵]]
- [[AGENTS|문서 작성 규칙]]

## 01 Java Core

- [[01-Java-Core/001-Java-Architecture|Java 아키텍처]] — Java 플랫폼의 컴파일, 실행 계층과 운영 관점
- [[01-Java-Core/002-JVM-vs-JRE-vs-JDK|JVM vs JRE vs JDK]] — 실행 머신, 런타임 환경, 개발 도구와 현대 배포 모델의 차이
- [[01-Java-Core/003-Java-Compilation-Process|Java 컴파일 과정]] — 소스 분석부터 Class File 생성, 빌드 호환성과 운영 진단
- [[01-Java-Core/004-Class-File-and-Bytecode|Class File & Bytecode]] — JVM Class File 구조, 바이트코드 명령어와 운영 진단
- [[01-Java-Core/005-Object-Class|Object Class]] — Java 객체 계층의 루트와 공통 메서드 계약
- [[01-Java-Core/006-String|String]] — 불변 문자열, 값 비교, 인코딩과 운영 이슈
- [[01-Java-Core/007-String-Pool|String Pool]] — 문자열 리터럴 공유, intern 동작과 운영상 주의점
- [[01-Java-Core/008-StringBuilder-vs-StringBuffer|StringBuilder vs StringBuffer]] — 가변 문자열 누적, 동기화 차이와 운영 성능 고려
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]] — 객체 동등성 계약, 해시 컬렉션과 운영 버그
- [[01-Java-Core/010-equals-vs-double-equals|== vs equals()]] — 참조 동일성과 논리적 동등성 비교 기준
- [[01-Java-Core/011-Immutable-Object|Immutable Object]] — 불변 객체 설계, 방어적 복사와 동시성 공유 안정성
- [[01-Java-Core/031-HashMap|HashMap]] — 해시 기반 Map 구조, 충돌 처리, resize와 운영 성능 이슈
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]] — 한 Key의 원자 연산, 가변 Value와 동시 갱신의 보장 범위
- [[01-Java-Core/048-Stream-API|Stream API]] — 지연 파이프라인, Collectors 그룹화·집계·분할과 중복·병렬 처리의 경계
- [[01-Java-Core/049-Optional|Optional]] — 결과 부재 계약, 기본값 평가·map·flatMap과 예외·반환 타입의 경계
- [[01-Java-Core/051-Process-vs-Thread|Process vs Thread]] — JVM 프로세스와 스레드 실행 단위, 운영 진단 관점
- [[01-Java-Core/058-Thread-Pool|Thread Pool]] — worker와 큐 제한, 거절 정책, 풀 고갈과 운영 진단
- [[01-Java-Core/061-Race-Condition|Race Condition]] — 경쟁 순서 재현, 갱신 유실과 업무 원자성 경계
- [[01-Java-Core/063-Thread-Safety|Thread Safety]] — 불변 조건, 안전한 공개와 공유 상태 설계
- [[01-Java-Core/065-synchronized|synchronized]] — 모니터 상호 배제, 가시성, 락 경합과 운영 진단
- [[01-Java-Core/Java-Deep-Dive-Interview|Java 기본·동시성 꼬리 질문 면접]] — 기본 개념에서 이어지는 8세트·32문항, 짧은 답변과 자연스러운 꼬리 질문

## 02 Spring

- [[02-Spring/082-IoC|IoC (Inversion of Control)]] — 컨테이너의 생성·조립 책임, Bean 정의와 관리 범위
- [[02-Spring/083-Dependency-Injection|DI (Dependency Injection)]] — 생성자 주입, 구현 선택과 테스트 대역·순환 의존성
- [[02-Spring/084-Bean-Lifecycle|Bean Lifecycle]] — 주입·초기화·후처리·종료 순서와 프록시 적용 시점
- [[02-Spring/091-Spring-AOP|Spring AOP]] — 프록시·Advice·Pointcut, 자기 호출과 Boot 설정의 경계
- [[02-Spring/181-Spring-Transaction|Spring Transaction]] — 업무 경계와 자원 참여, 실제 DB 커밋·롤백
- [[02-Spring/182-Transactional|@Transactional]] — 프록시 적용, 예외별 롤백과 자기 호출
- [[02-Spring/183-Transaction-Propagation|Propagation]] — REQUIRED·REQUIRES_NEW·NESTED와 최종 커밋 결과
- [[02-Spring/185-Read-Only-Transaction|Read Only Transaction]] — 읽기 전용 힌트, 참여 규칙과 ORM·라우팅의 경계

## 03 Database

- [[03-Database/184-Isolation-Level|Isolation Level]] — 관찰 이상과 DB별 보장, 두 연결의 조회 비교
- [[03-Database/186-Optimistic-Lock|Optimistic Lock]] — 원자적 버전 검사, 충돌 탐지와 최신 상태 재시도
- [[03-Database/187-Pessimistic-Lock|Pessimistic Lock]] — 선점 락의 트랜잭션 범위, 대기·타임아웃·교착 비용

## 04 Data Structure

*No chapters created yet.*

## 05 Algorithm

*No chapters created yet.*

## 06 JVM

- [[06-JVM/JVM-Production-Interview|JVM·운영 꼬리 질문 면접]] — GC·OOM·JIT·진단 도구 8세트·32문항, TLAB·클래스 로딩은 선택 심화

## 07 Network

*No chapters created yet.*

## 08 Operating System

*No chapters created yet.*

## 09 System Design

*No chapters created yet.*

## 10 Project Experience

*No chapters created yet.*

## 11 Behavioral

*No chapters created yet.*

## Recently Added

- [[01-Java-Core/049-Optional|Optional]] — 결과 부재 계약, 기본값 평가·map·flatMap과 예외·반환 타입의 경계
- [[01-Java-Core/048-Stream-API|Stream API]] — 지연 파이프라인, Collectors 그룹화·집계·분할과 중복·병렬 처리의 경계
- [[02-Spring/181-Spring-Transaction|Spring Transaction]] — 업무 경계와 자원 참여, 실제 DB 커밋·롤백
- [[02-Spring/182-Transactional|@Transactional]] — 프록시 적용, 예외별 롤백과 자기 호출
- [[02-Spring/183-Transaction-Propagation|Propagation]] — REQUIRED·REQUIRES_NEW·NESTED와 최종 커밋 결과
- [[03-Database/184-Isolation-Level|Isolation Level]] — 관찰 이상과 DB별 보장, 두 연결의 조회 비교
- [[02-Spring/185-Read-Only-Transaction|Read Only Transaction]] — 읽기 전용 힌트, 참여 규칙과 ORM·라우팅의 경계
- [[03-Database/186-Optimistic-Lock|Optimistic Lock]] — 원자적 버전 검사, 충돌 탐지와 최신 상태 재시도
- [[03-Database/187-Pessimistic-Lock|Pessimistic Lock]] — 선점 락의 트랜잭션 범위, 대기·타임아웃·교착 비용
- [[02-Spring/082-IoC|IoC (Inversion of Control)]] — 컨테이너의 생성·조립 책임, Bean 정의와 관리 범위
- [[02-Spring/083-Dependency-Injection|DI (Dependency Injection)]] — 생성자 주입, 구현 선택과 테스트 대역·순환 의존성
- [[02-Spring/084-Bean-Lifecycle|Bean Lifecycle]] — 주입·초기화·후처리·종료 순서와 프록시 적용 시점
- [[02-Spring/091-Spring-AOP|Spring AOP]] — 프록시·Advice·Pointcut, 자기 호출과 Boot 설정의 경계
- [[01-Java-Core/Java-Deep-Dive-Interview|Java 기본·동시성 꼬리 질문 면접]] — 기본 개념에서 이어지는 8세트·32문항, 짧은 답변과 자연스러운 꼬리 질문
- [[06-JVM/JVM-Production-Interview|JVM·운영 꼬리 질문 면접]] — GC·OOM·JIT·진단 도구 8세트·32문항, TLAB·클래스 로딩은 선택 심화
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]] — 한 Key의 원자 연산, 가변 Value와 동시 갱신의 보장 범위
- [[01-Java-Core/061-Race-Condition|Race Condition]] — 경쟁 순서 재현, 갱신 유실과 업무 원자성 경계
- [[01-Java-Core/063-Thread-Safety|Thread Safety]] — 불변 조건, 안전한 공개와 공유 상태 설계
- [[01-Java-Core/065-synchronized|synchronized]] — 모니터 상호 배제, 가시성, 락 경합과 운영 진단
- [[01-Java-Core/058-Thread-Pool|Thread Pool]] — worker와 큐 제한, 거절 정책, 풀 고갈과 운영 진단
- [[01-Java-Core/031-HashMap|HashMap]] — 해시 기반 Map 구조, 충돌 처리, resize와 운영 성능 이슈
- [[01-Java-Core/011-Immutable-Object|Immutable Object]] — 불변 객체 설계, 방어적 복사와 동시성 공유 안정성
- [[01-Java-Core/010-equals-vs-double-equals|== vs equals()]] — 참조 동일성과 논리적 동등성 비교 기준
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]] — 객체 동등성 계약, 해시 컬렉션과 운영 버그
- [[01-Java-Core/008-StringBuilder-vs-StringBuffer|StringBuilder vs StringBuffer]] — 가변 문자열 누적, 동기화 차이와 운영 성능 고려
- [[01-Java-Core/051-Process-vs-Thread|Process vs Thread]] — JVM 프로세스와 스레드 실행 단위, 운영 진단 관점
- [[01-Java-Core/007-String-Pool|String Pool]] — 문자열 리터럴 공유, intern 동작과 운영상 주의점
- [[01-Java-Core/006-String|String]] — 불변 문자열, 값 비교, 인코딩과 운영 이슈
- [[01-Java-Core/005-Object-Class|Object Class]] — Java 객체 계층의 루트와 공통 메서드 계약

