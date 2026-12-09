# AWS 클라우드 인프라 구축 미션

VPC로 격리된 네트워크를 직접 설계하고, EC2에 웹 서버(Nginx)를 배포하여 외부에서 접속 가능한 서비스를 구성한 결과물입니다.

## ⚠️ 리전 관련 안내

캠퍼스 계정 가입 시 자동 생성된 AWS 무료 플랜 프로젝트("Just Ship It")가 **아시아 태평양(시드니) ap-southeast-2** 리전에 고정 배정되었습니다. 서울(ap-northeast-2) 리전은 유료 플랜 업그레이드(결제 수단 등록 + 멀티 리전 기능 활성화) 후에만 접근 가능했습니다.

과금 발생을 피하고 프리 티어 범위 내에서 실습하기 위해, **모든 리소스를 서울이 아닌 시드니(ap-southeast-2) 리전에 생성**했습니다. 요구 리전과 다른 점에 대해 양해 부탁드리며, 구성 원리(VPC/Subnet/IGW/SG/IAM)는 리전과 무관하게 동일하게 적용했습니다.

## 아키텍처 다이어그램

![architecture](./architecture.png)

**트래픽 흐름 요약**: 외부(브라우저/curl) → Internet Gateway → Route Table(퍼블릭 라우트) → Public Subnet → Security Group(80/22만 통과) → EC2(Nginx). 응답은 역순으로 같은 경로를 되돌아간다. IAM은 이 경로에 있는 리소스가 아니라, 운영자가 AWS API(콘솔/CLI)로 이 리소스들을 "만들고 바꿀 수 있는 권한"만 관리한다.

## 네트워크 구성

| 리소스 | 값 |
|---|---|
| 리전 | ap-southeast-2 (Sydney) |
| VPC | `vpc-0ce73c3abc0c41217` (mission-vpc, 10.0.0.0/16) |
| Public Subnet | `subnet-00cb418e65ba8c257` (10.0.0.0/20, ap-southeast-2a) |
| Internet Gateway | `igw-0b37d225fbe84711e` |
| Route Table | `rtb-0f35c8416dbb00d92` (0.0.0.0/0 → IGW) |

## 리소스 네이밍 및 태그 규칙

일관된 추적과 정리를 위해 아래 규칙을 적용했다.

- **이름 규칙**: `mission-<역할>` 형식 (`mission-vpc`, `mission-sg`, `mission-web-server`, `mission-key`). 프리픽스 `mission-`으로 이번 실습 전용 리소스임을 한눈에 구분한다.
- **태그 키 표준** (권장, 이번 실습 리소스에 일괄 적용 가능):

| 태그 키 | 값 예시 | 용도 |
|---|---|---|
| `Project` | `seoul-campus-mission3` | 과제/프로젝트 단위 구분 |
| `Environment` | `training` | 운영/실습 환경 구분 (운영 리소스와 혼동 방지) |
| `Owner` | `daehyun-choi` | 리소스 책임자 식별 |
| `AutoCleanup` | `true` | 실습 종료 후 일괄 삭제 대상 식별용 |

- 이 태그 표준을 적용하면 Cost Explorer에서 `Project`/`Environment` 태그 기준으로 비용을 필터링할 수 있어, 실습용 리소스가 운영 비용에 섞이는 것을 방지할 수 있다.

## 보안 그룹 (mission-sg / `sg-00eb19266664dbf2a`)

| 유형 | 포트 | 소스 |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | 관리자 개인 공인 IP (/32) |

- 0.0.0.0/0에 대한 전체 포트 허용 규칙 없음.

### 포트 허용/차단 판단 기준 (최소화 원칙)

규칙을 추가하기 전에 아래 질문으로 필요성을 먼저 검증했다.

1. **이 포트를 정말 인터넷 전체가 호출해야 하는가?** → 그렇다면(웹 서비스의 80/443) `0.0.0.0/0` 허용. 아니라면 특정 IP/CIDR로 제한.
2. **관리 목적(SSH 22, RDP 3389 등)인가?** → 관리 포트는 원칙적으로 `0.0.0.0/0` 금지, 항상 "내 IP" 또는 사내 고정 IP 대역으로 제한.
3. **포트 범위를 와일드카드(0-65535)로 열 필요가 있는가?** → 없다. 필요한 포트 단위(80, 22 등)로만 개별 규칙을 만든다.

**`0.0.0.0/0`의 구체적 위험**: 포트가 전체 공개되면 (1) 자동화된 포트 스캐너·봇에 의해 서비스가 즉시 탐지되고, (2) SSH/RDP의 경우 무차별 대입(brute-force) 로그인 시도의 표적이 되며, (3) 취약점이 있는 서비스 버전이 그대로 노출되어 공급망 공격의 진입점이 될 수 있다.

**대안 비교**:

| 방식 | 장점 | 단점 | 이번 적용 |
|---|---|---|---|
| `0.0.0.0/0` 전체 공개 | 구성 간단, 어디서든 접속 | 공격 표면 최대화 | HTTP(80)에만 적용 (웹 서비스 목적상 불가피) |
| 특정 IP(/32) 제한 | 공격 표면 최소화 | IP가 바뀌면(이동/재접속) 규칙 수정 필요 | SSH(22)에 적용 |
| VPN/Bastion 경유 | 관리 트래픽을 완전히 사설망으로 격리 | 별도 인프라/운영 비용 발생 | 이번 실습 규모에서는 과잉이라 미적용, 운영 환경에서는 권장 |

