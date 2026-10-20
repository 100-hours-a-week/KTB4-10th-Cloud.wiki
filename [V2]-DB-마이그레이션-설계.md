# [ 1. 고려사항 ]

#### 1.1. 프라이빗 서브넷

- V1과는 다르게 V2는 프라이빗 서브넷 기반 (보안의 중요성이 올라감, 결제)
    - 프라이빗 서브넷을 선택했을때 고려사항
        - 백엔드가 카카오 OAUTH, 결제 시스템에 접근하려면 인터넷으로 나갈 수 있어야 함
            - 최초 배스천 or NAT가 필요하겠다 생각, 하지만 역할이 다름
                - 배스천 : 밖에서 안으로 관리 접속할 때
                    - 외부에서 private ec2에 접속하기 위한 중계
                - NAT : 안에서 밖으로 인터넷 사용할 때
                    - private ec2가 외부로 나가기 위한 중계
                    - ec2가 먼저 시작한 통신의 응답은 다시 받을 수 있음
        
        ⇒ NAT계열을 사용
        
- NAT instance or NAT gateway
    - 참고
        - https://docs.aws.amazon.com/ko_kr/vpc/latest/userguide/vpc-nat-comparison.html
        - https://jibinary.tistory.com/entry/AWS-NAT-Gateway%EC%99%80-NAT-Instance%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90-%EC%A0%95%EB%A6%AC#google_vignette
    - 비용 측면에서는 NAT instance 작은 인스턴스 쓰면 아낄 수 있음
        - NAT Gateway : $0.059/h
    - 하지만 트래픽이 증가하면 해당 인스턴스가 병목 지점이 될 가능성이 있음

⇒ 비용을 고려하여 NAT instance로 사용

- NAT instance 사용의 문제 해결법
    - (1개)t3.medium 사용 (단일 병목지점이 되는 현상을 줄이기 위해) 처리량을 증가
    - (2개)각 AZ마다 NAT instance 하나씩 설정하여 부하 분산

# [ 2. DB설계 ]

### 2.1. V1 DB의 구조

- 동일한 EC2 인스턴스내에서 Backend와 DB를 도커 컴포즈 이용하여 각각의 컨테이너로 관리
    
    → v1 구조의 문제
    
    - 리소스 경합
    - 장애 영역 공유
    - 독립적 확장 불가능
- Docker Volume의 사용으로 데이터 영속성은 확보

### **2.2. V2 DB의 구조**

- V1 구조의 문제를 해결하기 위해 DB를 별도 인프라로 분리
    - DB on EC2 / RDS 비교
- **고려사항**
    - V2에서는 가용성을 높이기 위해 ALB를 통해 서로 다른 AZ의 백엔드로 요청을 분산
    - 크레딧 결제 기능 추가로 데이터 손실 및 장애 발생 시 서비스에 미치는 영향 증가
    - 현재 Docker Volume을 통한 데이터 영속성만 확보한 상태로, 별도의 백업 및 복구 체계는 미구축
    - V2에서도 E2E 테스트, 부하테스트에 추가로 장애 대응 검증 진행 예정
- 결론: AWS RDS 도입
    
    <aside>
    
    DB를 별도 EC2에서 운영하는 방법도 고려하였으나, 현재 서비스의 요구사항과 V2에서 진행할 작업을 고려하여 RDS를 선택
    
    </aside>
    
    - V2에서는 크레딧 결제 기능이 추가되면서 데이터 손실에 대한 대비가 중요해졌고, 백엔드를 Multi-AZ로 구성하는 만큼 DB 계층에서도 장애 대응이 필요하다고 판단
        
        → EC2에서도 백업과 복제, Failover를 직접 구성할 수 있지만, 현재는 별도의 백업 및 복구 체계가 없는 상태이므로 이를 처음부터 설계하고 운영해야하는 오버헤드 발생
        
    - RDS는 자동 백업과 시점 복구를 제공하고, Multi-AZ 구성 시 복제와 자동 장애 전환을 지원
        
        → 이를 통해 DB의 데이터 보호 및 장애 복구 체계를 구축하는 데 필요한 작업을 줄일 수 있음
        
    - V2에서는 전체구조 재구성뿐 아니라 부하테스트와 장애 대응 검정까지 진행
        
        → 따라서 DB의 백업 및 고가용성 기능을 직접 구현하기보다 관리형 서비스를 활용하여, 애플리케이션의 성능과 가용성을 검증하는 데 집중하는 것이 적합하다고 판단
        
    
    ⇒ 설계때 RDS로의 전환 기준 중 하나였던 “DB의 직접운영이 다른 인프라 업무에 영향을 미치는 상황”이라 판단 
    

