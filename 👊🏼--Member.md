<br />

<details>
<summary>김종환</summary>

<br />

**Position**: front_end<br />
**Stack**
<br />
React, React Native(Expo), React Navigation, React Hooks  <br />

**Contributions**
 <br />
__기본 구조__
* NavigationContainer와 createStackNavigator를 사용하여 탭 - 스택 구조 구현 <br />
* useEffect를 사용하여 상태 관리 <br />
* createContext와 useMemo를 사용하여 props 관리 <br />
* navigation.addListener()를 사용하여 스택간 이동시에도 fetch를 통한 리렌더링이 되도록 구현 <br />

__단어 등록__
* Flat List와 fetch를 사용하여 현재 사용자가 등록한 단어 리스트가 나오도록 구현 <br />
* 단어 등록 페이지 진입 때와 단어 등록을 하고 난 후에 input창에 포커스가 가도록 구현 <br />
* Flat List에 있는 단어들을 다중 선택하여 서버에 삭제 요청 할 수 있게 구현 <br />

__테스트 진행__
* 현재 사용자가 진행 중인 테스트의 진행 상황을 두 개의 View를 사용하여 Progress bar로 구현 <br />
* 사용자가 입력한 정답을 서버로 보내 정답 유무 확인, 만약 오답일 시 정답을 알려주는 모달창이 나오도록 구현 <br />
* 오늘 진행할 테스트가 없을 시 사용자가 테스트 단어를 등록하도록 유도 <br />

__회원가입 유효성 검사__
* 아이디 미입력 후 회원가입 시 아이디 입력 요구 <br />
* 비밀번호와 비밀번호 확인이 서로 같은지 확인하고 다르면 경고 <br />

__구글 소셜 로그인__
* expo-google-app-auth의 logInAsync을 사용하여 구글 계정 정보와 토큰받기 <br />
* 받은 정보를 포함하여 서버에 로그인 요청하기 <br />

</details>

---

<details>
<summary>김현인</summary>


<br />

**Position**: back_end<br />
**Stack**
<br />
NODE js, MYSql, Sequelize, express, <br />

**Contributions**
 <br />
* MYSql-Sequelize-CLI 구성 <br />
* 데이타 베이스 초기 설정  <br />
* seeder 구현- 우선 영단어 500개 구현 <br />
* 유저 컨트롤러(상태메세지 변경, 유저이름 변경, 유저정보 요청) <br />
* 나만의 영단어 컨트롤러(나만의 영단어 리스트, 나만의 영단어 등록, 나만의 영단어 테스트 등록, 나만의 영단어 삭제, 나만의 영단어 테스트 삭제, 나만의 영단어 테스트 버튼) <br />
* 우선 영단어 컨트롤러(우선 영단어 리스트, 우선 영단어 테스트 등록, 우선 영단어 테스트 버튼, 우선 영단어 테스트 삭제) <br />
* 테스트 컨트롤러(테스트 실행, 테스트한 단어 데이타 값 변경) <br />
* Expo-auth Social Login(구글 로그인, 페이스북 로그인)자료 취합 <br />
* 구글 스토어 배포 <br />
* ppt 발표 <br />


</details>

---

<details>
<summary>류재강</summary>

<br />

**Position**: front_end<br />
**Stack**
<br />
React, React Native(Expo), React Navigation, React Hooks  <br />

**Contributions**
 <br />
__Team 공동 작업__
* Software Requirement(SR) : 서비스 기획, 필요 기능 리스트 업, 와이어프레임, 디자인 <br />
* 개발 환경 설정 : Expo 설치, ES Lint <br />

__유저 인증 ( Front-end 공동 작업 )__
* React Hooks를 사용하여 회원가입, 로그인, 로그아웃 기능 구현 <br />
* AsyncStorage 에 Access Token을 관리하여 모바일적인 자동로그인 <br />

__화면 간 이동 및 스택 구성 ( Front-end 공동 작업 )__
* NavigationContainer 와 createStackNavigator 를 사용하여 Tab 및 Stack 구조 구현 <br />
* Tabbar label 및 Icon 설정 <br />

__단어 List__
* 단어장 화면 랜더링시 서버에 필요 단어 요청 구현 ( TEST 등록 전 / 후 구분 ) <br />
* 요청된 단어 Flat List를 활용하여 화면에 랜더링 구현 (Scroll 가능) <br />
* Flat List에서 단어 선택 시 Background Color 변경 및 선택된 단어들을 배열에 저장 후 서버에 요청할 수 있도록 구현 <br />

__TEST 등록 및 삭제__
* 각 단어장에서 List의 여러 단어 선택 후 테스트 등록 요청 구현 <br />
* 테스트 등록된 단어 List의 여러 단어 선택 후 테스트 삭제 및 단어 삭제 요청 구현 <br />

__단어 TEST__
* 서버 요청을 통해 오늘 TEST할 단어 List 받기 <br />
* List를 순서대로 1번부터 나오게 하고 정답일 시 서버에 정답요청 및 다음 문제 이동, 오답일 시 정답 공개 후 다음 문제 이동 구현 <br />

__MyPage ( 내 정보 )__
* 현재 유저의 ID 및 TEST 상황표 제공 <br />
* → 오늘 TEST 할 단어 수, 현재 TEST 진행되고 있는 단어 수, TEST 끝난 단어 수 에 따른 요청 및 랜더링 구현 <br />

__CSS 작업 목록__
* 로그인 창, 회원가입 창, Main 창, 우선순위 및 나만의 단어장 창, 단어등록 창 <br />

</details>

---

<details>
<summary>이삭</summary>

<br />

**Position**: back_end<br />
**Stack**
<br />
NODE js, MYSql, Sequelize, express <br />,

<br />
1. **Signin / Signup 구현** <br />
    - 라우팅 기능 구현 <br />
    - 인증 미들웨어 적용 <br />
    - jwt 토큰 생성 <br />
    - API 구현 <br />

2. 나만의 영단어 **초기** 컨트롤러 (나만의 영단어 리스트, 나만의 영단어 등록)구현 <br />

3. **AWS 서버환경 설정** <br />
    - ec2 서버 연결 <br />
    - RDS데이터 베이스 구축 <br />
    - Router53을 이용하여 백엔드서버 도메인 발급 <br />

4. **Front-end** **Ul 적용 및 css 부분 구현**
</details>