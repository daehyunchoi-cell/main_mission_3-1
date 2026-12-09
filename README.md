# AWS 클라우드 인프라 구축 미션

VPC로 격리된 네트워크를 직접 설계하고, EC2에 웹 서버(Nginx)를 배포하여 외부에서 접속 가능한 서비스를 구성한 결과물입니다.

## ⚠️ 리전 관련 안내

캠퍼스 계정 가입 시 자동 생성된 AWS 무료 플랜 프로젝트("Just Ship It")가 **아시아 태평양(시드니) ap-southeast-2** 리전에 고정 배정되었습니다. 서울(ap-northeast-2) 리전은 유료 플랜 업그레이드(결제 수단 등록 + 멀티 리전 기능 활성화) 후에만 접근 가능했습니다.

과금 발생을 피하고 프리 티어 범위 내에서 실습하기 위해, **모든 리소스를 서울이 아닌 시드니(ap-southeast-2) 리전에 생성**했습니다. 요구 리전과 다른 점에 대해 양해 부탁드리며, 구성 원리(VPC/Subnet/IGW/SG/IAM)는 리전과 무관하게 동일하게 적용했습니다.

## 아키텍처 다이어그램

![architecture](./architecture.png)

## 네트워크 구성

| 리소스 | 값 |
|---|---|
| 리전 | ap-southeast-2 (Sydney) |
| VPC | `vpc-0ce73c3abc0c41217` (mission-vpc, 10.0.0.0/16) |
| Public Subnet | `subnet-00cb418e65ba8c257` (10.0.0.0/20, ap-southeast-2a) |
| Internet Gateway | `igw-0b37d225fbe84711e` |
| Route Table | `rtb-0f35c8416dbb00d92` (0.0.0.0/0 → IGW) |

## 보안 그룹 (mission-sg / `sg-00eb19266664dbf2a`)

| 유형 | 포트 | 소스 |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | 관리자 개인 공인 IP (/32) |

- 0.0.0.0/0에 대한 전체 포트 허용 규칙 없음.

## IAM 최소권한

- 사용자: `daehyun-dev`
- 연결 정책: `AmazonEC2FullAccess`, `AmazonVPCFullAccess` (EC2/VPC 리소스 범위로 한정, AdministratorAccess 미부여)
- 실습용 Access Key는 CLI 용도로만 발급, 리포지토리에는 포함하지 않음(`.gitignore` 처리)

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

## 트러블슈팅

[docs/troubleshooting.md](./docs/troubleshooting.md) 참고

## 리소스 정리

[docs/cleanup-checklist.md](./docs/cleanup-checklist.md) 참고

## 보너스 과제

미시도 (시간 관계상 핵심 요구사항 완료 후 종료)