### 2.3. DB 마이그레이션 방식

- 참고자료
    - https://www.samsungsds.com/kr/insights/migration_cdc.html
    - https://g-db.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%A0%90%EC%A7%84%EC%A0%81-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98
    - https://docs.aws.amazon.com/ko_kr/dms/latest/userguide/Welcome.html

#### 2.3.1. 고려사항

- 이미 운영 중인 MySQL에 데이터가 존재(개인정보, 생성권 개수, 가이드북 등)
- 서비스 운영 중 데이터가 지속적으로 변경될 수 있음
- 마이그레이션 도중에도 사용자 요청을 처리해야 함
- RDS 전환 후 데이터 정합성이 중요
- 결제 기능 도입을 고려하고 있으므로 데이터 유실 방지가 중요
    
    ⇒ 이미 운영 중인 서비스를 중단시키지 않고 무중단 마이그레이션으로 결정
    

#### 2.3.2. 마이그레이션 방식 비교

- 1차 고려사항
    - 무중단이 가능해야함
    - 문제가 발생시 기존의 DB로 롤백이 가능해야함
- 위를 고려하였을때 1차적으로 제외되는 마이그레이션 방식
    1. mysqldump
        - 특징
            - DB의 데이터를 SQL파일로 추출하고 RDS에서 다시 실행하는 방식
            - 구현이 가장 간단, 빠른 이전이 가능
        - 제외이유
            - 덤프 이후 발생한 변경 사항 반영이 안됨
            - 무중단에는 맞지 않음
    2. AWS DMS
        - 특징
            - AWS의 관리형 마이그레이션 서비스
            - 기존 DB의 전체 데이터 읽어 RDS에 복사하는 방식
        - 제외이유
            - 마찬가지로 변경 반영이 안됨
            - dump와 비교해서도 더 복잡한 설정 및 비용 발생

#### 2.3.3. 마이그레이션 방식 선택

- 고려사항에 따라 1차적으로 제외 후 남아있는 마이그레이션 방식 3가지
    
    <aside>
    
    1. AWS DMS + CDC
    2. MySQL Native Replication
    3. Application Dual Write
    </aside>
    
- 2차 고려사항
    - 우리팀의 상황을 고려
        - 구축 및 운영 복잡도 : 해당 문제로 진행하기에 마이그레이션에서의 오버헤드 지양
        - 코드 단에서의 수정이 없어야 함(인프라 / 개발팀이 나눠져있는 현재의 상황 반영)
- 2차적으로 제외되는 마이그레이션 방식
    - Application Dual Write
        - 특징
            - 데이터 변경 요청을 두 DB에 동시에 기록하는 방식
            - DB전환시 기존 DB, 새 DB간 데이터 차이 최소화가 가능
            - 블루-그린등으로 동시에 구성 후 트래픽 전환(데이터 동기화 유지)
        - 제외이유
            - 두 DB에 동시에 데이터 기록하게 하려면 코드 단의 수정이 필요
                - 협업 및 구현에 대한 부담이 발생
            - 일회성 마이그레이션에 비해 설정할 것이 많음 (오버헤드)
                - 정합성 복구 로직 등 필요
