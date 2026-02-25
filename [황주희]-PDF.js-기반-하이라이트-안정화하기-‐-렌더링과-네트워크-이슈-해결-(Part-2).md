<br/>
Refit에서는 자기소개서 PDF 위에 하이라이트를 그리고, 선택한 텍스트를 추출해 QnaSet 카드에 연결하는 기능을 제공합니다.<br/>
<details>
<summary><strong>자기소개서 연결 페이지 뷰 확인하기</strong></summary>

<img width="1000px" height="auto" alt="스크린샷 2026-02-24 오전 6 40 10" src="https://github.com/user-attachments/assets/18a47322-c2c9-4322-a4f8-3c66b399c52c" />

</details>

Part 2에서는 PDF 하이라이팅 기능을 구현하면서 겪은 문제들(**Retina Display 화질 개선, Canvas 렌더링 안정화, 다운로드 최적화**)을 바탕으로 어떻게 UX를 개선했는지 정리해보았습니다.
<br/>
PDF.js 동작 원리와 구조 설계는 [[PART 1] PDF.js 기반 하이라이트 기능 설계하기](https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/wiki/%5B%ED%99%A9%EC%A3%BC%ED%9D%AC%5D-PDF.js-%EA%B8%B0%EB%B0%98-%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8A%B8-%EA%B8%B0%EB%8A%A5-%EC%84%A4%EA%B3%84%ED%95%98%EA%B8%B0-%28Part-1%29#%EB%A7%81%ED%81%AC)를 참고해주세요.

<br/>

## 1. 고해상도 환경에서 PDF Canvas 영역 화질 개선하기 (Retina Display)

|BEFORE|AFTER|
|------|-----|
| <img width="500" height="auto" alt="before" src="https://github.com/user-attachments/assets/3d623bd4-6a5b-4f94-a3ae-376c7ae50d20" /> | <img width="500" height="auto" alt="after" src="https://github.com/user-attachments/assets/05cf8863-aaf5-4eae-8a55-af57c0965f1f" /> |

#### 문제
: PDF를 Canvas에 렌더링했는데, 맥북에서 텍스트가 흐릿하게 보였습니다.
 PDF 텍스트가 흐릿하면, 사용자가 텍스트를 정확히 읽고 하이라이트해야 하는 핵심 흐름에 직접적인 영향을 줍니다.

#### 원인 추적하기 - Canvas에는 "크기"가 두 개 있었습니다
처음에는 PDF.js 설정 문제인 줄 알고 여러 옵션을 바꿔봤는데 해결되지 않았습니다. 원인을 추적하면서 Canvas에 **두 가지 독립적인 크기**가 있다는 것을 알게 됐습니다.
 - Drawing Buffer (`canvas.width/height`): Canvas가 실제로 그릴 수 있는 **픽셀의 개수**. 도화지의 해상도
 - Display Size (`canvas.style.width/height`): CSS 상에서 화면에 보이는 크기

그리고 **기기 픽셀 비율 DPR(Device Pixel Ratio)** 이라는 개념도 이때 제대로 이해하게 됐습니다.
<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/efec6c8f-c22b-4e69-ad53-8221a05f1fb5" />

DPR=2인 Retina Display에서 CSS 1px은 물리적 **2×2 = 4 물리 픽셀**에 해당합니다.
> Retina Display: Apple에서 일정 수준 이상의 고밀도 디스플레이를 지칭하는 용어, 맥북(2015년 이후), 맥북 에어(2018년 이후), 맥북 프로(2012년 이후) 해당

Drawing Buffer를 CSS 크기와 동일하게 잡으면, 600개의 렌더 픽셀이 1200개의 물리 픽셀에 **늘어나서** 그려집니다. 1개의 픽셀 정보를 4개의 물리 픽셀이 나눠 표시하니까 흐릿해지는 것이었습니다.

> 📎 <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio">MDN — devicePixelRatio</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas#scaling_for_high_resolution_displays">MDN — Canvas 고해상도 렌더링</a>

#### 해결: **Drawing Buffer를 DPR배로 키우기**
Drawing Buffer를 DPR배로 키워서 **물리 픽셀과 1:1 매핑**시키고, Display Size는 CSS 기준으로 유지하였습니다.

```
      const devicePixelRatio = window.devicePixelRatio || 1
      const defaultViewport = page.getViewport({ scale: 1 })
      const baseScale = Math.min(
        containerSize.height / defaultViewport.height,
        containerSize.width / defaultViewport.width,
      )
      const scale = baseScale * zoom
      // 렌더용: 물리 픽셀 수만큼
      const renderViewport = page.getViewport({ scale: scale * devicePixelRatio })
      // 표시용: CSS 논리 픽셀 기준
      const displayViewport = page.getViewport({ scale })

      // Drawing Buffer: 물리 해상도에 맞춤
      canvasRef.current.width = renderViewport.width
      canvasRef.current.height = renderViewport.height
      // Display Size: CSS 크기 유지
      canvasRef.current.style.width = `${displayViewport.width}px`
      canvasRef.current.style.height = `${displayViewport.height}px`

      if (pdfContentRef.current) {
        pdfContentRef.current.style.width = `${displayViewport.width}px`
        pdfContentRef.current.style.height = `${displayViewport.height}px`
      }

      renderTask = page.render({ canvas: canvasRef.current, viewport: renderViewport })
      await renderTask.promise
```

다시 결과 BEFORE vs AFTER 이미지를 보면,

브라우저가 큰 버퍼를 작은 CSS 영역에 축소해서 그리기 때문에, 물리 픽셀 하나하나에 정확한 데이터가 들어가서 Retina 에서도 선명해집니다.

#### 같이 주의해야 했던 점 - TextLayer viewport

DPR 문제를 해결하면서 한 가지 더 실수한 부분이 있었습니다. Canvas에 `renderViewport`를 쓰니까 TextLayer에도 같은 viewport를 넣었더니, **텍스트 선택 위치가 Canvas와 어긋났습니다.**

원인은 명확했습니다. TextLayer의 `<span>` 엘리먼트는 **CSS `position: absolute`** 로 위치가 잡힙니다. CSS 세계에서는 DPR을 따로 신경 쓰지 않으니까, DPR이 곱해진 viewport를 전달하면 TextLayer가 Canvas보다 DPR배 크게 배치됩니다.</p>
```
      // Canvas: renderViewport (DPR 적용)
      renderTask = page.render({ canvas: canvasRef.current, viewport: renderViewport })
      await renderTask.promise

      // TextLayer: displayViewport (CSS 기준) - renderViewport (X)
      textLayerInstance = new TextLayer({
        container: textLayerRef.current,
        textContentSource: textContent,
        viewport: displayViewport,
      })
      await textLayerInstance.render()
```

이 문제를 해결하면서 **"렌더링 해상도와 레이아웃 좌표는 분리해서 관리해야 한다"** 는 원칙을 배웠습니다.
Canvas는 물리 픽셀 기준, TextLayer와 HighlightLayer는 CSS 기준 — 이 분리가 3층 레이어 구조에서 일관되게 유지되어야 합니다.

#### 결과
레티나 환경에서도 이력서 텍스트가 원본 PDF만큼 선명하게 보이고, TextLayer와 Canvas가 정확히 일치하여 텍스트 선택이 올바른 위치에서 동작합니다.

<br/>

## 2. 빠른 줌/페이지 전환에도 안정적으로 렌더링하기: Render Task 관리

#### 문제
사용자가 줌을 빠르게 변경하거나 페이지를 연속으로 넘기면, Canvas에 이전 페이지의 잔상이 남거나 렌더링이 깨졌습니다.
면접 기록 연결 중에 자기소개서 페이지를 빠르게 훑어보는 건 자연스러운 행동입니다. 이때 Canvas가 깨지면 사용 경험이 크게 나빠집니다.

#### 원인: 두 개의 render가 같은 Canvas에 동시에 그리고 있었습니다.
- `page.render()`는 비동기 작업입니다.
Canvas에 그리는 데 시간이 걸리는데, 이전 렌더링이 끝나기 전에 줌이 바뀌면 **두 개의 render task가 같은 Canvas의 2D context에 동시에 접근**합니다.

PDF.js의 render는 Canvas context를 점유하면서 점진적으로 그리기 때문에, 두 task가 번갈아 접근하면 예측 불가능한 결과가 나옵니다.

#### 개선: useEffect cleanup으로 이전 render를 반드시 취소
React의 `useEffect` cleanup을 활용하여, 의존성이 변경되면 **진행 중인 render task를 취소하고 새로 시작**하도록 했습니다.
```
useEffect(() => {
  if (!canvasRef.current || !page) return

  let renderTask: RenderTask | null = null

  const renderPage = async () => {
    // Canvas 크기 설정
    canvasRef.current!.width = renderViewport.width
    canvasRef.current!.height = renderViewport.height
    canvasRef.current!.style.width = `${displayViewport.width}px`
    canvasRef.current!.style.height = `${displayViewport.height}px`

    // 렌더 실행
    renderTask = page.render({
      canvasContext: canvasRef.current!.getContext('2d')!,
      viewport: renderViewport,
    })
    await renderTask.promise
  }

  renderPage()

  return () => {
    renderTask?.cancel()  // 줌/페이지 변경 시 이전 render 취소
  }
}, [page, renderViewport])
```
의존성(`page`, `renderViewport`)이 변경되면 cleanup이 **먼저** 실행되어 진행 중인 render task를 `cancel()`합니다. 그 다음 새 effect에서 새 렌더링이 시작됩니다.

#### 이 패턴은 fetch AbortController 이용
<p>이 이전 비동기 작업을 정리하고 새 작업을 시작하는 패턴은 PDF.js에 한정된 것이 아닙니다. React에서 비동기를 다룰 때 반복적으로 등장하는 범용 패턴입니다</p>

- `fetch` 요청 취소 → `AbortController`
- 타이머 정리 → `clearTimeout`
- 이벤트 리스너 해제 → `removeEventListener`
- Canvas render 취소 → `renderTask.cancel()`

#### 결과
줌이나 페이지를 아무리 빠르게 전환해도 Canvas가 깨지지 않습니다. 사용자가 이력서를 빠르게 넘겨보면서 원하는 부분을 찾는 흐름이 안정적으로 동작합니다.

<br/>

## 3. 같은 PDF를 매번 다시 다운로드하지 않도록 하기 — Blob Object URL 캐싱

PDF 파일이 서버의 private 스토리지에 있어서, 접근할 때마다 **presigned URL**(일정 시간만 유효한 서명된 다운로드 URL)을 발급받아야 합니다.
> [서버 presigned URL 로직](https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/wiki/%5B%EC%86%A1%EC%98%81%EB%B2%94%5D-S3-Presigned%E2%80%90URL-%EB%AC%B4%ED%95%9C-%EC%97%85%EB%A1%9C%EB%93%9C-%EB%AC%B8%EC%A0%9C)
 
#### 문제
문제는 사용자가 QnA 작성 페이지와 PDF 뷰어를 오갈 때 발생합니다. 페이지를 떠났다가 돌아올 때마다 **같은 파일을 매번 처음부터 다시 다운로드** 합니다.
```
presigned URL 요청 → 발급 → PDF 다운로드(⏳느림⏳) → PDF.js 파싱 → 렌더링
```

면접 회고 중에 PDF를 열 때마다 로딩을 기다려야 한다면, 회고 작성과 이력서 확인을 오가는 핵심 흐름이 끊깁니다.

[이미지: 캐싱 없이 매번 전체 반복 vs 캐싱 후 즉시 렌더링 시퀀스 다이어그램]

## PDF.js 내부 캐싱은 어디까지인가?
먼저 확인한 것은 PDF.js가 내부적으로 뭘 캐싱하고 있는지였습니다.

- **캐싱하는 것**: `getDocument`로 로딩한 문서의 **파싱된 페이지 데이터**. `PDFDocumentProxy`가 살아있는 동안 같은 페이지를 `getPage()`하면 재파싱하지 않습니다. 우리 앱처럼 한 페이지씩 보여주는 구조에서, 이미 본 페이지로 돌아갈 때 빠르게 로딩되는 것도 이 캐싱 덕분입니다.
- **캐싱하지 않는 것**: **PDF 파일 바이너리 자체**. 페이지를 떠나면 `PDFDocumentProxy`가 사라지고, 돌아왔을 때 파일을 다시 받아야 합니다.

PDF.js가 파싱 결과를 아무리 잘 캐싱해도, **"파일을 다시 받아오는 시간"** 자체는 줄여주지 못합니다. 그래서 캐싱을 시도하였습니다.

#### 개선: presigned URL 수명과 데이터 수명을 분리
- 핵심 아이디어는 **presigned URL은 만료되더라도, 한 번 받은 PDF 바이너리를 Blob으로 브라우저 메모리에 보관**하는 것이었습니다.

Presigned URL은 서버에서 짧은 유효기간(5분)으로 발급됩니다. 하지만 그 URL로 한 번 다운로드한 바이너리는 Blob 형태로 브라우저 메모리에 존재합니다. `URL.createObjectURL(blob)`으로 만든 Object URL은 presigned URL 만료와 무관하게, **탭이 살아있는 동안 유효**합니다.
```
void fetch(downloadInfo.downloadUrl)
  .then((res) => {
    if (!res.ok) throw new Error(`PDF download failed: ${res.status}`)
    return res.blob()
  })
  .then((blob) => {
    if (cancelled) return
    // Blob → Object URL 생성 후 React Query 캐시에 저장
    const blobUrl = URL.createObjectURL(blob)
    queryClient.setQueryData(pdfObjectUrlQueryKey, blobUrl)
  })
  .catch(() => {
    if (cancelled) return
    // 실패 시 캐시 정리 — 같은 presigned URL로 무한 재시도 방지
    clearPdfObjectUrlCache(queryClient, interviewId)
  })
  .finally(() => {
    if (!cancelled) isFetchingPdfBlobRef.current = false
  })
```

[이미지: Presigned URL(유효기간 5분) → fetch → Blob → Object URL → React Query 캐시 흐름도. URL은 만료돼도 데이터는 남아있다]

```
[첫 번째 접근]
presigned URL 발급 → PDF 다운로드(느림⏳) → Blob → Object URL → 캐시 저장

[두 번째 접근]
캐시에서 Object URL 조회 → PDF.js에 전달 → 즉시 렌더링 ⚡
```

캐시 키는 `interviewId` 기반이며, 같은 면접의 PDF는 한 번만 다운로드하고 이후 캐시를 재사용합니다.

#### 알게 된 것: Object URL은 GC 대상이 아닙니다.
- `URL.createObjectURL()`로 생성한 **Object URL은 명시적으로 `URL.revokeObjectURL()`을 호출하기 전까지 Blob에 대한 참조를 유지**하며, 가비지 컬렉션 대상이 아닙니다. 즉, revoke하지 않으면 PDF Blob 데이터가 브라우저 메모리에 계속 남아있습니다.
- 캐시 무효화 시점이나 컴포넌트 최종 언마운트 시점에 `revokeObjectURL()`을 호출해야 합니다.
- React Query 캐시의 라이프사이클에 연동하여, 캐시 항목이 제거될 때 자동으로 revoke하는 구조를 만들었습니다.

> 📎 <a href="https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static">MDN — URL.createObjectURL()</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/API/URL/revokeObjectURL_static">MDN — URL.revokeObjectURL()</a></p>

#### 결과
같은 PDF에 대해 네트워크 다운로드는 **최초 1회만** 발생합니다. 이후에는 캐시된 Object URL로 즉시 렌더링되어, 회고 작성과 PDF 열람을 오가는 흐름이 매끄러워졌습니다.

## 4. PDF 업로드가 오래 걸리는 상태에서도 사용자가 통제할 수 있도록 하기 — Abort 기능

#### 문제
용량이 큰 PDF를 업로드하면 다운로드에 시간이 오래 걸립니다. 이때 사용자가 "잘못된 파일을 올렸다"거나 "너무 오래 걸린다"고 느껴도, **다운로드를 중간에 취소할 방법이 없었습니다.**
로딩 스피너가 끝나기를 그냥 기다릴 수밖에 없는 상황이었습니다. 이건 기술적인 문제라기보다 UX 문제였습니다.
사용자에게 "지금 진행 중인 작업을 내가 통제할 수 있다"는 느낌을 주는 것이 중요했습니다.

#### 개선: AbortController로 다운로드 취소 기능 제공
`fetch` API는 `AbortController`를 통해 **진행 중인 네트워크 요청을 중단**할 수 있습니다. 이를 활용해서 사용자가 PDF 업로드를 언제든 취소할 수 있도록 했습니다.

```
const abortControllerRef = useRef<AbortController | null>(null)

const startDownload = () => {
  // 새 AbortController 생성
  abortControllerRef.current = new AbortController()

  fetch(downloadUrl, { signal: abortControllerRef.current.signal })
    .then((res) => {
      if (!res.ok) throw new Error(`Download failed: ${res.status}`)
      return res.blob()
    })
    .then((blob) => {
      const blobUrl = URL.createObjectURL(blob)
      queryClient.setQueryData(pdfObjectUrlQueryKey, blobUrl)
    })
    .catch((err) => {
      if (err.name === 'AbortError') {
        // 사용자가 의도적으로 취소 — 에러 표시 안 함
        return
      }
      // 실제 네트워크 에러만 처리
      handleError(err)
    })
}

const cancelDownload = () => {
  abortControllerRef.current?.abort()
}
```


#### AbortError를 분기 처리한 이유
`abort()`를 호출하면 fetch의 Promise가 `AbortError`로 reject됩니다. 이걸 일반 네트워크 에러와 동일하게 처리하면, 사용자가 의도적으로 취소했는데 에러 메시지가 뜹니다.

`err.name === 'AbortError'`로 분기해서, **의도적 취소는 조용히 처리하고 실제 네트워크 에러만 사용자에게 보여주도록** 했습니다.

> 📎 <a href="https://developer.mozilla.org/en-US/docs/Web/API/AbortController">MDN — AbortController</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal">MDN — AbortSignal</a>

#### 결과
대용량 PDF에서도 사용자가 언제든 다운로드를 중단하고 다른 파일을 시도할 수 있게 됐습니다. 잘못된 파일을 올렸을 때 다운로드가 끝날 때까지 기다리지 않고 바로 다시 올릴 수 있어서, 전체 흐름이 빨라졌습니다.

<br/>

## 마무리

Part 2에서 다룬 각 문제는 기술적으로는 서로 다른 영역이지만, 접근 관점은 동일했습니다. "사용자가 면접 복기에 집중할 수 있도록, 기술적인 불편함을 없앤다."
이번 작업들의 에러 디버깅은 쉽지 않았지만, 사용성이 개선되어 뿌듯한 경험이었습니다.

> 📎 **참고 자료**
- <a href="https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio">MDN — devicePixelRatio</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas">Canvas 고해상도 렌더링</a>
- <a href="https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static">MDN — URL.createObjectURL()</a> | <a href="https://developer.mozilla.org/en-US/docs/Web/API/URL/revokeObjectURL_static">URL.revokeObjectURL()</a>
- <a href="https://developer.mozilla.org/en-US/docs/Web/API/AbortController">MDN — AbortController</a>