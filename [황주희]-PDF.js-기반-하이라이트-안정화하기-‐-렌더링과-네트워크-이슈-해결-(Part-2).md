Refit에서는 자기소개서 PDF 위에 하이라이트를 그리고, 선택한 텍스트를 추출해 QnaSet 카드에 연결하는 기능을 제공합니다.<br/>
<details>
<summary><strong>자기소개서 연결 페이지 뷰 확인하기</strong></summary>

<img width="1000px" height="auto" alt="스크린샷 2026-02-24 오전 6 40 10" src="https://github.com/user-attachments/assets/18a47322-c2c9-4322-a4f8-3c66b399c52c" />

</details>

Part 2에서는 PDF 하이라이팅 기능을 구현하면서 겪은 문제들 (**레티나 화질 개선, Canvas 렌더링 안정화, 다운로드 최적화**) 을 정리해보았습니다.
<br/>
PDF.js 동작 원리와 구조 설계는 [[PART 1] PDF.js 기반 하이라이트 기능 설계하기](https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/wiki/%5B%ED%99%A9%EC%A3%BC%ED%9D%AC%5D-PDF.js-%EA%B8%B0%EB%B0%98-%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8A%B8-%EA%B8%B0%EB%8A%A5-%EC%84%A4%EA%B3%84%ED%95%98%EA%B8%B0-%28Part-1%29#%EB%A7%81%ED%81%AC)를 참고해주세요.


# 