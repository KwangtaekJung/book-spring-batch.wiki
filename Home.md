## [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)
## 스프링 배치 완벽 가이드 2/e
- Michael T.Minella

### 예제 코드 다운로드
- https://github.com/Apress/def-guide-spring-batch
- https://github.com/AcornPublishing/definitive-spring-batch

# 목차

## 1장. 배치와 스프링
- 배치 처리의 역사
- 배치가 직면한 과제
- 왜 자바로 배치를 처리하는가?
- 스프링 배치의 기타 사용 사례
- 스프링 배치 프레임워크
  - 스프링으로 잡 정의하기
  - 잡 관리하기
  - 로컬 및 리모트 병렬화
  - I/O 표준화하기
  - 나머지 스프링 배치 에코 시스템
  - 그리고 스프링의 모든 기능
- 이 책의 진행 방식
- 요약

## 2장. 스프링 배치
- 배치 아키텍처
  - 잡과 스텝
  - 잡 실행
  - 병렬화
  - 문서
- 프로젝트 초기 설정
  - 스프링 배치 내려받기
- Hello, World! 법칙
- 잡 실행하기
  > SpringBoot > JobLauncherCommandLineRunner > JobLauncher > Job > Step > Tasklet  
  > 메인 메서드에서 스프링 부트를 부트스트랩할 때 ApplicationContext가 생성되고, JobLauncherCommandLineRunner가 실행되며 등록된 모든 Job이 수행된다.
- 요약

## 3장. 예제 잡 애플리케이션
- 애자일 개발 이해하기
  - 사용자 스토리로 요구 사항 포착하기
  - 테스트 주도 개발로 설계하기
  - 버전 관리 시스템 사용하기
  - 좋은 개발 환경에서 작업하기
- 은행 거래명세서 잡의 요구 사항 이해하기
- 배치 잡 설계하기
  - 잡의 처리 흐름
  - 데이터 모델 이해하기
- 요약

## 4장. 잡과 스텝 이해하기
- 잡 소개하기
  - 처음부터 끝까지 독립적으로 실행할 수 있는 고유하며 순서가 지정된 여러 스텝의 목록
  - 잡의 생명주기 따라 가보기
- 잡 구성하기
  - 잡의 기본 구성
    - JobRepository를 위한 Database 설정 -> JDBC를 지원하는 어떠한 데이터베이스를 사용해도 무방하다.
      - 방법1) application.properties에서 자동 구성되도록 설정: spring.batch.jdbc.initialize-schema=always
      - 방법2) spring-batch-core에서 DB에 맞는 schema 파일 내용을 복사해서 DB에서 수동으로 테이블 생성하는 방법
  - 잡 파라미터
    - Program arguments
    - spring.batch.job.names `=> Program arguments로 job.name이 넘오오면 해당 값과 일치하는 Job만 실행시킨다.`
  - 잡 리스너 적용하기
  - ExecutionContext
  - ExecutionContext 조작하기
