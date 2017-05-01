
# 프로젝트명 : BookFlex(북플렉스)
---

## 1. 목표 : react를 깊이 있게 배우자. 
### 협력  
- 우시쿠시 : 
- JOY : 서로가 만든 코드에 대해서 알려주고, 물어보는 과정.
- jeewhan : 
- 겸 : 

### 피드백
- 우시쿠시 : 
- JOY : 
- jeewhan : 
- 겸 : 

### 즐거움 
- 우시쿠시 : 새로운 기술을 배우는 즐거움
- JOY : 
- jeewhan : 
- 겸 : 

---

## 2. 프로젝트 진행방식
​- 1차 목표 : react-redux를 학습한다.
   + 세부 목표 : 각 라이브러리별 TAB UI 만들기. 

​- ~~2차 목표 : react-redux를 통하여 front-end 페이지를 작성한다.~~
   + ~~세부 프로세스 : UI 기획 > 백로그 > 세부기능 설계 > 구현~~

​- 2차 목표 : UI명세서의 컴포넌트 단위별 구현 (Frontend ~ Backend)
   + 공통작업 : UI 기획
   + 개별작업 : 백로그 > 세부기능 설계 > 구현
   + 변경 및 추가사항 : 항목 설계 후 팀전원 공유
---

## 3. 시스템 아키텍쳐 
Front-end
- Component Library
   - React
   - React-Router
   - React-Redux
- Architecture : Redux
- Build Tool : Webpack
- CSS Framework : Bootstrap
- CSS PreProcessor : SASS 
- Python : 웹크롤러

Back-end
- Host Environment : Node.js
   - Async/Await
- Backend Framework : Express
   - HTTP, REST API
- Database : MySQL
   - Query, Database Modeling

Common
- Version Control System : Git
- Branch Strategy : Git flow
- Git Hosting Service : Github 

---

## 4. 설계
### 메인 Page
- 베스트셀러책컴포넌트
  - 별점
  - 보고싶어요
  - 관심없어요 
  - (호버시) 별점,좋아요,관심없어요 나타내기  
  - 베스트셀러 리스트(left랭킹) 
- 책 선택시 모달 
  - 사진, 제목, 별점, 설명 
- 포스트 컴포넌트 (좌우5개씩)
  - 사진, 제목, 설명
- 장르 컴포넌트
  - 장르 선택시 "추천영화"이동으로 해당 장르 이동 

### 추천책 Page

---

## 5. Backlog 종류 (작성일 2017.4.17) 
0. 백로그 작성 및 미팅
1. Booklist Component
2. Book Component
3. Rating Component
4. Want Component 
5. Postgroup Component
6. Genrelist Component
7. Genre Component
8. Modal Component 
9. Tablist Component 
10. Tab Component  
11. DB modeling 
12. REST API
13. 크롤러
14. 코사인유도 알고리즘 
15. 아마존 EC2 
16. UI 플로우 작성 

---

## 6. 팀규칙 
### 팀의사결정 
- 결정사항이 생길시 다수결로 의사결정을 진행한다.
- 의사결정은 해당 현장에 있는 사람들 기준으로 진행을 한다. 

### 출퇴근 
- 업무장소는 자율
- 퇴근은 저녁 6시, 이후시간 사용 자율

### 데일리 미팅 
- 점심 먹기전 15분, 퇴근전 15분 데일리 미팅을 가진다.
- 데일리 미팅 방법은 "현재하고있는, 오늘할일, 하고싶은 말"을 간단하게 말한다. 
- ***자신이 말한 내용을 github wiki 페이지에 입력한다.***

### 코드리뷰 
- 매주 목요일.
- 코드리뷰 전에 리뷰할 코드를 미리 보고서 질문 및 말할내용을 정리해서 온다.

### 1일 1머지
- 시간에 상관없이 매일 수행한 내용에 대해서 develop에 머지를 한다.

---

## 7. 코드컨벤션

### CSS 
- "/bookflex-client/src/style" 경로에 컴포넌트 단위로 CSS파일을 작성한다.
- className은 카멜표기법으로 나타낸다.

### 마일즈스톤
- 자신이 해당 스프린트에 일할 분량을 스스로 정해서 등록한다.

### 이슈
- [백로그 대분류] 해야하는일 (영어로 작성)
예) [SearchBar] whenever searching books, insert book data checked for duplication or not in db ㅇ
- 안에 입력양식은 구현내용, 예상소요시간을 입력한다.


### git
- commit규칙 
   + 기능단위 부분은 "feat"을 붙인다. (예: feat: main page component update)
   + 나머지 부분은 "chore"을 붙인다. (예: chore: indent arrange)
   + merge 부분은 Pull Request의 문구를 그대로 사용한다.

### React
- component 파일명 및 함수명은 영어 대문자로 시작한다.

### 백로그 
- GITHUB project에 입력 
- ~~백로그 단위는 react 컴포넌트 단위로 작성~~
- 백로그의 가장 작은 단위를 github 이슈 단위로 등록(DB, 서버 등 다른것도 대분류 등록 가능)
- 백로그 대분류는 컴포넌트 단위로 하고 세부 구성 기능 및 구현 내용을 작은 단위로 한다.
- 예상 소요시간 작성

### 브랜치 명명 방법 
 - develop 브랜치에서 브랜치를 만든다. 
 - 이름은 "feature/(기능명)" 으로 만든다.

### GITHUB 홈페이지 항목별 사용법
1. 이슈 : 구현해야 하는 항목을 마크다운 체크박스로 작성
2. 마일즈스톤 : 기간을 기준으로 작성 (예. 1week sprint) 
3. 프로젝트 보드 : [타프로젝트 참고](https://github.com/NamNUNU/SNS_Project/projects/2)  
   - TODO
   - DOING
   - DONE
   - MERGE & CHANGE
   - 팀 활동 개선사항
   - 관련자료 
   - 토의해야 할 부분 
4. 위키 : 회의록 작성, 팀 규칙 작성
5. 대문(README.MD) : 프로젝트에 대한 설명 입력. 팀규칙은 위키를 링크 
6. 머지 : 그날 저녁 퇴근전에 머지를 진행
7. PullRequest : 나머지 팀원 3명이 승인을 해야하고, 마지막 승인하는 사람이 머지를 실시한다.
8. 데일리미팅 : 아침에 전원 출석을 하였는 시간에 진행 . 
