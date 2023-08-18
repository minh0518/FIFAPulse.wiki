## 공통

### Naming Convention
- 변수명, 함수명 → `cammelCase`
- 상수 → `SNAKE_CASE`
- 클래스명, 컴포넌트명 → `PascalCase`
- 정적 파일명 → `kebab-case.svg`


### 경로
- Path alias는 `src` 폴더를 기준으로 1 depth 아래의 폴더에 지정한다.
- 절대 경로를 나타내는 문자는 ‘@’
- 상대 경로의 사용은 같은 폴더 안에 있는 파일끼리만 사용이 가능하다.
- 각 컴포넌트 별로 index.ts 사용 , 상위 컴포넌트에 몰아서 index.ts로 export

<br>
<br>

## TypeScript

- type alias , interface - PascalCase 를 따른다.

<br>
<br>

## 프론트엔드

### React
- 컴포넌트 폴더
    - Naming: `PascalCase`로 표시한다. (pages 폴더명은 `Page` Suffix를 붙인다. 
    (ex. MainPage))
    - 내부 파일 구조: `index.ts`, `styles.ts`
    - 모든 폴더에 `index` 형식 적용
    - 공통 컴포넌트는 `src/components/common` 폴더 안에서 관리한다.

### styled-components 네이밍 규칙
(추후 마크업 진행 시 작성 예정)

