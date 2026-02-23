# [PART 1] PDF.js 기반 하이라이트 기능 설계하기

Refit에서는 자기소개서 PDF 위에 하이라이트를 그리고, 선택한 텍스트를 추출해 QnaSet 카드에 연결하는 기능을 제공합니다.<br/>
<details>
<summary><strong>자기소개서 연결 페이지 뷰 확인하기</strong></summary>

<img width="1000px" height="auto" alt="스크린샷 2026-02-24 오전 6 40 10" src="https://github.com/user-attachments/assets/18a47322-c2c9-4322-a4f8-3c66b399c52c" />

</details>

Part 1에서는 PDF 하이라이팅 기능을 구현하면서 고민했던 라이브러리 선택 과정과 PDF.js가 제공하는 핵심 구조를 파악하고, 초반 구조를 설계했던 과정을 정리해보았습니다.
<br/>
구현 과정에서 겪은 문제와 UX 개선은 [[PART 2] PDF.js 기반 하이라이트 안정화하기 — 렌더링과 네트워크 이슈 해결](#링크)에서 이어집니다.

<br/>

## 1. 왜 PDF.js를 선택했을까?
### - 하이라이트에는 텍스트 추출이 필요합니다.
하이라이트 기능의 핵심 요구사항은 두 가지였습니다.
- 사용자가 PDF 위에서 텍스트를 **드래그로 선택**할 수 있어야 한다
- 선택한 텍스트를 **추출해서 QnaSet 카드에 연결**해야 한다

이를 위해서는 PDF 파일에서 텍스트를 추출하고, 추출한 텍스트의 위치를 화면에 매핑하는 기능이 필요했습니다.

### - PDF를 직접 파싱하는 건 현실적이지 않았습니다.
PDF 내부 구조를 조사해보니, PDF는 우리가 생각하는 "문서"와 꽤 달랐습니다. 이미지 한 장이 저장되어 있는 게 아니라, **"이 위치에 이 폰트로 이 글자를 찍어라"** 같은 **그래픽 명령(operator)의 집합**으로 구성되어 있습니다.

```
% PDF content stream 내부 예시
BT
  /F1 12 Tf                 % F1 폰트, 12pt
  100 700 Td                % (100, 700) 위치로 이동
  (Hello, World!) Tj        % 텍스트 출력
ET
```
이 명령들을 직접 파싱하고 해석하려면 PDF 스펙 전체를 다뤄야 하는데, 우리 서비스는 PDF 전용 서비스가 아니기 때문에 검증된 라이브러리를 사용하는 것이 맞다고 판단했습니다.

> 📎 <a href="https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf">PDF Reference — Adobe 공식 명세</a>

### - react-pdf-highlighter 대신 pdfjs-dist를 선택한 이유
하이라이트 전용 라이브러리(react-pdf-highlighter 등)도 검토했지만, 이런 라이브러리들도 내부적으로는 PDF.js를 기반으로 동작합니다.
핵심 기능인 텍스트 추출, Canvas 렌더링, TextLayer는 모두 PDF.js가 제공하는 API이기 때문에, 중간 추상화 레이어 없이 **pdfjs-dist 위에 직접 구현**하는 방향을 선택했습니다.

특히 우리 서비스에서는 하이라이트가 **QnaSet 카드와 연결**되는 구조라서, 하이라이트의 생성/삭제/상태 전환을 QnaSet 카드의 라이프사이클에 맞게 제어해야 했습니다. 이런 세부 흐름을 기존 라이브러리 위에서 구현하는 것보다, PDF.js의 핵심 API만 가져와서 우리 상태 관리에 직접 연결하는 게 더 자연스럽다고 판단했습니다.

> 📎 <a href="https://github.com/nicolo-ribaudo/pdfjs-dist">PDF.js GitHub</a> | <a href="https://github.com/agentcooper/react-pdf-highlighter">react-pdf-highlighter</a>

<br/><br/>

## 2. PDF.js의 동작 원리에서 알게 된 것들
PDF.js를 사용하기 전에, 이 라이브러리가 PDF를 어떻게 읽고 화면에 그리는지를 정리해봤습니다. 이 과정에서 알게 된 개념들이 이후 하이라이트 설계에 직접적으로 도움이 됐습니다.

## Web Worker: 무거운 파싱이 UI를 멈추지 않는 이유
PDF.js를 사용하면서 가장 인상적이었던 부분은, 내부적으로 **Web Worker를 활용해서 무거운 작업을 별도 스레드로 분리한다**는 점이었습니다.

이 구조를 이해하려면, 먼저 JavaScript가 기본적으로 싱글 스레드라는 사실을 다시 짚고 넘어갈 필요가 있습니다.

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/84918dba-d31b-4a0c-8478-0ac3e6ffc4e6" />

```
JavaScript 엔진은 하나의 Call Stack을 가지고 있고, 이 스택에서는 한 번에 하나의 작업만 실행할 수 있다.
- 함수가 호출되면 스택에 쌓이고, 실행이 끝나야 다음 작업이 실행된다.
- 비동기 API(fetch, setTimeout 등)는 브라우저의 Web API 영역에서 처리되고, 작업이 끝나면 콜백이 Task Queue에 들어간다.
- Call Stack이 비어 있을 때만 이벤트 루프가 이 콜백을 실행한다.
```

핵심은 단순합니다. Call Stack이 무거운 작업으로 오래 점유되면, 사용자 이벤트도 실행되지 못하고 화면이 멈춥니다.

PDF 파싱은 수많은 객체를 해석하고 스트림을 디코딩하는 CPU 집약적 작업입니다. 이 작업이 메인 스레드에서 실행된다면, 하이라이트 드래그 같은 사용자 인터랙션은 즉시 멈추게 됩니다.

이 지점에서 Web Worker의 필요성이 자연스럽게 등장합니다.

### - Web Worker: 메인 스레드 밖에서 코드를 실행하는 방법
Web Worker는 이 문제를 근본적으로 해결합니다. **메인 스레드와 완전히 별개의 스레드**에서 JavaScript를 실행할 수 있게 해줍니다.
단, 두 스레드는 메모리를 공유하지 않습니다. DOM에도 접근할 수 없습니다. 유일한 통신 수단은 **`postMessage` 를 통한 메시지 패싱**입니다.

```mermaid
sequenceDiagram
    autonumber
    participant M as Main Thread
    participant W as Worker Thread

    M->>W: postMessage({ type: "파싱해줘" })
    Note right of W: - 별도 스레드에서 실행<br/>- DOM 접근 불가<br/>- 메모리 공유 안 됨

    Note left of M: 메인은 UI 처리 계속 (이벤트/렌더링 가능)

    W-->>M: postMessage({ type: "결과야" })
```

**메인 스레드는 Worker에게 작업을 던지고 바로 다음 일을 합니다.** Worker가 작업을 끝내면 메시지로 결과를 보내오고, 메인 스레드는 그때 결과를 받아서 처리합니다.

> 📎 <a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API">MDN — Web Workers API</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop">MDN — Event Loop</a></p>

<br/>

## PDF.js에서 Worker가 구체적으로 하는 일

PDF.js는 이 Worker 구조를 적극적으로 활용합니다.

| API 호출 (메인 스레드) | Worker가 하는 일 |
|----------------------|-----------------|
| `getDocument(url)` | PDF 바이너리 다운로드 후 파싱, Cross-Reference Table 구성, 객체 테이블 생성 |
| `pdf.getPage(n)` | 해당 페이지의 content stream 해석, 리소스(폰트/이미지) 참조 해결 |
| `page.getTextContent()` | 텍스트 아이템 추출 — 각 글자/단어의 내용, 위치(transform), 크기 |
| `page.render()` | 그래픽 명령을 해석하여 오퍼레이터 리스트 생성 → 메인으로 전달 → 메인에서 Canvas API 호출 |

**우리가 메인 스레드에서 이 API들을 호출하면, 실제 무거운 작업은 Worker에서 실행됩니다.** 메인 스레드는 결과를 기다리는 동안 자유롭게 UI 이벤트를 처리할 수 있습니다.

### - Promise 래핑: 개발자가 Worker 통신을 의식하지 않아도 되는 이유

그런데 우리가 작성하는 코드에는 `postMessage`가 보이지 않습니다. 그냥 `await`하면 됩니다.

```typescript
const doc = await pdfjsLib.getDocument({ url: pdfUrl }).promise
const page = await doc.getPage(1)
const textContent = await page.getTextContent()
```

이것이 가능한 이유는, PDF.js가 내부적으로 **메시지 프로토콜을 Promise로 래핑**하기 때문입니다. 실제 내부 흐름은 이렇습니다:

```mermaid
sequenceDiagram
    autonumber
    participant UI as Main Thread
    participant W as PDF Worker

    UI->>UI: getDocument() 호출
    UI->>UI: 내부에서 id = 1 생성
    UI->>W: postMessage({ id:1, type:"GetDocRequest", data:{ url:"..." } })
    UI->>UI: id=1에 대한 Promise 생성 후 보관

    Note right of W: - PDF 파싱 시작<br/>- Cross-Reference Table 구성<br/>- 객체 테이블 생성

    W-->>UI: postMessage({ id:1, type:"GetDocResponse", data:{ numPages:5 } })

    UI->>UI: id=1 Promise resolve
    UI->>UI: await 해제 → doc 객체 반환
```

메인 스레드는 요청마다 고유 id를 부여하고, 해당 id에 대한 Promise를 보관합니다. Worker에서 같은 id로 응답이 오면 그 Promise를 resolve합니다.
**`getPage()`, `getTextContent()` 등 모든 API가 동일한 패턴**으로 동작합니다.

### - Worker 등록

Worker를 사용하려면 스크립트 경로를 명시적으로 지정해야 합니다:

```typescript
pdfjsLib.GlobalWorkerOptions.workerSrc = new URL(
  'pdfjs-dist/build/pdf.worker.min.mjs',
  import.meta.url
).toString()
```

이 설정이 없으면 PDF.js는 워커 없이 메인 스레드에서 모든 작업을 처리합니다. 작은 PDF에서는 차이를 못 느끼지만, 페이지 수가 늘어나면 UI 버벅임이 바로 체감됩니다.

<br/>

## Canvas + TextLayer: "보이는 것"과 "상호작용하는 것"의 분리

PDF.js의 렌더링에서 가장 중요한 개념은 **Canvas와 TextLayer의 이중 구조**입니다.

```
getDocument → getPage → getViewport → render(Canvas) → TextLayer
```

### - Canvas에 그려진 텍스트는 선택할 수 없습니다

PDF.js는 PDF 페이지를 **Canvas에 픽셀로 렌더링**합니다. 텍스트도 픽셀로 그려지기 때문에, 브라우저 입장에서는 이미지의 일부입니다. 마우스로 드래그해도 텍스트가 선택되지 않습니다.

### - TextLayer: Canvas 위에 쌓는 투명한 텍스트

`page.getTextContent()`로 텍스트 아이템(내용, 위치, 크기)을 추출하면, TextLayer가 **투명한 HTML `<span>` 엘리먼트들을 Canvas 위 정확한 위치에 배치**합니다.

```typescript
const textContent = await page.getTextContent()

const textLayerInstance = new TextLayer({
  container: textLayerRef.current,
  textContentSource: textContent,
  viewport: displayViewport,
})
await textLayerInstance.render()
```

**보이는 것은 Canvas, 상호작용하는 것은 TextLayer.** 이 이중 구조는 PDF를 웹에서 렌더링할 때 가장 일반적으로 사용되는 패턴입니다. [PDF.js 공식 예제](https://mozilla.github.io/pdf.js/examples/)에서도 이 방식을 채택하고 있고, react-pdf 등 상위 라이브러리들도 동일한 구조를 사용합니다.

> 📎 [PDF.js 공식 예제](https://mozilla.github.io/pdf.js/examples/)

### - 페이지 단위 로딩

PDF.js는 **페이지 단위로 데이터를 가져옵니다.** 수십 페이지짜리 PDF라도 전체를 한 번에 파싱하지 않고, `getPage(n)`으로 요청한 페이지만 Worker에서 처리합니다. 우리 앱은 한 페이지씩 넘기는 UI라서 이 구조가 매우 효율적이었습니다.

<br/>

## Viewport

하이라이트 좌표가 줌할 때 어긋나는 문제를 겪으면서, PDF 좌표계와 브라우저 좌표계가 완전히 다르다는 것을 알게 됐습니다.

```
PDF 좌표계(좌하단 원점, Y축 위로) vs 브라우저 좌표계(좌상단 원점, Y축 아래로)
```

<img width="451" height="478" alt="image" src="https://github.com/user-attachments/assets/baa8f5e2-b5e7-40db-9570-e83a12dfad56" />


- **PDF**: 좌하단 원점, PDF 포인트(1/72 inch) 단위
- **브라우저**: 좌상단 원점, CSS 픽셀 단위

`page.getViewport({ scale })`은 현재 스케일에서 **PDF 좌표 ↔ 화면 좌표를 변환하는 행렬**을 담고 있는 viewport 객체를 반환합니다. 

<br/><br/>

## 3. 설계: 레이어 구조, 상태, 좌표 저장

### - 3층 레이어 구조

PDF.js의 Canvas + TextLayer 위에 **HighlightLayer를 추가**하여 3층 구조를 설계했습니다.

```
[page-container]              ← position: relative
  ├── <canvas>                ← PDF 픽셀 렌더링
  ├── <div class="textLayer"> ← 투명 HTML spans (텍스트 선택)
  └── <div class="highlightLayer"> ← 하이라이트 rect (saved + pending)
```

각 레이어의 역할이 명확히 분리되어 있어서, 하이라이트 로직을 수정할 때 Canvas나 TextLayer를 건드릴 필요가 없습니다.

<br/>

### - 하이라이트가 QnaSet 카드와 연결되는 흐름

우리 서비스에서 하이라이트는 독립적으로 존재하지 않습니다. **특정 QnaSet 카드에 종속**됩니다.

```
전체 사용자 흐름
- 1. 카드 버튼 클릭
- 2. 텍스트 드래그
- 3. 실시간 미리보기
- 4. 저장
- 5. 하이라이트 표시
```

이 흐름에서 중요한 것은, 하이라이트가 "칠하고 끝"이 아니라 **QnaSet 카드의 라이프사이클과 연동**된다는 점입니다. QnaSet이 삭제되면 관련 하이라이트도 사라져야 하고, 하이라이트를 클릭하면 해당 QnaSet으로 이동해야 합니다.

<br/>

### - pending과 saved: 상태 분리하기

이 흐름에서 핵심적인 설계 결정은 **하이라이트 상태를 pending과 saved로 분리**한 것입니다.

```tsx
export function HighlightLayer({ savedRects, pendingRects, onSavedRectClick }: HighlightLayerProps) {
  return (
    <>
      {savedRects.map((rect) => (
        <HighlightRectDiv
          key={`saved-${rect.qnaSetId}-${rect.rectIndex}`}
          rect={rect}
          variant="saved"
          onClick={onSavedRectClick ? () => onSavedRectClick(rect.qnaSetId) : undefined}
        />
      ))}
      {pendingRects.map((rect, i) => (
        <HighlightRectDiv key={`pending-${i}`} rect={rect} variant="pending" />
      ))}
    </>
  )
}
```

왜 분리가 필요했는지를 UX 관점에서 보면:

**pending (선택 중, 미저장):**
- 사용자가 텍스트를 드래그하면 **즉시 시각적 피드백**이 필요합니다. "내가 지금 어디를 선택했는지" 바로 보여야 합니다.
- saved와 **다른 색상**으로 표시하여 "아직 저장 전"이라는 상태가 시각적으로 명확합니다.
- 이 상태에서 **취소**가 가능합니다. 잘못 선택했으면 저장하지 않고 다시 할 수 있습니다.

**saved (저장 완료):**
- 서버에 저장이 완료된 하이라이트입니다.
- **클릭하면 연결된 QnaSet 카드로 스크롤 이동**합니다. 각 rect에 `qnaSetId`가 연결되어 있습니다.
- 줌이나 페이지를 다시 열어도 **정확히 같은 위치에 복원**되어야 합니다.

이 두 상태는 시각적 스타일, 인터랙션, 라이프사이클이 모두 다르기 때문에 데이터 구조 단계에서 `savedRects`와 `pendingRects`로 분리했습니다.

<br/>

### - 텍스트 선택 → 실시간 미리보기

사용자가 PDF 위에서 텍스트를 드래그하면, QnaSet 카드에 **선택 텍스트가 실시간으로 표시**됩니다:

1. TextLayer 위에서 드래그 → Selection API 동작
2. `mouseup`에서 `window.getSelection()`으로 선택 범위 획득
3. `range.getClientRects()`로 좌표 → **pending rect 즉시 렌더링**
4. `range.toString()`으로 텍스트 추출 → **QnaSet 카드에 미리보기**
5. 저장 버튼 클릭 → pending → saved 전환, 서버 저장

<br/>

### - 좌표 저장: 비율 기반 정규화를 선택한 이유

하이라이트의 **저장과 복원**에서 가장 중요한 설계 결정은 좌표를 어떻게 저장하느냐입니다.

#### 문제: 픽셀로 저장하면 줌할 때 깨집니다

줌 100%에서 `left: 150px`으로 저장한 하이라이트를 줌 200%에서 불러오면, 페이지는 두 배 커졌는데 하이라이트는 150px에 그대로 찍혀서 완전히 어긋납니다.

#### 비율 기반을 선택한 이유

우리 서비스의 요구사항은 **같은 웹 뷰어 안에서 저장/복원**입니다. 다른 뷰어 호환이나 인쇄 정확도는 현재 필요하지 않았습니다.

그리고 비율 방식은 **Selection API의 `getClientRects()`를 바로 활용할 수 있어서 PDF 좌표계 역변환이 거의 불필요**하다는 점이 가장 크게 작용했습니다.

**[저장 시] 컨테이너 기준 비율(0~1):**

```typescript
const rects: HighlightRect[] = Array.from(clientRects).map((rect) => ({
  x: (rect.x - containerRect.x) / containerRect.width,
  y: (rect.y - containerRect.y) / containerRect.height,
  width: rect.width / containerRect.width,
  height: rect.height / containerRect.height,
  pageNumber,
}))
```

**[렌더 시] CSS %:**

```tsx
<div style={{
  position: 'absolute',
  left: `${rect.x * 100}%`,
  top: `${rect.y * 100}%`,
  width: `${rect.width * 100}%`,
  height: `${rect.height * 100}%`,
}} />
```

<br/>

### - 줌 변경 시 흐름

```
zoom 변경 → 컨테이너 리사이즈 → 하이라이트(%) 자동 추정
```

1. 줌 변경 → `scale = baseScale * zoom`
2. 새 viewport로 Canvas/TextLayer/컨테이너 크기 재설정
3. 하이라이트는 `ratio * 100%` → 재계산 없이 자동 추정

<br/>

## 마무리

이렇게 PDF 하이라이팅 기능을 구현하면서 고민했던 라이브러리 선택 과정과 PDF.js 동작 원리를 파악하고, 초반 구조를 설계했던 과정을 정리해보았습니다.
Part 2에서는 이 설계를 바탕으로 구현하면서 겪은 문제들 — **레티나 화질 개선, Canvas 렌더링 안정화, 다운로드 최적화** — 을 다룹니다.

<br/>

> 📎 **참고 자료**
> - [PDF Reference — Adobe](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf)
> - [PDF.js GitHub](https://github.com/nicolo-ribaudo/pdfjs-dist) | [공식 예제](https://mozilla.github.io/pdf.js/examples/)
> - [MDN — Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) | [Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)