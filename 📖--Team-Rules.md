📖 Team Rules page

## PR 형식
* PR 제목은 한 작업에 대하여 함축적이도록 한다.
  * 예: `add component`, `add social-login`
* *PR에 하나의 커밋만 존재한다면 되도록 그 커밋 제목을 인용한다*
* PR본문에 해당 pr과 관련된 이슈를 본문에 삽입할 것
  * 예: `component 작성 완료 #9 #10 #11`

## Commit 형식
* 제목과 본문을 나눠서 기록
* 제목에는 [add, update, delete] 3개중에 하나를 붙이고 간단히 제목 작성
* 본문은 상세내용
* 제목은 50자 이내, 본문은 72자 이내.

(예시)
```
git commit -m '[add, update, delete] 제목

본문 시작
본문은 72자 이내로 작성
본문 종료'
```
### commit본문 형식
[   ]을 위해서 이것을 제작 했습니다. -> X
[   ]을 위해 제작함. -> O

예시와 같이 내용을 간단히 파악 가능하도록 작성.

## branch이름 형식
* SignIn
* fix-ReadMe

예시와 같이 Issue 카드의 컴포넌트명 기입

## 변수 이름
camelCase

## 컴포넌트 이름 or 생성자 or Class 이름
PascalCase

## node && npm 버전 통일
node: 12.18.4

npm: 6.14.6

## lint 설정
eslint - recommended (보다 상세한 설정은 파일 구성시에 합의)

## 환경변수 설정

1. .env파일과 dotenv 라이브러리를 사용하여 관리
2. .env.example 파일 생성.

# 저녁시간을 최소 1시간30분 보장할 것
#(예: 18시부터 19시30분까지(유동적으로))