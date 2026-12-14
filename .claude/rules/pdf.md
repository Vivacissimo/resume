# PDF Rules

## Build

- npm run pdf
- Playwright Chromium 사용
- pdf-lib 사용

## Layout

- Resume는 A4 1페이지 유지
- Portfolio 페이지 잘림 방지
- 폰트 및 이미지 정상 렌더링
- Print Media Query 유지

## Content

- data-submission 속성 유지
- 제출용 이력서와 웹 이력서 구분
- 기존 프로젝트 순서 유지
- PDF 내부 링크 정상 동작 확인

## Verification

- PDF 생성 성공 여부 확인
- 페이지 수 확인
- 텍스트 잘림 확인
- 이미지 및 아키텍처 다이어그램 확인
- 빈 페이지 발생 여부 확인