- 3차 고려사항
    - 마이그레이션 비용
        - 일회성 마이그레이션, 추가적인 인프라 비용 지양
        - 단, 비용때문에 지나친 오버헤드가 발생하는 경우는 비용을 감수
    - 실제 DB
        
        ```yaml
        #DB크기
        +---------------+---------+
        | database_name | size_mb |
        +---------------+---------+
        | kgb           |   29.77 |
        +---------------+---------+
        
        #DB사용현황
        +---------------+---------+
        | Variable_name | Value   |
        +---------------+---------+
        | Com_delete    | 13      |
        | Com_insert    | 3250    |
        | Com_update    | 172049  |
        | Uptime        | 1268808 |
        +---------------+---------+
        -> update의 비중이 높음 (가이드북 생성 상태 반영때문으로 추측)
        #DB사용현황(10분 후)
        +---------------+---------+
        | Variable_name | Value   |
        +---------------+---------+
        | Com_delete    | 13      |
        | Com_insert    | 3250    |
        | Com_update    | 172049  |
        | Uptime        | 1269234 |
        +---------------+---------+
        -> 변경 없음 (동시간대 사용자 거의 없음)
        ```
        
        - 초기 데이터 이전에 필요한 데이터의 규모가 작음
        - 동시간대 사용자가 많지 않기때문에 변경 데이터가 적음
    - 현재의 DB의 규모, 상태로는 DMS+CDC / Native Replication 둘 다 성능상 큰 차이가 없음
        - DMS 예상 비용
        - 구현의 복잡도
        
        → 이 두가지가 최종 선택의 기준
        
    - DMS 예상 비용 산정(AWS pricing Calculator 사용)
        - DMS는 기존 mySQL 데이터를 읽어 RDS로 전달하는 역할 (저장하는 곳이 아님)
            - t3.small
            - single az
            - 8gb 스토리지
            
            ⇒ 시간당 약 $0.06 / 하루 약 $1.4
            
    - DMS+CDC vs Native Replication
        
        
        | **항목** | **DMS + CDC** | **Native Replication** |
        | --- | --- | --- |
        | 별도 복제 서비스 비용 | 발생 | 없음 |
        | 초기 데이터 복사 | DMS에서 수행 | 직접 구성 |
        | 변경 데이터 복제 | DMS에서 수행 | MySQL 복제 기능 활용 |
        | 복제 상태 확인 | DMS 지표 활용 | MySQL 복제 상태 직접 확인 |
        | 장애 대응 | DMS 기능 활용 | 직접 대응 |
        | 코드 수정 | 불필요 | 불필요 |
- 결론
    - AWS DMS + CDC 사용
        - Native Replication은 별도의 비용이 발생하지 않음
        - 아래의 작업을 직접 수행해야함
            - 초기 데이터 이전
            - 바이너리 로그 복제 설정
            - 복제 위치 관리
        - 약 $1.4수준의 비용을 부담하는 것이 구축 및 운영 복잡도면에서 더 합리적이라 판단

# [ 3. DB 마이그레이션 설계 ]

#### 3.1. 기존 MySQL의 CDC 적용 가능 여부 확인

- AWS DMS + CDC를 사용하기 위해 기존 MySQL 환경 및 Binary Log 설정 확인
    
    > CDC는 MySQL의 Binary Log를 읽어 INSERT, UPDATE, DELETE 등의 변경 사항을 RDS에 지속적으로 반영하는 방식
    > 
    > - CDC ? : Change Data  Capture
    >     - AWS DMS가 변경 이력을 읽어들여 CDC를 수행하는것
    
    > 기존 서비스 운영 중에도 변경 데이터를 복제하기 위해 Binary Log 관련 설정 필요
    > 
    - 바이너리 로그 설정 확인
        - 바이너리 로그 : 활성화
        - 바이너리 로그 보존 기간 : 30일(일회성 마이그레이션에는 충분)
        
        → 바이너리 로그 확인의 이유 : mySQL에서 데이터 변경 사항을 기록하는 로그 파일
        
        → 번외) 바이너리 로그와 redo 로그의 차이
        
        https://neocan.tistory.com/409
        
        !스크린샷 2026-10-12 오후 8.51.56.png
        
    - AWS DMS 버전 호환성
        - MySQL : 8.4.11
        - DMS : 3.5.4 이상이면 호환
    - MySQL 복제 관련 설정 확인
        - server_id : 1
            - MySQL 복제 과정에서 서버를 식별하기 위한 설정
        - binlog_row_image : FULL
            - Binary Log에 기록되는 변경 행 데이터의 범위 = 전체
    - PRIMARY KEY 존재 확인 : 모든 테이블에 기본키 존재
        - CDC는 어떤 행을 수정하거나 삭제해야하는지 정확하게 식별하기 위해 기본키 사용

