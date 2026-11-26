# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 및 커뮤니케이션 규칙

- 기본 응답 언어: 한국어
- 코드 주석, 커밋 메시지, 문서화: 한국어
- 변수명, 함수명: 영어

## 프로젝트 개요

개발자 단일 페이지 웹 이력서입니다(원격: `jjh9307/my-profile-site`). 계획과 진행 상황은 상위 폴더의 `../ROADMAP.md`에 있으며, 작업을 마치면 해당 체크박스를 갱신합니다. 남은 단계는 Phase 5(품질 점검, `@media print` 추가 포함)와 Phase 6(GitHub Pages/Netlify 배포)입니다. 이력서 내용(홍길동 등)은 샘플이고 나중에 실제 정보로 바꿉니다.

## 실행

빌드 단계, 패키지 매니저, 린터, 테스트는 없습니다. `index.html`을 브라우저로 직접 열거나 정적 서버로 확인합니다.

```
npx serve .
```

## 구조와 동작 방식

- **Tailwind는 CDN 방식**(`cdn.tailwindcss.com`)입니다. 설정은 `index.html` `<head>`의 인라인 `tailwind.config`(`darkMode: 'class'`, Pretendard 폰트)에 있습니다. `tailwind.config.js` 파일이나 빌드 과정은 없으므로, 테마를 바꿀 때는 이 인라인 설정을 수정합니다.
- **다크 모드는 두 곳에 나뉘어 있습니다.** `<head>`의 인라인 스크립트가 렌더링 전에 `localStorage.theme`(없으면 `prefers-color-scheme`)을 읽어 `<html>`에 `dark` 클래스를 붙여 깜빡임을 막습니다. `js/main.js`는 `#theme-toggle` 클릭 시 클래스를 토글하고 저장합니다. 스타일은 마크업의 `dark:` 유틸리티와 `css/style.css`의 `.dark .xxx` 규칙을 함께 씁니다.
- **`css/style.css`는 Tailwind로 처리하기 번거로운 공통 스타일만** 담습니다(`.section-title`, `.skill-chip`, `.card`, `.nav-link.active`, `.fade-in`, 스무스 스크롤). 그 외 레이아웃과 반응형(`sm:`/`md:`/`lg:`, 모바일 우선)은 마크업의 Tailwind 클래스로 작성합니다.
- **JS는 마크업의 클래스와 id 규약에 의존합니다** (`js/main.js`):
  - `.fade-in` 요소는 IntersectionObserver로 화면에 들어올 때 `.visible`이 붙습니다.
  - `main section[id]`를 관찰해서 `href="#<id>"`가 일치하는 `.nav-link`에 `.active`를 토글합니다. 섹션을 추가하면 `id`, 그리고 데스크톱(`#nav-menu`)과 모바일(`#mobile-menu`) 양쪽 메뉴의 `.nav-link` 링크를 함께 추가해야 합니다.
  - `#menu-toggle`/`#mobile-menu`가 모바일 메뉴를 담당하고 `aria-expanded`를 함께 갱신합니다.
- 고정 헤더 높이(`h-16`)는 `style.css`의 `scroll-padding-top: 4rem`과 맞춰져 있습니다. 헤더 높이를 바꾸면 이 값도 같이 바꿔야 합니다.
- `prefers-reduced-motion`일 때는 스무스 스크롤과 페이드인을 끕니다. 새 애니메이션을 추가할 때도 이 규칙을 지킵니다.
