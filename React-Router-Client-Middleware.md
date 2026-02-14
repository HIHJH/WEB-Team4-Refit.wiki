# 정보만 긁어왔어요 수정 예정

전통적인 서버 미들웨어가 HTTP 요청을 가로채는 것과 유사하게, 클라이언트 미들웨어는 브라우저 내부의 내비게이션 과정을 가로챕니다. 페이지를 이동할 때마다 인증 체크, 로깅, 데이터 가공 등의 작업을 개별 페이지(loader)마다 작성하지 않고 한곳에서 처리할 수 있습니다.

결론부터 말씀드리면, loader는 그 페이지가 "필요로 하는 데이터"를 가져오는 역할이고, middleware는 그 페이지에 "들어가도 되는지 검사하거나 공통 작업을 처리"하는 역할입니다.

1. 실행 시점과 흐름의 차이 (가장 중요)
middleware는 loader를 감싸는 "외벽" 같은 존재입니다.

Middleware (clientMiddleware): loader가 실행되기 **전(Before)**과 후(After) 모두에 관여할 수 있습니다. 위 예제 코드의 await next()가 그 증거입니다.

Loader (clientLoader): 미들웨어가 "이제 데이터 가져와도 돼"라고 허락(next())했을 때 비로소 실행됩니다.

<html><head></head><body><h3 data-path-to-node="3" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Middleware vs Loader: 호출 횟수의 차이</h3>
구분 | Middleware (clientMiddleware) | Loader (clientLoader)
-- | -- | --
호출 빈도 | 매 내비게이션마다 호출됨 | 조건에 따라 호출됨 (기본은 1회)
특징 | /에 달면, 어디로 이동하든 "통로"처럼 항상 실행됩니다. | 이미 데이터를 가져왔다면, 페이지를 옮겨도 다시 호출되지 않을 수 있습니다.

<h3 data-path-to-node="5" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. <code data-path-to-node="5" data-index-in-node="3" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/</code> Loader가 모든 이동마다 호출되나요?</h3><p data-path-to-node="6" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="6" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">아니오, 기본적으로는 그렇지 않습니다.</b></p><p data-path-to-node="7" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">React Router v7(Remix 포함)에서 <code data-path-to-node="7" data-index-in-node="28" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/</code> (Root)의 <code data-path-to-node="7" data-index-in-node="38" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">loader</code>는 다음과 같은 상황에서만 실행됩니다:</p><ol start="1" data-path-to-node="8" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="8,0,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="8,0,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">처음 앱에 접속했을 때</b> (Initial Load)</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="8,1,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="8,1,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">데이터가 변했을 때</b> (Action이 실행된 후 자동으로 데이터 갱신이 필요할 때)</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="8,2,0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="8,2,0" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">명시적으로 재검증(Revalidate)을 요청했을 때</b></p></li></ol></body></html>


