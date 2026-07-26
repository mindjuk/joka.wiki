<div align="center">
<img src="https://github.com/user-attachments/assets/25dc1c27-6961-4e69-80dd-077e4acc38fb" alt="JOKA" width=1080>
</div>

# 📷 JOKA

> **초대받은 가족만 들어올 수 있는 사적인 사진 앨범 웹앱**

JOKA는 가족 단위로 사진을 앨범별로 관리하는 서비스입니다.

- 단체 채팅방에 올린 사진은 며칠이면 스크롤에 묻히고,  
- 일정 기간이 지나면 만료되어 원본을 다시 구하기 어려운 경우도 많습니다.  
- 여러 채팅방에 나눠 올리는 것도 매번 번거롭습니다.  

결국 정작 필요한 순간엔, 사진이 어디 있는지부터 찾아야 했습니다.  

이런 문제에서 출발해,   
**앨범 단위로 접근 권한을 나누고** `원본 화질을 보존`한 채 한 곳에 모아 공유하는 것을 핵심 기능으로 설계했습니다.

---

## 이 위키는 무엇인가요?

이 위키는 JOKA의 결과물이 아니라, 그 결과에 이르기까지의 판단을 기록해두는 공간입니다. 
- 어떤 제약이 있었는지, 
- 어떤 선택지 앞에서 고민했는지, 
- 무엇을 얻고 그 대가로 무엇을 감수했는지를 남깁니다.

그래서 잘 풀린 결정만 담지 않았습니다. 
각 문서 끝에는 아직 해결하지 못한 부분을 그대로 적어두었습니다.  
코드에 남아 있는 빈틈이 다음 결정의 출발점이 되기 때문입니다.  

이 위키는 고정된 문서가 아니며, 실사용 데이터와 이후 논의에 따라 계속 갱신됩니다.

---

## 🚀 Quick Start | 어디부터 보면 좋을까요?

