# TapInFlow 사용자 핸드북

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/English-2563EB?style=for-the-badge" alt="English"></a>
  <a href="./README_ZH.md"><img src="https://img.shields.io/badge/简体中文-E11D48?style=for-the-badge" alt="简体中文"></a>
  <a href="./README_ES.md"><img src="https://img.shields.io/badge/Español-16A34A?style=for-the-badge" alt="Español"></a>
  <a href="./README_FR.md"><img src="https://img.shields.io/badge/Français-9333EA?style=for-the-badge" alt="Français"></a>
  <a href="./README_JA.md"><img src="https://img.shields.io/badge/日本語-F59E0B?style=for-the-badge" alt="日本語"></a>
  <a href="./README_KO.md"><img src="https://img.shields.io/badge/한국어-0EA5E9?style=for-the-badge" alt="한국어"></a>
  <a href="./README_DE.md"><img src="https://img.shields.io/badge/Deutsch-64748B?style=for-the-badge" alt="Deutsch"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🤖-AI_기반-8B5CF6?style=flat-square" alt="AI 기반">
  <img src="https://img.shields.io/badge/⚡-실시간-10B981?style=flat-square" alt="실시간">
  <img src="https://img.shields.io/badge/📊-시각화-3B82F6?style=flat-square" alt="시각화">
  <img src="https://img.shields.io/badge/📱-모바일_우선-F59E0B?style=flat-square" alt="모바일 우선">
  <img src="https://img.shields.io/badge/🖥️-대화면-0EA5E9?style=flat-square" alt="대화면">
  <img src="https://img.shields.io/badge/📋-인사이트_리포트-EC4899?style=flat-square" alt="인사이트 리포트">
  <img src="https://img.shields.io/badge/📄-PDF_내보내기-DC2626?style=flat-square" alt="PDF 내보내기">
  <img src="https://img.shields.io/badge/🌍-7개_언어-F97316?style=flat-square" alt="7개 언어">
</p>

> TapInFlow — AI 기반 실시간 투표 및 청중 인터랙션

TapInFlow는 AI 네이티브 청중 인터랙션 플랫폼입니다. 주제를 입력하거나 파일을 가져오면 AI가 자동으로 인터랙티브 투표를 생성합니다. 원클릭으로 라이브 세션을 시작하고, 실시간 응답을 수집하며, 전문 리포트를 내보낼 수 있습니다.

활용 분야: 워크숍, 강의, 팀 회고, 제품 리서치, 전체 회의, 시장 조사 등.

