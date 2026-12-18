<img width="100%" src="https://raw.githubusercontent.com/EddieEom/EddieEom/7623ac8a4d1613e55ea7992ad1c06f1e0c360a4d/assets/projects/temp.svg" alt="Temperature Monitor">

# 산업용 온도 모니터링과 고온 알림

**2026.11 · 한국폴리텍대학 · 개인 프로젝트 · 실장비 1대**

가상 설비 통신 경험에 이어 실제 산업용 장비의 데이터를 수집하고 싶어 학교에서 지원받은 SIG-5560과 PT100 센서를 사용했습니다. 온도를 읽어 WinForms 그래프와 알람 이력, 카카오톡 알림으로 전달합니다. 계측기 한 대에서 세 건의 고온 알람을 대조했습니다.

[장비 설정](docs/setup.md) · [실장비 시험](docs/verification.md) · [트러블슈팅](docs/troubleshooting.md)

[사용 순서](#사용-순서) · [구현 포인트](#구현-포인트) · [문제 해결 역량](#실제-연결-환경에서-해결한-문제) · [실행 환경](#실행) · [전체 프로젝트 ↗](https://github.com/EddieEom/EddieEom/blob/main/PORTFOLIO.md)

![TCP 연결 후 PT100 센서에서 25.0℃를 수신한 화면](docs/images/monitoring/normal-reading.png)

## 사용 순서

**알람 한 건을 끝까지 확인하기**

1. [설정 가이드](docs/setup.md)에 따라 장비와 SQL Server를 준비합니다. DB 연결 상태와 계측기 TCP 연결 상태를 각각 확인합니다.
2. 수신 시각과 온도를 확인한 뒤 [기존 시험 기록](docs/verification.md)에서 19번 알람을 찾습니다. 발생값은 93.6℃, 확인 시각은 16:08:00입니다.
3. 정상 복귀 시각 16:08:19와 수신 메시지의 발생 시각을 비교합니다. 확인과 정상 복귀 사이에는 19초 차이가 있습니다.

## 구현 포인트

**작업자가 확인하면 알람을 종료해도 될까?**

확인은 사람이 알람을 읽은 시점입니다. 프로그램은 80℃ 이상을 연속 3회 읽으면 고온으로 판정하고, 40℃ 이하를 연속 3회 읽은 뒤 복귀를 기록합니다. 발송 결과도 별도로 남깁니다.

[관련 코드 · MainForm.cs](Temperature_Modbus/MainForm.cs)

## 실제 연결 환경에서 해결한 문제

**상황(S) · 실제 온도 계측기와 TCP 연결 실패**

가상 설비를 연동한 경험을 실제 장비 통신으로 확장하기 위해 SIG-5560 계측기와 PT100 온도센서를 연결했습니다. 처음에는 AI가 제안한 학교 스위치를 이용했으나, spFinder로 장비의 IP를 확인하지 못했고 TCP 연결에도 실패했습니다.

**과제(T) · 실제 접속 가능한 IP 주소 식별 및 센서 데이터 수신**

학교 네트워크 환경에서 장비의 주소와 연결 경로를 확인하여 실제 산업용 센서의 데이터를 수집할 수 있어야 했습니다.

**행동(A) · 실제 배선과 IP 주소 확인**

노트북을 학교 스위치에 직접 연결하여 ipconfig로 유선 네트워크 상태를 점검한 결과, 169.254 대역의 주소가 표시되었습니다. 노트북이 정상적으로 IP를 할당받지 못한 상태였고 계측기의 접속 주소도 확인되지 않았습니다. 장비 자체가 어떤 IP를 할당받았는지는 이 단계에서 직접 확인하지 못했습니다.

**행동(A) · 실제 접속 가능한 네트워크 구성으로 변경**

기존 연결 방식이 실제 환경과 맞지 않는다고 판단해 계측기를 공유기에 직접 연결했습니다. 공유기의 DHCP 목록에서 계측기 주소를 식별하고 확인된 IP를 WinForms에 입력해 Modbus/TCP 통신을 구현했습니다. AI가 제안한 연결 방식을 그대로 유지하지 않고 현장에서 네트워크 상태를 점검하여 해결했습니다.

**결과(R) 및 검증 · 센서 수신, 알람, 이력 및 알림 확인**

- 실제 PT100 온도센서에서 25.0℃를 수신하고 실시간 그래프에 표시했습니다.
- 80℃ 이상을 연속 3회 수신하면 고온 알람을 표시하고, SQL Server에 알람 이력을 저장하며 카카오톡으로 알림을 발송하도록 구현했습니다.
- 실제 센서에 열을 가해 고온 알람을 시험하고, 발생한 세 건의 알람 번호·온도·시각이 이력 화면과 카카오톡 메시지에서 일치하는 것을 확인했습니다.
- 작업자 확인과 정상 복귀를 구분해 저장하고 TCP 연결 단절도 별도로 시험했습니다.

[배선 및 IP 확인 과정](docs/troubleshooting.md#장비-ip를-확인하기까지) · [실장비 시험과 증빙 자료](docs/verification.md)

## 실장비 시험 화면

<details>
<summary>연결 준비와 온도 판정</summary>

**장비 1대가 DB에 등록된 상태에서 TCP 연결을 기다리는 화면**

![장비 1대가 DB에 등록된 상태에서 TCP 연결을 기다리는 화면](docs/images/monitoring/database-connected.png)

**장비 미연결 시 현재 온도와 정상 수신 대기 표시**

![장비 미연결 시 현재 온도와 정상 수신 대기 표시](docs/images/monitoring/waiting-for-reading.png)

**90.0℃ 수신 시 고온 판정 2/3과 최근 온도 추이**

![90.0℃ 수신 시 고온 판정 2/3과 최근 온도 추이](docs/images/monitoring/high-temperature-count.png)

</details>

<details>
<summary>고온 알람 확인·이력·카카오 수신</summary>

**93.6℃ 고온 알람의 사용자 확인 완료와 카카오 발송 성공**

![93.6℃ 고온 알람의 사용자 확인 완료와 카카오 발송 성공](docs/images/alarms/acknowledged.png)

**기간과 유형으로 조회한 알람 19건의 발생·확인·복귀 이력**

![기간과 유형으로 조회한 알람 19건의 발생·확인·복귀 이력](docs/images/alarms/alarm-history.png)

**카카오톡에서 확인한 고온 알람 17~19번 메시지**

![카카오톡에서 확인한 고온 알람 17~19번 메시지](docs/images/kakao/received-messages.png)

</details>

<details>
<summary>DB 설계·카카오 권한·라이선스</summary>

**장비·알람·발송 결과를 연결하는 DB 설계표**

![장비·알람·발송 결과를 연결하는 DB 설계표](docs/images/design/database-schema.png)

**카카오 메시지 전송 권한 talk_message의 이용 중 동의 설정**

![카카오 메시지 전송 권한 talk_message의 이용 중 동의 설정](docs/images/kakao/message-permission.png)

**패키지 58개의 라이선스 목록과 원문 누락 9개 표시**

![패키지 58개의 라이선스 목록과 원문 누락 9개 표시](docs/images/licenses/package-viewer.png)

</details>

## 개발 기록

| 문서 | 담은 내용 |
| --- | --- |
| [설계 과정](docs/design.md) | 요구사항, 시스템 구조, Modbus 패킷, 알람 상태, DB 관계와 설계 변경 |
| [개발 과정](docs/development.md) | 단계별 구현, 주요 메서드, UI·그래프·DB·알림 연동, AI 활용 |
| [트러블슈팅](docs/troubleshooting.md) | 네트워크 연결 실패, 한글 글꼴, 알람·발송 상태, SQL·Git 문제 해결 |
| [시험 및 확인 범위](docs/verification.md) | 실제 시험 기록, 코드 확인 항목, 추가 시험이 필요한 항목 |
| [실행 및 설정](docs/setup.md) | 새 PC 실행, SQL 스크립트 순서, 사용자 비밀, 장비 등록, 라이선스 수집 |

## 시스템 구조

```mermaid
flowchart TD
    Sensor["PT100 온도센서"] --> Device["SIG-5560"]
    Device <-->|Modbus TCP 502| App["C# WinForms"]
    App --> Graph["ScottPlot 실시간 그래프"]
    App <-->|장비 정보와 알람 이력| DB["SQL Server"]
    DB --> Worker["카카오 발송 작업"]
    Worker -->|HTTPS| Kakao["카카오톡 나에게 보내기"]
    Worker -->|발송 결과 기록| DB
```

센서 상태를 먼저 요청하고, 정상 상태이면 온도를 요청합니다. C#에서 고온·복귀를 판정하고, 저장 프로시저로 발생 이력과 발송 대기를 함께 기록합니다. 별도 비동기 작업이 발송 대기를 조회해 카카오 API를 호출합니다.

## 주요 기능

- 약 1초 주기로 센서 상태와 온도를 조회하고 현재 온도·상태·시각을 표시합니다.
- 최근 10분 추이를 표시하고, 수신 공백에는 그래프 선을 끊습니다.
- 현재 코드에서 80.0℃ 이상 연속 3회이면 고온, 40.0℃ 이하 연속 3회이면 정상 복귀로 판정합니다.
- 고온, 센서 오류, 통신 끊김의 발생·작업자 확인·복귀 시각을 기록합니다.
- 고온 알람에 대한 카카오톡 발송 상태와 오류를 저장합니다.
- 날짜·알람 유형으로 이력을 조회하고, 사용한 NuGet 패키지의 라이선스 원문을 열 수 있습니다.

## 사용 기술

| 영역 | 구성 |
| --- | --- |
| 실행 환경 | Windows, .NET 8, WinForms |
| 장비 통신 | TcpClient, NetworkStream, Modbus/TCP FC04 |
| 비동기 처리 | async/await, PeriodicTimer, CancellationTokenSource |
| 그래프 | ScottPlot.WinForms 5.1.59, Noto Sans CJK KR |
| DB | SQL Server, Microsoft.Data.SqlClient 7.1.1, 저장 프로시저 |
| 알림 | HttpClient, 카카오톡 나에게 보내기 API |
| 설정·라이선스 | .NET User Secrets, nuget-license |

## 실제 장비에서 확인한 결과

정상 수신 화면에는 **25.0℃**, 고온 판정 도중에는 **90.0℃ · 2/3**이 표시됐습니다. 17번 알람은 103.3℃에서 발생했고, 현재 온도가 77.0℃까지 내려온 뒤에도 활성 목록에 최초 발생 온도 103.3℃가 남았습니다.

| 알람 | 발생 온도 | 발생 | 작업자 확인 | 정상 복귀 |
| --- | ---: | --- | --- | --- |
| 17 | 103.3℃ | 16:04:47 | 16:05:15 | 16:05:47 |
| 18 | 81.1℃ | 16:06:43 | 16:07:09 | 16:07:09 |
| 19 | 93.6℃ | 16:07:35 | 16:08:00 | 16:08:19 |

세 건 모두 카카오톡 수신 메시지의 번호·발생 온도·발생 시각이 이력 화면과 일치했습니다. [화면별 관찰 기록과 시험 범위](docs/verification.md)

## 실행

Windows에 .NET 8 SDK, 접속 가능한 SQL Server, SIG-5560 장비가 필요합니다. 현재 코드는 시작 시 DB 연결 문자열을 읽으므로 첫 실행 전에 사용자 비밀을 설정해야 합니다.

```powershell
git clone https://github.com/EddieEom/Temperature_ModBus.git
cd Temperature_ModBus
dotnet restore
```

[실행 및 설정](docs/setup.md)에 따라 DB·장비·사용자 비밀을 준비한 뒤 실행합니다.

```powershell
dotnet run --project .\Temperature_Modbus\Temperature_Modbus.csproj
```

현재 DB에는 알람 이벤트와 발송 결과를 저장합니다. 매초 수집한 전체 온도 시계열은 그래프의 메모리 데이터로 관리합니다.

## AI 활용

실시간 온도 조회와 고온 알람, 이력 저장·카카오톡 알림 등 필요한 기능을 제가 정의했습니다. AI와 개발 순서 및 설계를 보완하고 C#·SQL 코드 생성과 수정, 오류 로그 분석에 도움을 받았습니다. 장비 접속 정보 식별, 실제 배선 점검, 연결 방식 변경, 실장비 시험 및 화면·DB·카카오톡 결과 대조는 제가 수행했습니다. 모든 코드를 독자적으로 작성했다는 의미는 아닙니다. 활용 범위는 [개발 과정](docs/development.md#ai-활용)에 기록했습니다.

## 기록 기준

구현 설명은 소스 커밋 `728a3a6d74eb2a9feabbeb737930c0db223c7c33`을 기준으로 작성했습니다. 설계 당시 검토 사항과 현재 구현의 차이, 실행 환경에 따른 제약은 각 상세 문서에 함께 기록했습니다.