#### 3.2. DMS 마이그레이션 아키텍처

<aside>

MySQL(EC2 Docker) 

↓

(Full Load + CDC)

↓

 AWS DMS

↓

RDS

</aside>

- MySQL
    - 마이그레이션이 진행될 때에도 운영 DB의 역할 유지
    - 사용자 요청에 따라 데이터 변경 처리 및 바이너리 로그에 변경 사항 기록
- DMS
    - 기존 데이터 전체 복사(Full Load)
    - 변경 데이터 복제
- RDS
    - 전환 후 운영 DB의 역할
    - Multi-AZ 구성

#### 3.3. 전체 마이그레이션 시나리오

<aside>

1. RDS 환경 구성
    - RDS MySQL 생성
    - Multi-AZ 구성
    - 프라이빗 DB 서브넷에 배치
    - 기존 MySQL과 호환되는 엔진 버전 및 설정 확인
    - 보안 그룹 및 접근 권한 설정
2. 기존 MySQL 준비
    - Binary Log 설정 확인
    - server_id 및 binlog_row_image 확인
    - DMS 전용 계정 생성
    - 데이터 조회 및 Binary Log 접근 권한 부여
3. DMS 구성
    - Replication Instance 생성
    - Source Endpoint 설정
        - 기존 MySQL의 접근 가능한 주소 및 포트
    - Target Endpoint 설정
        - RDS Endpoint 및 포트
    - 양쪽 Endpoint 연결 테스트
4. 데이터 복제
    - Full Load + CDC 작업 생성
    - 초기 데이터 전체 복사
    - 초기 복사 중 발생하는 변경 사항 CDC로 반영
    - 초기 복사 완료 후에도 CDC 유지
5. 데이터 정합성 검증
    - 테이블 및 스키마 확인
    - 테이블별 데이터 건수 비교
    - 사용자 정보 확인
    - 가이드북 데이터 확인
    - 생성권 및 결제 관련 데이터 확인
    - CDC 복제 지연 및 오류 확인
6. Backend DB 연결 전환
    - 기존 MySQL에 대한 신규 쓰기 통제
        - ALB 기반 Backend 교체를 활용(대상 그룹 방식)
            - 이때 잠깐동안 요청 실패 발생 가능
        - 기존 DB와 RDS에 동시에 쓰기가 발생하지 않도록 해야 함
    - CDC가 마지막 변경 사항까지 반영했는지 확인
    - Backend DB 연결을 RDS로 변경
    - 기존 MySQL에 대한 쓰기 차단 유지
    - RDS 연결 및 서비스 정상 동작 확인
7. 마이그레이션 완료
    - Backend의 RDS 연결 확인
    - 주요 API 및 데이터 정합성 확인
    - DMS 복제 작업 종료
    - 안정화 및 롤백 정책에 따라 기존 MySQL 보존 후 정리
</aside>

#### 3.4. 마이그레이션 장애 대응 전략

1. RDS 전환 이전

- 기존 MySQL이 운영 DB 역할 유지
- DMS 복제 실패 또는 데이터 정합성 오류 발생 시 마이그레이션 중단
- 기존 MySQL을 계속 사용하므로 서비스 영향 없이 복제 작업 재시도 가능
- 문제 해결 및 정합성 검증 완료 후 전환 재진행

2. RDS 전환 도중

- 기존 MySQL의 신규 쓰기 통제 후 최종 CDC 동기화 진행
- RDS 연결 전환 또는 검증 실패 시 기존 MySQL로 복귀
- 기존 MySQL의 쓰기 통제 해제 후 서비스 정상화
    - **RDS에 새로운 쓰기가 발생하지 않은 상태에서만 단순 복귀 가능**

3. RDS 전환 이후