- 스텝 알아보기
  - 태스크릿 처리와 청크 처리 비교
    - 태스크릿 처리
    > Tasklet 인터페이스를 사용해 개발자는 Tasklet.execute 메서드가 RepeatStatus.FINISHED를 반환할 때까지  
    > 트랜잭션 범위 내에서 반복적으로 실행되는 코드 블록을 만들 수 있다.  
    - 청크 기반 처리
    > 최소 2~3개의 주요 컴포넌트(ItemReader, 필수는 아닌 ItemProcessor, ItemWriter)로 구성된다.  
    > 스프링 배치는 이러한 컴포넌트를 사용해 레코드를 청크 또는 레코드 그룹 단위로 처리한다.  
    > 각 청크는 자체 트랜잭션으로 실행되며, 처리에 실패했다면 마지막으로 성공한 트랜잭션 이후부터 다시 시작할 수 있다.  
    > Reader와 Processor에서는 1건씩 다뤄지고, Writer에선 Chunk 단위로 처리된다는 것만 기억하시면 됩니다. (중요!!)
      - 참고: [6. Spring Batch 가이드 - Chunk 지향 처리](https://jojoldu.tistory.com/331)
  - 스텝 구성
    - Tasklet 인터페이스 직접 구현
    - 그 밖의 여러 다른 유형의 태스크릿 이해하기
      - CallableTaskletAdapter
      - MethodInvokingTaskletAdapter `->사용자가 작성한 코드(일반 POJO)를 마치 태스크릿 스텝처럼 실행되도록 하는 것`
      - SystemCommandTasklet
    - 청크 기반 스텝
    - 스텝 리스너 (StepExecutionListener)
  - 스텝 플로우
    - 플로우 외부화하기
      - 스텝의 시퀀스를 독자적인 플로우로 만드는 방법
      - Flow Step을 사용하는 방법
      - Job 내에서 다른 Job을 호출하는 방법 `-> Job Step 사용하기`
- 요약

## 5장. JobRepository와 메타데이터
> 상태 관리는 대량 데이터 처리 시 중요한데,  
> 스프링 배치는 핵심 기능의 하나로 잡의 상태 관리 기능을 제공한다.  
- JobRepository란?
  - 관계형 데이터베이스 사용하기
  - 인메모리 JobRepository
- 배치 인프라스트럭처 구성하기
  - BatchConfigurer 인터페이스
  - JobRepository 커스터마이징하기
    > ApplicationContext에 두 개 이상의 데이터 소스가 존재하는 경우에 커스터마이징을 한다.  
    > 예를 들어 업무 데이터 용도의 데이터 소스와 JobRepository 용도의 데이터 소스가 별도로 각각 존재하는 경우이다.
  - TransactionManager 커스터마이징하기
  - JobExplorer 커스터마이징하기
  - JobLauncher 커스터마이징하기
  - 데이터베이스 구성하기
- 잡 메타데이터 사용하기
  - JobExplorer
- 요약

## 6장. 잡 실행하기
- 스프링 부트로 배치 잡 시작시키기
  > 스프링 부트가 ApplicationContext 내에 구성된 모든 CommandLineRunner를 실행할 때,  
  > 클래스 패스에 spring-boot-starter-batch가 존재한다면  
  > JobLauncherCommandLineRunner는 컨텍스트 내에서 찾아낸 모든 잡을 실행한다.
- REST 방식으로 잡 실행하기
  - 쿼츠를 사용해 스케줄링하기
- 잡 중지하기
  - 자연스러운 완료
    - COMPLETED BatchStatus로 Job이 완료되면 동일한 JobParameter를 사용해 새로운 JobInstance를 다시 생성할 수 없다.
    - 매일 실행해야 하는 Job은 타임스탬프를 파라미터로 추가하는 JobParametersIncrementer 구현체를 개발하는 것이 바람직하다.
  - 프로그래밍적으로 중지하기
    - 중지 프랜지션 사용하기
      - AtterStep 메서드에서 ExitStatus.STOPPED를 반환한다.
    - StepExecution을 사용해 중지하기
      - BeforeStep에서 StepExection.setTerminatorOnly() 메서드를 호출한다.
  - 오류 처리
- 재시작 제어하기
  - 잡의 재시작 방지하기
    - preventRestart()
  - 재시작 횟수를 제한하도록 구성하기
    - startLimit
  - 완료된 스텝을 재실행하기
    - COMPLETED된 Job을 재실행하는 방법은 없다. 하지만 Step은 가능하다.
    - StepBuilder의 allowStartIfComplete() 사용한다.
- 요약

## 7장. ItemReader
- ItemReader 인터페이스
- 파일 입력
  - 플랫 파일
  - XML
- JSON
- 데이터베이스 입력
  - JDBC
  - 하이버네이트
  - JPA
  - 저장 프로시저
    > 특정 유형의 클라이언트가 향 후 수행할 수 있도록 데이터베이스에 저장한 해당 데이터 베이스 전용 코드의 집합
  - 스프링 데이터
    > 기본적인 데이터 저장소의 특징을 유지하면서도, 친숙하고 일관된 스프링 기반의 데이터 접근 프로그래밍 모델을 제공하는 
- 기존 서비스
- 커스텀 입력
- 에러 처리
  - 레코드 건너뛰기
    > skip(), skipLimit(), noSkip() 등의 메서드를 이용한다.
  - 잘못된 레코드 로그 남기기
    > @OnReadError 애너테이션을 추가한 POJO를 사용하는 방법
  - 입력이 없을 때의 처리
    > StepListener의 @AfterStep를 사용하는 방법
- 요약

## 8장. ItemProcessor
- ItemProcessor 소개
- 스프링 배치의 ItemProcessor 사용하기
  - ValidatingItemProcessor
  - ItemProcessorAdapter
  - ScriptItemProcessor
  - CompositeItemProcessor
    - ClassifierCompositeItemProcessor
    > 구현체로 사용할 ItemProcessor를 선택한다.  
    > 분류기의 classify 메서드는 입력 아이템을 받아들이고 해당 아이템을 처리할 적절한 ItemProcessor를 반환하도록 구현해야 한다.
- ItemProcessor 직접 만들기
  - 아이템 필터링하기
- 요약

## 9장. ItemWriter
- ItemWriter 소개
  > Step은 ItemReader를 사용해 각 아이템을 개별적으로 읽은 뒤 ItemProcessor에게 전달해 필요한 처리를 수행한다.  
  > 이러한 과정은 처리된 아이템 수가 하나의 청크를 완성할 때까지 계속된다.
- 파일 기반 ItemWriter
  - FlatFileItemWriter
    - shouldDeleteIfEmpty, shouldDeleteIfExists, append
  - StaxEventItemWriter
- 데이터베이스 기반 ItemWriter
  - JdbcBatchItemWrite
    > 데이터 한 건마다 SQL문을 한번씩 호출하는 대신 하나의 청크에 대한 모든 SQL문을 한 번에 실행하기 위해  
    > PreparedStatement의 배치 업데이트 기능을 사용한다.  
    > 이렇게 하면 성능을 크게 향상 시킬 수 있으면서도 데이터 변경 실행을 현재 트랜잭션 내에서 할 수 있다. 
  - HibernateItemWriter
  - JpaItemWriter
- 스프링 데이터의 ItemWriter
  - 몽고DB
    > 몽고DB는 고성능, 고확장성 데이터 저장소로 기업에게 매력적이다.  
    > 시장에서 가장 널리 사용되는 NoSQL 데이터 저장소일 수 있지만, 문서 저장 방식이 모든 사례에 적합한 것은 아니다.
  - 네오4j
    > 업계 최고의 그래프 데이터 베이스
  - 피보탈 젬파이어와 아파치 지오드
    > 피보탈 젬파이어: 인메모리 데이터 그리드이며 핵심은 고성능 분산 HashMap이다.  
    > 아파치 지오드: 젬파이어의 오픈소스 버전
  - 리포지터리
- 그 밖의 출력 방식을 위한 ItemWriter
  - ItemWriterAdapter
    > 기존 스프링 서비스를 ItemWriter로 사용하는 방법이다.  
    > ItemWriterAdapter가 호출하는 메서드는 현재 스텝에서 처리 중인 타입의 아규먼트 단 하나만 받아들여야 한다.  
  - PropertyExtractingDelegatingItemWriter
  - JmsItemWriter
    > JMS(Java Messaging Service)는 둘 이상의 엔드포인트 간에 통신하는 메시지향(message-oriented) 적인 방식이다.  
  - SimpleMailMessageItemWriter
- 여러 자원을 사용하는 ItemWriter
  - MultiResourceItemWriter
  - CompositeItemWriter
  - ClassifierCompositeItemWriter
- 요약

## 10장. 예제 애플리케이션
- 거래명세서 잡 검토하기
- 새 프로젝트 초기 구성하기
- 갱신할 고객 정보 가져오기
  - 고객 ID 유효성 검사하기
  - 고객 정보 갱신
- 거래 정보 가져오기
  - 거래 정보 읽어오기
  - 거래 정보 기록하기
- 잔액에 거래 내역 적용하기
  - 거래 데이터 읽어오기
  - 계좌 잔액 갱신하기
- 월별 거래명세서 생성하기
  - 거래명세서 데이터 가져오기
  - Statement 객체에 계좌 정보 추가하기
  - 거래명세서 생성하기
- 요약

## 11장. 확장과 튜닝
- 배치



 처리 프로파일링하기
  - VisualVM 알아보기
  - 스프링 배치 애플리케이션 프로파일링하기
    - CPU 프로 파일링
    - Memory 프로 파일
- 잡 확장하기
  - 다중 스레드 스텝
    - Job의 각 Step 내에서 아이템의 청크를 병렬로 처리하는 기
  - 병렬 스텝
  - 병렬 스텝 구성하기
    - FlowBuilder의 split 메서드를 사용한다.
    - split 메서드는 TaskExecutor를 아규먼트로 받아서 SplitBuilder를 반환한다.
  - AsyncItemProcessor와 AsyncItemWriter
    - 배치 처리의 병목이 될 가능성이 높은 ItemProcessor 부분만 병렬 처리하는 방식이다.
    - ItemProcessor의 실행 결과로써 Future가 ItemWriter로 전달되므로 AsyncIntemProcessor과 AsyncItemWriter를 함께 사용해야 한다.
  - 파티셔닝
  - 원격 청킹
- 요약

## 12장. 클라우드 네이티브 배치
- 12요소 애플리케이션
  - 코드베이스
  - 의존성
  - 구성
  - 백엔드 서비스
  - 빌드, 릴리스, 실행
  - 프로세스
  - 포트 바인딩
  - 동시성
  - 폐기 가능
  - 개발/운영 환경 일치
  - 로그
  - 관리자 프로세스
- 간단한 배치 잡
- 서킷 브레이커
- 구성 외부화
  - 스프링 클라우드 컨피그
  - 유레카를 사용한 서비스 바인딩
- 배치 처리 오케스트레이션
  - 유레카를 사용한 서비스 바인딩
- 요약
## 13장. 배치 처리 테스트하기
- JUnit과 Mockito를 사용한 단위 테스트
  - JUnit
  - 목(Mock) 객체
  - Mockito
- 스프링 클래스를 사용해 통합 테스트하기
  - 스프링을 사용해 통합 테스트하기
  - 스프링 배치 테스트하기
- 요약