웹사이트: [tapinflow.com](https://tapinflow.com)

---

## 목차

- [개요](#개요)
- [시작하기](#시작하기)
- [핵심 기능](#핵심-기능)
- [프레젠테이션 모드](#프레젠테이션-모드)
- [지원 파일 형식](#지원-파일-형식)
- [질문 유형](#질문-유형)
- [요금제](#요금제)
- [활용 사례](#활용-사례)
- [지원 언어](#지원-언어)
- [자주 묻는 질문](#자주-묻는-질문)
- [피드백](#피드백)

---

## 개요

TapInFlow는 청중 인터랙션, 라이브 투표, 실시간 피드백에 AI를 접목하여 발표자, 교육자, 퍼실리테이터, 팀 리더가 수동적인 청중을 능동적인 참여자로 바꿀 수 있도록 돕습니다.

```mermaid
flowchart LR
    A([🎯 주제 입력]) --> B([🤖 AI 생성]) --> C([🚀 라이브 시작]) --> D([📋 리포트 내보내기])

    style A fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E
    style B fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    style C fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    style D fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843
```

4단계로 일방적인 프레젠테이션을 라이브 인터랙티브 대화로 바꿀 수 있습니다.

---

## 시작하기

### 호스트: 세션 만들기

1. **사이트 열기** — [tapinflow.com](https://tapinflow.com)에서 "Host a session" 클릭
2. **로그인** — Google 또는 이메일/비밀번호로 로그인 (첫 로그인 시 자동 가입)
3. **세션 이름 지정** — 제목과 AI가 질문을 생성할 주제 설명 입력
4. **콘텐츠 가져오기 (선택)** — 프레젠테이션 파일 업로드, URL 붙여넣기, 또는 참고 텍스트 입력
5. **생성** — AI가 다양한 형식의 후보 질문을 준비
6. **수정** — 자유롭게 편집, 순서 변경, 삭제 또는 추가
7. **라이브 시작** — 세션을 시작하면 참가 코드와 QR 코드 생성
8. **공유** — 대화면에 코드나 QR을 표시하거나 링크를 직접 공유

### 참가자: 세션 참여하기

1. **사이트 열기** — [tapinflow.com](https://tapinflow.com)에서 "Join with code" 클릭
2. **참가 코드 입력** — 호스트가 공유한 코드 입력
3. **닉네임 선택** — 선택 사항; 비워두면 "Guest"
4. **인터랙션 시작** — 화면 안내에 따라 응답
5. **가입 불필요** — 참가자는 계정 없이 참여 가능

---

## 핵심 기능

### 🤖 스마트 질문 생성

주제를 입력하거나 파일을 업로드하면 고품질 후보 질문을 생성 — AI가 단일 선택, 복수 선택, 자유 텍스트, 평점 척도를 자동 조합합니다.

- 다양한 형식의 파일 및 URL 가져오기
- 여러 라운드, 완전 편집 가능
- 세션당 최대 10라운드

### 📊 실시간 인터랙션

청중이 응답하면 대화면이 풍부한 시각화로 실시간 업데이트됩니다.

- 워드 클라우드 / 도넛 차트 / 막대 그래프 / 평점 게이지
- 실시간 참가자 수 표시
- 모바일 최적화 — 스캔하고 바로 참여

### 📋 인사이트 리포트

세션 종료 시 전문 리포트가 자동 생성됩니다.

- 요약 및 질문별 분석
- 핵심 발견과 참가자 인용
- AI 생성 추천 사항 및 액션 아이템
- PDF 또는 Markdown으로 내보내기

---

## 프레젠테이션 모드

- **전체 화면** — 방해 없는 콘텐츠 중심
- **키보드 제어** — 화살표 키로 질문 전환, 스페이스로 진행
- **라이트 & 다크 테마** — 즉시 전환
- **화면 QR 코드** — 청중이 스캔하여 즉시 참여
- **실시간 참가자 수** — 응답 도착을 라이브로 확인

**키보드 단축키:**

| 키 | 동작 |
|----|------|
| `→` 또는 `Space` | 다음 질문 / 첫 번째 질문 활성화 |
| `←` | 이전 질문 |
| `T` | 라이트 / 다크 테마 전환 |
| `Esc` | 프레젠테이션 모드 종료 |

---

## 지원 파일 형식

| 형식 | 설명 |
|------|------|
| PPTX | PowerPoint 프레젠테이션 |
| PDF | PDF 문서 |
| DOCX | Word 문서 |
| Markdown | Markdown 텍스트 파일 |
| TXT | 일반 텍스트 파일 |
| URL | 웹 링크 (콘텐츠 자동 추출) |

---

## 질문 유형

| 유형 | 설명 | 시각화 |
|------|------|--------|
| 단일 선택 | 여러 옵션 중 하나 선택 | 도넛 / 원형 / 막대 차트 |
| 복수 선택 | 여러 옵션 중 복수 선택 | 막대 그래프 |
| 자유 텍스트 | 자유 형식 텍스트 응답 | 워드 클라우드 |
| 1–5 평점 | 1~5점으로 평가 | 분포 포함 평점 게이지 |

---

## 요금제

| 요금제 | 가격 | 세션 수 | 비고 |
|--------|------|---------|------|
| 무료 | $0 | 5세션 | 신용카드 불필요 |
| 스타터 | $9.99 | 20세션 | 일회성 구매, 가끔 사용 |
| 프로 팩 | $24.99 | 120세션 | 일회성 구매, 세션당 최저가 |
| 월간 프로 | $19.99/월 | 무제한 | 언제든 해지 가능 |
| 연간 프로 | $119.99/년 | 무제한 | 월간 대비 50% 절약 |

> 1세션 = 최대 10라운드 질문이 포함된 1회 인터랙티브 이벤트.

**모든 요금제에 포함:** AI 질문 생성, 실시간 투표 및 시각화, 파일 및 URL 가져오기, AI 분석 리포트, PDF 및 Markdown 내보내기.

**구독**은 각 결제 주기 종료 시 자동 갱신되며 언제든 해지할 수 있습니다.

---

## 활용 사례

| 사례 | 설명 |
|------|------|
| 워크숍 및 교육 | 교육 효과를 즉시 측정 — 참가자가 평가하고 지식 격차를 파악하며 개선을 제안 |
| 강의 및 학술 세션 | AI가 슬라이드에서 이해도 테스트를 생성; 학생들이 스캔하여 응답 |
| 팀 회고 | 모든 목소리가 들리는 익명 회고 — 시스템이 합의와 이견을 자동 강조 |
| 제품 리서치 | UX, 기능 우선순위, 만족도에 대한 질문을 AI가 실시간 생성 |
| 전체 회의 | 리더십 발표 중 직원들이 실시간 투표; AI가 감성 분석 요약 |
| 시장 조사 | 이벤트에서 프레젠테이션 자료를 가져오기; 참석자가 QR로 응답 |

---

## 지원 언어

TapInFlow는 7개 언어를 지원합니다. 내비게이션 바의 언어 전환기를 사용하세요:

| 언어 | 코드 |
|------|------|
| English | en |
| 简体中文 | zh |
| Español | es |
| Français | fr |
| 日本語 | ja |
| 한국어 | ko |
| Deutsch | de |

AI 질문 생성 및 리포트는 선택한 언어에 맞게 생성됩니다.

---

## 자주 묻는 질문

### Q: 어떤 로그인 방법이 있나요?
**A:** Google 로그인과 이메일/비밀번호. 첫 사용자는 자동 가입됩니다.

### Q: 참가자에게 계정이 필요한가요?
**A:** 아니요. 참가 코드만 있으면 됩니다.

### Q: 무료로 사용할 수 있나요?
**A:** 네. 신규 사용자는 모든 기능이 포함된 5세션을 무료로 이용할 수 있습니다. 신용카드 불필요.

### Q: 한 세션에 질문이 몇 개까지 가능한가요?
**A:** 세션당 최대 10라운드. AI가 자동 생성하며 자유롭게 편집, 추가, 삭제할 수 있습니다.

### Q: 데이터는 안전한가요?
**A:** 네. 사이트 전체에 HTTPS 암호화 적용. 자세한 내용은 [개인정보 처리방침](https://tapinflow.com/privacy)을 참조하세요.

### Q: 환불 가능한가요?
**A:** 크레딧 팩은 제공 후 환불 불가. 구독은 다음 결제 주기 전에 언제든 해지 가능. [환불 정책](https://tapinflow.com/refund)을 참조하세요.

---

## 피드백

버그나 개선 제안이 있으시면 이 저장소에서 [Issue를 생성](https://github.com/TokenRice/tapinflow-user-handbook/issues)해 주세요.

이메일: [ai@tokenrice.com](mailto:ai@tokenrice.com)
