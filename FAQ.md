# FAQ

## 개요
FAQ 컴포넌트는 자주 묻는 질문을 "자주 묻는 질문", "기술지원" 등의 카테고리로 필터링하여 보여주며, 각 질문을 클릭하여 답변을 펼치거나 접을 수 있습니다.

## 주요 기능
- 카테고리 필터링: CategoryFilter 컴포넌트를 사용해 카테고리별로 질문을 필터링할 수 있습니다.
- 토글 가능한 QnA 카드: 질문을 클릭하면 해당 답변을 표시하거나 숨길 수 있습니다.
- 커스텀 텍스트 스타일링: 답변의 접두어 "A." 부분은 기본 폰트로, 나머지 텍스트는 모노스페이스로 표시됩니다.


## 컴포넌트 구조
- 상태 관리:
  - category: 선택된 카테고리를 저장하여 보여줄 리스트를 결정합니다.
  - cardOnOff: 각 질문 카드의 show 상태를 관리하여 답변을 표시하거나 숨깁니다.
  - showList: 현재 선택된 카테고리에 맞는 질문 목록을 관리합니다.
  - useEffect 사용: category나 cardOnOff가 변경될 때 showList를 업데이트합니다.

데이터 구조
categories 배열: 각 카테고리의 이름과 값을 정의하며, CategoryFilter 컴포넌트에서 카테고리 선택에 사용됩니다.
qnaList 배열: 각 질문과 답변 항목을 포함하며, category, question, answer, show 속성을 가지고 있습니다.
스타일링
CSS 클래스: faq-container, faq-card, faq-card-title, faq-card-answer, faq-toggle 등의 CSS 클래스를 통해 FAQ 페이지 스타일이 정의됩니다.
폰트 스타일: 답변의 일부 텍스트에 모노스페이스를 적용하며, A. 접두어는 기본 폰트를 유지합니다.
종속성
React: 상태 관리와 효과 관리에 useState, useEffect 훅을 사용합니다.
CategoryFilter 컴포넌트: 외부에서 임포트되어 FAQ 페이지에서 카테고리 필터링 기능을 제공합니다.
사용 예시
이 컴포넌트를 활용해 FAQ 페이지에 적용하는 예시 코드와 함께 설정 방법을 간단히 안내합니다.

