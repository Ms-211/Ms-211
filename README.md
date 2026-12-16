<div align="center">

<sub>SOFTWARE DEVELOPER</sub>

# KIM MIN SUNG · 김민성

### 고객의 요구를 이해하고, 더 나은 가치를 만드는 개발자

고객의 요청에서 출발하여, 미처 발견하지 못한 불편함을 찾고<br>
더 나은 업무 흐름과 사용 경험을 설계합니다.

</div>

---

## 핵심 역량

| 요구사항 분석 | 문제 발굴 및 개선 | 업무 효율화 |
| :--- | :--- | :--- |
| 고객의 요청과 업무 환경을 이해하고, 핵심 요구사항을 파악합니다. | 고객이 미처 인지하지 못한 불편함과 개선 가능성을 발견합니다. | 복잡하고 반복적인 업무를 편리하고 효율적인 서비스로 전환합니다. |

기업 웹 서비스 개발, 프리랜서 프로젝트, 사업 운영 경험을 바탕으로 고객과 개발자 양쪽의 관점에서 문제를 바라봅니다.

고객의 요구사항을 분석하고, 요청에 포함되지 않은 개선 요소까지 발견하는 것이 저의 강점입니다.

기존의 개발 경험을 바탕으로 AI 개발 도구를 적극적으로 활용하며, 특정 언어나 프레임워크에 얽매이지 않는 유연한 개발을 지향합니다. 프로젝트의 목적과 고객의 요구사항에 따라 적합한 기술을 선택하고 구현합니다.

## 대표 프로젝트

### 01. [JoPingPong](https://github.com/Ms-211/JoPingPong-portfolio) — 레슨 관리 업무 자동화

<table>
<tr>
<td width="38%" valign="top">
<a href="https://github.com/Ms-211/JoPingPong-portfolio"><img src="https://raw.githubusercontent.com/Ms-211/JoPingPong-portfolio/main/docs/screenshots/dashboard.png" alt="가상 회원 데이터로 구성한 레슨 관리 대시보드" width="100%"></a>
</td>
<td valign="top">
<p><b>문제 정의</b><br>출석과 레슨권 잔여 횟수를 별도로 관리하면 기록 누락, 중복 차감, 잘못된 승인 취소가 발생할 수 있습니다.</p>
<p><b>해결 방법</b><br>QR 출석 요청 → 코치 승인 → 레슨권 자동 차감 → 취소 시 복구를 하나의 업무 흐름으로 연결했습니다.</p>
<p><b>기술적 판단</b><br>PostgreSQL RPC와 잠금·상태 재검사를 통해 중복 처리를 방어하고, 원래 차감한 레슨권을 식별해 복구합니다. 승인 당시의 잔여 횟수와 감사 이력도 보존하도록 설계했습니다.</p>
<sub>Next.js · TypeScript · PostgreSQL · Supabase · Cloudflare</sub>
</td>
</tr>
</table>