- RDS가 새로운 운영 DB 역할 수행
- 기존 MySQL은 더 이상 변경 사항을 전달받지 않으므로 데이터 차이 발생
- RDS 장애 발생 시 기존 MySQL로 단순 연결 복구 불가능
- RDS에 기록된 데이터를 기존 MySQL에 반영하거나 RDS 자체 복구 필요
1. 롤백 전략
    
    
    | **장애 상황** | **대응** |
    | --- | --- |
    | DMS 연결 실패 | 기존 MySQL 운영 유지, DMS 설정 수정 |
    | CDC 복제 지연 또는 오류 | RDS 전환 보류 |
    | 데이터 정합성 검증 실패 | RDS 전환 보류, 데이터 재검증 |
    | Backend의 RDS 연결 실패 | RDS 신규 쓰기 전이라면 기존 MySQL로 복귀 |
    | RDS 전환 후 애플리케이션 오류 | RDS 연결 유지 상태에서 수정 또는 데이터 동기화 후 롤백 |
    | RDS 자체 장애 | Multi-AZ 장애 조치 또는 백업 복구 검토 |

# [ 4. DB 마이그레이션 적용 ]

### 4.1. 기존 DB 백업(mySQL)

#### 4.1.1.백업파일 생성

- 마이그레이션 실패에 대비, 기존 DB의 백업을 확보
    
    → mysqldump로 SQL파일로 백업
    
    - 절차
        - ec2 내부에 별도의 백업용 디렉토리 생성
            
            ```yaml
            sudo mkdir -p /opt/kgb/backups
            sudo chown ubuntu:ubuntu /opt/kgb/backups
            chmod 700 /opt/kgb/backups
            ```
            
            - 현재 사용자의 정보가 있기에 접근 권한 제한
        - 백업 명령어를 입력하여 위에서 만든 디렉토리에 파일 생성
        - ec2장애 대비 동일파일 로컬에도 저장
    
    ⇒ kgb-20261013-081147.sql 생성 확인
    
    ⇒ 추후 해시값으로 원본과 동일한지 비교
    
    - e1f74aec5e03f782925af0b3f4c3a8813288ef03280fc3eff993865eb4f9f948

#### 4.1.2. 백업파일 검증

- 로컬 환경에 도커이미지 생성(mysql)
- 로컬에 저장해두었던 sql 실행
- 주요 테이블의 데이터 건수 확인
    
    ```yaml
    #로컬(백업본)
    table_name	row_count
    members	59
    guidebooks	96
    generation_jobs	103
    credit_wallets	59
    credit_transactions	197
    
    #운영DB
    **+---------------------+-----------+
    | table_name          | row_count |
    +---------------------+-----------+
    | members             |        59 |
    | guidebooks          |        96 |
    | generation_jobs     |       103 |
    | credit_wallets      |        59 |
    | credit_transactions |       197 |
    +---------------------+-----------+
    5 rows in set (0.00 sec)
    
    => 정상 백업 확인**
    ```
    

### 4.2. RDS 환경 구축

- 설정된 RDS 환경
    - RDS Endpoint
    kgb-prod-db.cn4y6ewqqvwj.ap-northeast-2.rds.amazonaws.com
    - RDS port
        - 3306 / MySQL(8.4.11)
    - VPC
        - kgb-prod(10.10.0.0/16)
        - 기존 v1과 다른 VPC
            - V1: 기존 EC2 Docker MySQL
            - V2: RDS MySQL
                - 서로 다른 VPC 간 통신을 위해 VPC Peering 사용 예정
                - DMS를 V2 VPC에 배치하여 기존 MySQL에서 RDS로 데이터 복제 예정
    - RDS 계정 생성
        - 마스터 계정 생성 완료 : admin
        - db.t3.small / 2vCPU, RAM 2, gp3 20GB
    

### 4.3. DMS 환경 구축

#### 4.3.1. DMS 전용 계정 생성

⇒ 기존 운영 중인 mySQL에 접속하여 DMS가 데이터 읽고 CDC 수행할 수 있도록 접근이 되는 계정이 필요


#### 4.3.2. 생성한 계정에 권한 설정

- SELECT
    - 운영 테이블 조회 및 Full Load