## IAM 최소권한

- 사용자: `daehyun-dev`
- 연결 정책: `AmazonEC2FullAccess`, `AmazonVPCFullAccess` (EC2/VPC 리소스 범위로 한정, AdministratorAccess 미부여)
- 실습용 Access Key는 CLI 용도로만 발급, 리포지토리에는 포함하지 않음(`.gitignore` 처리)
- **역할 구분**: Security Group은 "네트워크 계층"에서 어떤 트래픽이 인스턴스에 도달할 수 있는지를 제어하고, IAM은 "API 계층"에서 어떤 사용자/역할이 AWS 리소스를 생성·수정·삭제할 수 있는지를 제어한다. 즉 SG = 네트워크 접근 제어, IAM = 권한/행위 제어로 서로 독립적인 방어선이다.

### 권한 점진적 확대 절차 (향후 필요 시)

현재는 `AmazonEC2FullAccess` + `AmazonVPCFullAccess`라는 두 개의 관리형 정책으로 시작했다. 실제 운영에서 더 좁히려면 아래 절차를 따른다.

1. **1단계 (현재)**: AWS 관리형 정책으로 빠르게 시작해 필요한 서비스 범위(EC2, VPC)를 확정한다.
2. **2단계**: CloudTrail 또는 IAM Access Analyzer의 "마지막 액세스(Last Accessed)" 정보로 실제 호출한 API만 추출한다.
3. **3단계**: 추출된 API 목록만 허용하는 커스텀 관리형 정책을 작성하고, 기존 FullAccess 정책을 교체(연결 해제 후 커스텀 정책 연결)한다.
4. **4단계(임시 확장이 필요할 때)**: 특정 작업(예: 일시적으로 S3 접근 필요)에 한해 기간 한정 정책을 별도로 연결하고, 작업 종료 후 즉시 분리한다. 상시 권한을 넓히지 않고, "필요한 시간만큼만" 확장하는 것이 원칙이다.

## 컴퓨트 및 웹 서버

- EC2 인스턴스: `i-0e5ab167fdce928f8` (t3.micro, Amazon Linux 2023)
- 웹 서버: Nginx (`dnf install nginx`로 설치, systemd로 자동 시작 설정)
- 키페어: `mission-key.pem` (로컬 보관, 저장소 미포함)

내부 검증:
```
$ curl localhost
HTTP 200, "Welcome to nginx!" 페이지 정상 응답
```

아웃바운드 통신 검증:
```
$ curl https://example.com
정상 응답 (Example Domain 페이지)
```

## 외부 접속 검증 — 방식 (B) 헬스체크

- 선택 방식: **(B) GET http://\<퍼블릭IP\>/health**
- 접속 정보: `http://54.253.170.72/health`

검증 결과 (로컬 PC에서 실행, EC2 외부 네트워크):
```
$ curl -i http://54.253.170.72/health
HTTP/1.1 200 OK
Server: nginx/1.30.7
...
OK
```

### 브라우저 접속(A) 증빙

![nginx-welcome](./docs/nginx-welcome.png)

### 라우팅 테이블 ↔ 서브넷 연결 증빙

`0.0.0.0/0 → igw-0b37d225fbe84711e` 경로와 퍼블릭 서브넷 연결 확인:

![route-table](./docs/route-table.png)
![subnet-association](./docs/subnet-association.png)

## 트러블슈팅

[docs/troubleshooting.md](./docs/troubleshooting.md) 참고

## 리소스 정리

[docs/cleanup-checklist.md](./docs/cleanup-checklist.md) 참고

## 확장 및 비용 모니터링 (운영 시 고려사항)

현재는 단일 t3.micro 인스턴스 + 단일 AZ 구성이라 별도 확장 작업은 하지 않았지만, 운영 환경으로 발전시킨다면 다음을 식별·대응 절차로 둔다.

- **병목 식별**: CloudWatch에서 EC2의 `CPUUtilization`, `NetworkIn/Out` 지표를 확인한다. CPU가 지속적으로 70% 이상이면 확장 시점으로 판단한다.
- **확장 방법**: 단일 인스턴스를 더 큰 타입으로 올리는 수직 확장보다, 가용성을 위해 Application Load Balancer(ALB) + Auto Scaling Group + 다중 AZ 구성(수평 확장)을 우선 검토한다. (ALB는 유료 리소스이므로 이번 프리 티어 실습 범위에서는 생성하지 않음)
- **비용 모니터링**: 위에서 정의한 `Project`/`Environment` 태그를 기준으로 Cost Explorer에서 비용을 그룹화하고, Budgets에서 이 태그 조합에 대한 임계값 알림을 설정한다. 현재 계정에는 Zero-Spend Budget이 이미 적용되어 있어 $0 초과 시 이메일로 통지받는다.

## 보너스 과제

미시도 (시간 관계상 핵심 요구사항 완료 후 종료)