[소스코드](https://github.com/Ms-211/JoPingPong-portfolio) · [DB 설계](https://github.com/Ms-211/JoPingPong-portfolio/blob/main/docs/database.md) · [트러블슈팅](https://github.com/Ms-211/JoPingPong-portfolio/blob/main/docs/troubleshooting.md)

### 02. [Sunday Pingpong League](https://github.com/Ms-211/sunday-pingpong-league) — 리그 운영 및 통계 자동화

<table>
<tr>
<td width="38%" valign="top">
<a href="https://github.com/Ms-211/sunday-pingpong-league"><img src="https://raw.githubusercontent.com/Ms-211/sunday-pingpong-league/main/docs/images/league-board.png" alt="가상 선수와 경기 데이터로 구성한 리그 대진표" width="100%"></a>
</td>
<td valign="top">
<p><b>문제 정의</b><br>대진표 작성, 경기 기록, 동률자 순위 계산과 시즌 통계 집계를 수작업으로 처리하면 운영 부담이 커집니다.</p>
<p><b>해결 방법</b><br>참가자 등록부터 대진 생성, 현장 결과 입력, 순위 산정, 시즌 통계까지 하나의 웹 서비스로 구성했습니다.</p>
<p><b>기술적 판단</b><br>동률자 간 상대 전적과 세트 득실을 반영한 순위 계산 로직을 구현했습니다. 참가 당시의 이름·부수를 스냅샷으로 저장해 선수 정보 수정 후에도 과거 기록을 유지합니다.</p>
<sub>Next.js · TypeScript · PostgreSQL · Supabase</sub>
</td>
</tr>
</table>

[소스코드](https://github.com/Ms-211/sunday-pingpong-league) · [순위 계산 로직](https://github.com/Ms-211/sunday-pingpong-league/blob/main/src/domain/standings/calculateStandings.ts)

### 03. 하나에프앤씨 — 기업 웹사이트 및 통계 대시보드

**프리랜서 개발 프로젝트 · 실제 기업 의뢰**

기업의 의뢰를 받아 유상으로 수행한 프로젝트입니다. 공개 저장소인 Linen Studio는 실제 개발 결과물을 바탕으로 기업 내부 자료와 운영 연동을 제외하고 재구성한 포트폴리오 데모입니다.

<table>
<tr>
<td width="38%" valign="top">
<a href="https://github.com/Ms-211/linen-studio-portfolio"><img src="https://raw.githubusercontent.com/Ms-211/linen-studio-portfolio/main/previews/dashboard.png" alt="가상 통계 데이터 대시보드" width="100%"></a>
</td>
<td valign="top">
<p><b>문제 정의</b><br>고객이 서비스 정보를 쉽게 파악하고 문의할 수 있어야 하며, 운영자는 방문·검색·문의 지표를 확인할 수 있어야 합니다.</p>
<p><b>해결 방법</b><br>반응형 홈페이지와 문의폼, 방문 추이·검색 성과·문의 전환율을 확인하는 통계 대시보드를 개발했습니다.</p>
<p><b>기술적 판단</b><br>입력 검증과 오류 안내를 구성하고, 통계 조회 기간을 빠르게 변경해도 이전 응답이 최신 화면을 덮어쓰지 않도록 처리했습니다. 원본 프로젝트에서는 GA4·Search Console API 및 문의 이메일을 연동했습니다.</p>
<sub>HTML · CSS · JavaScript · Cloudflare</sub>
</td>
</tr>
</table>

[실제 운영 사이트](https://hanafnc.com/) · [공개 데모 소스코드 (Linen Studio)](https://github.com/Ms-211/linen-studio-portfolio) · [기술 문서](https://github.com/Ms-211/linen-studio-portfolio/blob/main/docs/PROJECT.md)

### 04. [Mongmong Play](https://github.com/Ms-211/mongmong_app_portfolio) — 매장 태블릿 전용 웹 앱

**실제 매장 운영 서비스 · Flutter Web · 가로형 태블릿 전용**

보드게임 카페 몽몽플레이를 방문한 고객이 매장 태블릿에서 직접 게임을 찾고 추천받으며, 메뉴와 이용 정보를 확인할 수 있도록 개발한 웹 애플리케이션입니다.

**[실제 운영 웹 앱 바로가기](https://mongmongplay.pages.dev/)**  
<sub>매장 내 가로형 태블릿 화면에 맞춰 개발한 서비스입니다. PC에서는 가로 화면으로 확인하는 것을 권장합니다.</sub>

<table>
<tr>
<td width="38%" valign="top">
<a href="https://mongmongplay.pages.dev/"><img src="https://raw.githubusercontent.com/Ms-211/mongmong_app_portfolio/main/mongmong-home.png" alt="몽몽플레이 실제 운영 태블릿 웹 앱 메인 화면" width="100%"></a>
</td>
<td valign="top">
<p><b>문제 정의</b><br>수백 종의 보드게임 중 인원과 취향에 맞는 게임을 찾기 어렵고, 게임 위치와 이용 정보를 매번 직원에게 문의해야 하는 불편함을 줄이고자 했습니다.</p>
<p><b>해결 방법</b><br>409종의 게임 데이터를 활용해 조건별 검색·추천, 게임 상세 정보와 설명 영상, 매장 내 게임 위치, 메뉴 및 이용 안내를 하나의 태블릿 전용 웹 앱으로 구성했습니다.</p>
<p><b>기술적 판단</b><br>플레이 가능한 인원을 먼저 확인하고 장르·난이도·시간 등 선호 조건에 가중치를 부여하는 규칙 기반 추천을 구현했습니다. Flutter Web을 활용해 브라우저에서 접근할 수 있도록 하고, 매장 내 가로형 태블릿을 중심으로 화면과 탐색 흐름을 구성했습니다.</p>
<sub>Flutter Web · Dart · JSON · Cloudflare Pages</sub>
</td>
</tr>
</table>

<sub>실제 운영 웹 앱의 메인 화면입니다. 이미지를 클릭하면 운영 서비스로 이동합니다.</sub>

[공개 데모 소스코드](https://github.com/Ms-211/mongmong_app_portfolio) · [추천 로직 문서](https://github.com/Ms-211/mongmong_app_portfolio/blob/main/docs/recommendation.md)


> JoPingPong, Sunday Pingpong League, Linen Studio의 이미지는 가상 데이터 기반의 공개 예시이며, Mongmong Play의 이미지는 실제 운영 화면입니다. 공개 저장소는 운영 데이터와 분리되어 있으며, Linen Studio의 공개 데모에는 실제 외부 API 및 문의 전송 연동이 포함되어 있지 않습니다.

## 실무 경험

**QCN | 웹 개발 및 운영 | 2022.08 – 2023.11**

- 사내 그룹웨어 개발·유지보수, 신규 화면 및 Crownix Report 리포트 제작
- 윤선생 베이직·웰스터디 웹 서비스 개발, 고객사 VOC 처리
- 마케팅 비용 부과 대상 식별 로직 및 DB 테이블 설계, **고객 데이터 약 28,000건 정합성 개선**
- Docker·Zabbix 기반 사내 모니터링 시스템 구축 및 Mattermost 자동 알림 연동

**프리랜서 | 하나에프앤씨 기업 웹사이트 및 통계 대시보드 개발**

- 기업 고객의 요구사항을 반영한 반응형 웹사이트 및 문의 기능 개발
- 문의 입력 검증, 첨부파일 처리 및 이메일 전송 기능 구현
- GA4·Google Search Console API 연동 및 방문·검색·문의 통계 대시보드 개발
- Cloudflare 기반 서비스 배포 구성

사업체 운영 경험을 통해서도 현업의 요구사항을 파악하고 실제 운영에 필요한 서비스를 기획·개발해 왔습니다.

## 개발 방식

<div align="center">

**01 고객 요청 분석 → 02 기획 → 03 요구사항 보완**<br>
↓<br>
**04 시스템·DB 설계 → 05 코드 작성 → 06 테스트**

</div>

특히 **요구사항 보완 단계**를 중요하게 생각합니다. 고객의 요청을 정리한 뒤 누락된 기능과 예외 상황을 검토하고, 설계 단계에서 업무 규칙과 데이터 정합성을 고려합니다.

Codex는 요구사항 정리, 설계 검토, 코드 작성 및 수정, 테스트에 활용합니다. 생성된 코드가 의도한 업무 규칙을 충족하는지 확인하고, 정상 흐름뿐 아니라 중복 처리·권한·오류 상황도 검증하는 것을 중요하게 생각합니다.

## 기술 스택

**주력 분야 — Java · 데이터베이스 · AI 활용 개발**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-181717?style=flat-square)

| 분야 | 사용 경험 |
| :--- | :--- |
| 웹 개발 | Spring, MyBatis, JSP, JavaScript, TypeScript, Next.js, React, HTML, CSS |
| 데이터베이스 | Oracle, PostgreSQL, MySQL, MariaDB |
| 앱 개발 | Flutter, Dart |
| 인프라·배포 | Linux, Docker, Zabbix, Cloudflare, Supabase |
| 개발 도구 | Git, GitHub, Codex, ChatGPT |

## 자격증

**SQLD (SQL 개발자)** · 2021.12.17<br>
**ADsP (데이터분석 준전문가)** · 2024.09.06<br>
<sub>한국데이터산업진흥원</sub>

<details>
<summary>기타 보유 자격증 (3개)</summary>

| 자격증 | 발급기관 | 취득일 |
| :--- | :--- | :--- |
| 네트워크 관리사 2급 | 한국정보통신자격협회 | 2020.05.19 |
| 컴퓨터 활용능력 2급 | 대한상공회의소 | 2020.02.21 |
| 워드프로세서 | 대한상공회의소 | 2019.02.15 |

</details>
