<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFD3A5,100:FFC3A0&height=180&text=Media%20State&fontSize=60&fontColor=6A4A3A">

> 업로드를 여러 단계로 쪼개자 "파일 없는 사진 기록"이라는 중간 상태가 실재하게 되었습니다.  
> 이 중간 상태를 도메인 객체가 직접 관리하게 하고, 되돌아가는 전이를 거부하도록 했습니다.

</div>

---

## 1. 배경

사진 원본이 서버를 거치지 않는 구조([ADR](https://github.com/mindjuk/joka/wiki/%EC%84%9C%EB%B2%84%EB%8A%94-%EA%B7%B8-%ED%8C%8C%EC%9D%BC%EC%9D%84-%EB%B3%B8-%EC%A0%81%EC%9D%B4-%EC%97%86%EB%8B%A4))를 택하면서  
업로드는 한 번의 요청으로 끝나지 않게 되었습니다.

파일을 받는 주체와 기록을 남기는 주체가 다르기 때문에, 그 사이에 **어정쩡한 시점들**이 생깁니다.

- 사진 기록은 만들어졌는데 파일이 아직 없는 시점
- 파일은 올라갔는데 아직 유효한지 확인되지 않은 시점

한 번의 요청으로 처리했다면 존재하지 않았을 시점들입니다.  
그리고 사용자는 언제든 브라우저를 닫을 수 있으므로, **이 중간 시점에서 영원히 멈추는 기록**이 생길 수 있습니다.

이것을 어떻게 다룰지 정해야 했습니다.

---

## 2. 결정

### 📌 세 상태를 순서대로 지나간다

`Media`에 상태를 도입하고, 앞으로만 갈 수 있게 했습니다.

```mermaid
stateDiagram-v2
  [*] --> DRAFT: 기록 생성
  DRAFT --> PREPARING: 파일 확인 후 정보 부착
  PREPARING --> COMPLETE: 확정
  COMPLETE --> [*]

  note right of DRAFT
    파일 없음 · 목록에 안 보임
  end note
  note right of PREPARING
    파일 있음 · 아직 미확정
  end note
  note right of COMPLETE
    목록 노출 · 즐겨찾기 가능
  end note
```

### 📌 전이 규칙은 도메인 객체가 강제한다

상태를 바꾸는 요청이 들어오면, `Media` 객체가 **스스로 판단해 거부**합니다.  
호출하는 쪽이 검사를 잊어도 통과할 수 없습니다.

```
수정 요청 처리:
  요청 대상이 이 미디어가 맞는지 확인   → 아니면 충돌 오류
  요청된 상태가 현재보다 앞인지 확인    → 아니면 충돌 오류
  검증을 통과한 값으로 새 객체 생성
```

객체는 값을 바꾸지 않고 **새 객체를 만들어 반환**합니다.  
따라서 잘못된 상태의 객체가 만들어지는 일 자체가 없습니다.

전이 조건은 사용하는 쪽이 직접 조합하지 않고, 도메인이 제공하는 질문으로 묻습니다.

| 질문                        | 의미                                   |
| :-------------------------- | :------------------------------------- |
| 파일을 붙일 준비가 되었는가 | `DRAFT` 상태이고 아직 파일 정보가 없다 |
| 확정할 준비가 되었는가      | `PREPARING` 상태이고 파일 정보가 있다  |

### 📌 클라이언트의 다섯 단계와 대응한다

프론트엔드의 업로드 단계와 서버의 상태는 정확히 맞물립니다.

```mermaid
sequenceDiagram
  participant C as 클라이언트
  participant S as 서버
  participant O as 스토리지
  participant Q as 썸네일 큐

  C->>S: 1 · 기록 생성
  S-->>C: DRAFT 상태 미디어

  C->>S: 2 · 업로드 URL 요청
  S-->>C: 한시적 업로드 URL

  C->>O: 3 · 파일 직접 전송

  C->>S: 4 · 업로드 사실 등록
  S->>O: 실제로 있는지 확인
  S-->>C: PREPARING 으로 전이

  C->>S: 5 · 확정
  S->>O: 다시 한 번 확인
  S-->>C: COMPLETE 로 전이
  S->>Q: 썸네일 작업 발행 (응답을 막지 않음)
```

사용자 목록 조회는 `COMPLETE`만 대상으로 하므로, 중간에 멈춘 기록은 화면에 나타나지 않습니다.

### 📌 썸네일은 확정 이후 비동기로 처리한다

확정이 끝나면 썸네일 추출 작업을 큐에 발행합니다.  
이 발행은 **응답을 지연시키지 않습니다.** 응답을 보낸 뒤 백그라운드에서 처리되도록 넘깁니다.

작업을 처리하는 쪽은 별도의 워커이며, **실패해도 재시도하지 않고 그대로 넘어갑니다.**  
한 건의 실패가 배치 전체를 다시 처리하게 만드는 것을 막기 위해서입니다.

썸네일이 없는 사진은 목록에서 원본 이미지로 대체해 표시합니다.

---

## 3. 근거

### 📌 왜 상태를 도메인 객체에 두었나

상태 전이 규칙을 각 유스케이스에 흩어놓으면, 새 기능을 추가할 때마다 규칙을 다시 써야 합니다.  
그러다 한 곳에서 빠뜨리면 잘못된 상태의 데이터가 만들어지고,  
그 데이터는 **이후 모든 코드의 전제를 무너뜨립니다.**

객체가 스스로 거부하면 규칙이 한 곳에만 존재합니다.

### 📌 왜 되돌아가는 전이를 금지했나

되돌아갈 수 있게 하면 "확정된 사진의 파일을 다시 바꾸는" 경로가 열립니다.  
그러면 확정이라는 개념 자체가 의미를 잃습니다.

사진을 교체하고 싶다면 새로 올리는 것이 맞다고 보았습니다.

### 📌 왜 목록을 COMPLETE로 제한했나

중간 상태의 기록이 목록에 나타나면, 사용자는 **깨진 이미지 칸**을 보게 됩니다.  
파일이 없거나 아직 유효성이 확인되지 않았기 때문입니다.

미완성 상태를 사용자에게 노출하지 않는 편이 낫다고 판단했습니다.

### 📌 왜 썸네일을 기다리지 않나

썸네일 추출은 원본을 내려받아 변환하고 다시 올리는 작업이라 시간이 걸립니다.  
확정 응답을 여기까지 기다리게 하면 사용자가 체감하는 업로드 시간이 눈에 띄게 늘어납니다.

> [!NOTE]
> 반면 썸네일이 없어도 목록은 원본으로 표시할 수 있습니다.  
> **없어도 되는 것을 기다리지 않는다**는 원칙을 적용했습니다.

### 📌 왜 썸네일 실패를 재시도하지 않나

이미지 변환에는 비용이 붙습니다. 실패한 작업을 반복 재시도하면 비용이 그만큼 늘어납니다.  
그런데 썸네일이 없어도 사용자는 사진을 볼 수 있습니다.  
**실패의 대가가 작은 작업**이므로, 재시도 비용을 들이지 않기로 했습니다.

---

## 4. 결과 및 트레이드오프

### 📌 감수한 것

- **중간 상태에서 멈춘 기록이 남습니다.**  
사용자가 업로드 도중 브라우저를 닫으면 `DRAFT`나 `PREPARING` 상태의 기록이 데이터베이스에 남습니다.  
목록에는 보이지 않지만 사라지지도 않습니다. 이 위험은 모니터링으로 메웁니다.  
업로드가 시작되면 30초 타이머가 걸리고, 그 안에 확정 요청이 없으면 운영 로그가 남습니다 ([로그와 수집 파이프라인](https://github.com/mindjuk/joka/wiki/%EC%95%8C%EB%A6%BC%EC%9D%B4-%EB%A7%8E%EC%9C%BC%EB%A9%B4-%EC%95%8C%EB%A6%BC%EC%9D%84-%EC%95%88-%EB%B3%B4%EA%B2%8C-%EB%90%9C%EB%8B%A4) 참고)  

- **실패 지점이 늘어납니다.**  
단계가 다섯이므로 실패할 수 있는 지점도 다섯입니다.  
각 단계가 어디서 멈췄는지 사용자에게 알려주기 위해 진행 단계를 별도로 추적해야 합니다.

- **썸네일이 없는 기간이 존재합니다.**  
방금 올린 사진은 목록에서 원본을 그대로 내려받아 표시하므로 데이터 사용량이 늘어납니다.  
추출이 끝나면 다음 조회부터 썸네일로 바뀝니다.

### 📌 얻은 것

- 잘못된 상태의 데이터가 만들어지는 경로가 구조적으로 막혔습니다.
- 클라이언트의 단계와 서버의 상태가 1:1로 대응해, 어느 쪽 코드를 봐도 흐름이 같습니다.
- 확정 응답이 썸네일 처리에 묶이지 않아 업로드 체감이 빠릅니다.

---

## 5. 미해결 사항

- **전이 검증이 아직 느슨합니다. (TODO)**  
  현재는 상태를 순서대로 나열한 배열에서 앞으로 가는지만 확인합니다.  
  어떤 상태에서 어떤 상태로 갈 수 있는지를 명시한 표는 없습니다.  
- **현재 상태와 동일한 값으로 오는 수정 요청**을 걸러내지 않습니다. (TODO) 
- **멈춘 기록을 정리하는 작업이 없습니다.**  
  운영 로그로 감지는 하지만, 자동으로 지우거나 되살리지 않습니다.
- **실패한 썸네일을 나중에 다시 만드는 절차가 없습니다.**   
  추출에 실패한 사진은 계속 원본으로 표시됩니다.

---

## 참고 코드

| 내용                               | 위치                                                                                                                                                                                      |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 상태 정의 · 전이 검증 · 술어       | [`packages/domain-media/src/domain/Media.ts`](https://github.com/mindjuk/joka/blob/develop/packages/domain-media/src/domain/Media.ts)                                                     |
| 클라이언트 5단계                   | [`apps/web/src/features/photo-upload/api/mutations.ts`](https://github.com/mindjuk/joka/blob/develop/apps/web/src/features/photo-upload/api/mutations.ts)                                 |
| 파일 정보 부착 (DRAFT → PREPARING) | [`apps/joka-api/src/application/use-case/command/CreateContentImpl.ts`](https://github.com/mindjuk/joka/blob/develop/apps/joka-api/src/application/use-case/command/CreateContentImpl.ts) |
| 확정 (PREPARING → COMPLETE)        | [`apps/joka-api/src/application/use-case/command/ConfirmMediaImpl.ts`](https://github.com/mindjuk/joka/blob/develop/apps/joka-api/src/application/use-case/command/ConfirmMediaImpl.ts)   |
| 썸네일 작업 발행                   | [`apps/joka-api/src/infrastructure/web/v1/media.controller.ts`](https://github.com/mindjuk/joka/blob/develop/apps/joka-api/src/infrastructure/web/v1/media.controller.ts)                 |
| 썸네일 작업 처리                   | [`apps/nail-artist/src/infrastructure/queue/thumbnail.consumer.ts`](https://github.com/mindjuk/joka/blob/develop/apps/nail-artist/src/infrastructure/queue/thumbnail.consumer.ts)         |
| 미완성 감시 타이머                 | [`apps/web/src/shared/lib/media-upload-logging/index.ts`](https://github.com/mindjuk/joka/blob/develop/apps/web/src/shared/lib/media-upload-logging/index.ts)                             |

---

_마지막 업데이트: 2026-07-27_