### JOKA가 어떤 서비스인지 궁금하다면
- 👉 **[저장소 README](https://github.com/mindjuk/joka)**  
  → 화면과 기능을 데모 영상으로 빠르게 확인할 수 있습니다.

### 처음 오셨거나 용어가 낯설다면
- 👉 **[용어집](용어집)**  
  → `Media`는 사진 파일이 아니고 `cid`는 단순한 id가 아닙니다.  
  이 두 가지만 알아도 나머지 문서가 훨씬 잘 읽힙니다.

### 프론트엔드 설계와 관측 체계가 궁금하다면
- 👉 **[사용자 경험](사용자-경험)**  
  → 사용자가 겪는 순간을 어떻게 다듬었고, 무슨 일이 일어났는지 어떻게 알아냈는가.  
  업로드·이미지 표시 흐름과 로그·수집 파이프라인 두 갈래로 이어집니다.

### 도메인 규칙과 협업 방식이 궁금하다면
- 👉 **[도메인과 계약](도메인과-계약)**  
  → 이 서비스의 핵심 규칙과, 그것을 프론트·백엔드가 어긋나지 않게 나눠 만든 방법.

---

## 📚 전체 결정 목록

| # | 문서 | 한 줄 요약 |
|:--|:--|:--|
| Obs-01 | **[180초 뒤 죽는 URL](180초-뒤-죽는-URL)** | presigned URL 만료를 재서명 신호로 전환. 실패한 사진 한 장만 다시 받는다 |
| Obs-02 | **[빠른 업로드보다 정직한 진행률](빠른-업로드보다-정직한-진행률)** | 총 시간을 포기하고 개별 피드백의 정확성을 택함 |
| Obs-03 | **[방금 올린 사진을 다시 받지 않는다](방금-올린-사진을-다시-받지-않는다)** | 낙관적 삽입. 단 정렬이 반대면 틀리므로 그때만 후퇴 |
| Obs-04 | **[정상 동작이 오류로 보고될 때](정상-동작이-오류로-보고될-때)** | 정상 흐름과 결함을 다른 축으로 나눠 알림 노이즈 제거 |
| Obs-05 | **[행동 기록을 직접 모으기로 했다](행동-기록을-직접-모으기로-했다)** | 제품 지표를 오류 추적에서 떼어냄. 설계와 구현이 달라진 기록 포함 |
| Obs-06 | **[식별하지 않고 이어 붙이기](식별하지-않고-이어-붙이기)** | 단방향 해시·경로 정규화·동의 게이트로 개인 식별을 차단 |
| Domain-01 | **[권한은 사람이 아니라 앨범에 붙는다](권한은-사람이-아니라-앨범에-붙는다)** | 권한 단위를 Actor(앨범 × 사람 × 역할)로 정의. 매 요청 재계산 |
| Domain-02 | **[서버는 그 파일을 본 적이 없다](서버는-그-파일을-본-적이-없다)** | 클라이언트의 말 대신 스토리지에 직접 확인 |
| Domain-03 | **[DRAFT-PREPARING-COMPLETE 상태 머신](DRAFT-PREPARING-COMPLETE-상태-머신)** | `DRAFT → PREPARING → COMPLETE`, 되돌아가는 전이는 거부 |
| Contract-01 | **[OpenAPI 단일 원본, 계약 위반은 따로 센다](OpenAPI-단일-원본,-계약-위반은-따로-센다)** | 명세 한 곳에서 타입·검증 생성, 계약 위반은 별도 종류로 |
| Contract-02 | **[세 요청이 동시에 만료를 만날 때](세-요청이-동시에-만료를-만날-때)** | 메모리 보관 + 동시 만료 시 갱신 한 번으로 합치기 |

---

## 팀 Mindjuk

<table>
  <tbody>
    <tr>
      <td align="center"><b><a href="https://github.com/injuk">인죽</a></b></td>
      <td align="center"><b><a href="https://github.com/mindaaaa">민다</a></b></td>
    </tr>
    <tr>
      <td align="center">
        <div style="width: 150px; height: 150px; background: linear-gradient(135deg, #6EABC7 0%, #4A90A4 100%); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto; overflow: hidden;">
          <span>
            <img src="https://ca.slack-edge.com/T02MLGUDB0T-U02MNPLLJRJ-8f61ff48e03d-512" alt="인죽" width=150 />
          </span>
        </div>
      </td>
      <td align="center">
        <div style="width: 150px; height: 150px; background: linear-gradient(135deg, #FFDE74 0%, #FFD700 100%); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto; overflow: hidden;">
          <span>
            <img src="https://ca.slack-edge.com/T02MLGUDB0T-U02MLGLH7HQ-e505c6b03401-512" alt="민다" width=150 />
          </span>
        </div>
      </td>
    </tr>
    <tr>
      <td align="center"><b>Backend</b><br/>도메인 설계 &amp; API</td>
      <td align="center"><b>Frontend</b><br/>UX &amp; 인터랙션</td>
    </tr>
    <tr>
      <td align="center"><b>((🍾) =&gt; 🍾.length &gt; 3<br/>? throw new Error()<br/>: "ok")();</b></td>
      <td align="center"><b>귀여움 담당😘</b></td>
    </tr>
  </tbody>
</table>

```text
by you, for family, memories, and precious moments.
```

두 명이 나눠 개발했고, **도메인 정책은 함께 설계**했습니다.  
이 위키는 프론트엔드 관점에서 작성되었으며,  
백엔드 영역은 두 쪽이 맞물리는 지점 위주로 다룹니다.

---

## 📋 주요 문서

- 🎨 **[UI 디자인 (Figma)](https://www.figma.com/design/CMmFH7bo58ly7bQ0mnidNw/Joka---Full-App?node-id=12-10&p=f&t=dAfd9nBVgZmOAeCh-0)**  
  → JOKA의 모든 화면을 포함한 UI 자료

- 💾 **[저장소 (GitHub)](https://github.com/mindjuk/joka)**  
  → 소스 코드와 서비스 소개

---

## 기술 구성

| 영역 | 구성 |
|:--|:--|
| 공통 | TypeScript · pnpm + Turborepo 모노레포 · Zod |
| 프론트엔드 | React 19 · Vite · TanStack Query · Zustand · Tailwind CSS v4 · FSD |
| 백엔드 | Hono · Cloudflare Workers · Drizzle ORM · PostgreSQL |
| 스토리지 | S3 호환 오브젝트 스토리지 |
| 비동기 처리 | Cloudflare Queues + 썸네일 전용 워커 |
| 관측 | Sentry · Microsoft Clarity · 자체 이벤트 수집 |

---

## 현재 상태

기능 개발이 일단락되어, 지금은 **실사용 로그를 3주간 수집하는 단계**입니다.

이 기간에 쌓이는 데이터로 다음을 판단할 예정입니다.

- 로그 계층별 표본 추출 비율이 적정한가
- 업로드가 실제로 어느 단계에서 실패하는가
- 순차 업로드가 체감상 충분히 빠른가

일부 문서의 *미해결 사항*은 이 수집 결과를 전제로 하고 있어,  
3주 뒤 내용이 갱신될 예정입니다.

---

_마지막 업데이트: 2026-07-26_