- Replication CLIENT
    - 바이너리 로그 및 복제 상태 조회
- Replication SLAVE
    - 바이너리 로그 읽어 CDC 수정

#### 4.3.3. 트러블슈팅

- 문제 및 원인
    - 3306포트가 공개가 되어있지 않아 외부에서 접근해도 연결이 안됨
        - v1의 구조 : 백엔드 ↔ DB 도커 내부 통신
        - v2 vpc에 있는 DMS가 v1 ec2의 ip주소로 타고 들어와서 :3306 접근해도 연결 안됨
- 해결
    - 포트 바인딩
        
        ```yaml
        # 도커 컴포즈 내 DB 설정부분
        services:
          db:
            ports:
              - "10.0.0.210:3306:3306"
        ```
        

#### 4.3.4. 보안그룹 설정

- DMS 보안그룹 설정

<img width="704" height="127" alt="스크린샷 2026-10-20 오후 1 06 28" src="https://github.com/user-attachments/assets/c3eb214b-0e47-4910-bf37-d995d3d0ea73" />

- RDS, 기존 v1 보안그룹 설정
    - RDS인바운드 수정
    - 기존 v1 보안그룹 수정
    
<img width="631" height="67" alt="스크린샷 2026-10-20 오후 1 07 02" src="https://github.com/user-attachments/assets/f3e6be2e-b68d-4d10-aa01-6c435959ed15" />
    

#### 4.3.5. RDS 스키마 준비

- 테이블 구조 : v1 DB의 구조를 그대로 가져와 사용
    - 기존 mySQL에서 스키마만 추출 (— no data 옵션 적용)
    - 이후 데이터는 DMS로 Full load로 적재 , CDC로 변경 사항 지속 반영

#### 4.3.6. DMS 생성

- DMS가 사용할 서브넷 그룹 생성
    
    
    - 선택한 서브넷은 이전에 설정한 RDS의 서브넷과 동일
- DMS 인스턴스 생성
    - 설계와 동일 : t3.small / 8GB
- DMS 엔드포인트
    - DMS가 어떤 DB에 접속해야하는지 알려주는 연결정보
        
        ```yaml
        V1 EC2                              V2 VPC
        ┌──────────────────┐
        │ MySQL            │
        │                  │
        │ IP: 10.0.0.210   │
        │ Port: 3306       │
        └────────┬─────────┘
                 │
                 │ ① Source Endpoint
                 ▼
        ┌──────────────────────────┐
        │ DMS Replication Instance │
        │                          │
        │ 데이터를 읽어서 복제       │
        └────────────┬─────────────┘
                     │
                     │ ② Target Endpoint
                     ▼
        ┌──────────────────────────┐
        │ RDS MySQL                │
        │                          │
        │ DB: kgb                  │
        └──────────────────────────┘
        ```
        
        
    - 타깃 엔드포인트( → 외래키 처리 필요)
        - 우리 DB의 외래키 : 23개
        - DMS가 데이터 적재시 외래키 검사로 인해 실패하지 않도록 설정해야함
            
            → 엔드포인트 연결 속성
            
            → “initstmt=SET FOREIGN_KEY_CHECKS=0”
            
        
        ⇒ DMS full load시 부모테이블보다 자식 테이블이 먼저 적재 되어도 외래키 검사때문에 실패하는 것 막을 수 있음
        
        ⇒ why? : dms는 순서를 보장해주지 않음
        
    
    - 엔드포인트 연결 테스트(source)
        - 소스 엔드포인트 : 데이터 소스에서 읽어오기
        - DMS에서 v1 mySQL에 접속할 수 있는지 보는 테스트
            
            
    - 엔드포인트 연결 테스트(target)
        - 타겟 엔드포인트 : 다른 데이터 스토어에 데이터 쓰기
        - DMS가 읽어온 데이터를 v2 RDS에 기록할 수 있음
            
            

#### 4.3.7. 외래키 처리

- 앞서서 DMS full load시 외래키 검사를 제외
- → DMS 작업 설정에서 MySQL Target의 외래 키 검사 비활성화 옵션을 사용하는 방향으로 진행

