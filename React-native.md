1. 안드로이드 / iso 빌드 완료

<img width="345" alt="Screen Shot 2023-03-18 at 2 31 00 PM" src="https://user-images.githubusercontent.com/53921789/226151292-b73e3947-38f7-44a0-aaff-929d76d7e0f7.png">


2. acoe.vercel.app 연결완료 
<img width="386" alt="image" src="https://user-images.githubusercontent.com/53921789/226150878-d0920895-0ac6-4968-ab1d-b7e2cb153c42.png">
<img width="337" alt="image" src="https://user-images.githubusercontent.com/53921789/226151530-122efdaa-5316-42f0-9bda-05aec079c5a0.png">


3. 앱 -> 웹으로 연결해야 자동으로 로그인 연결되게 필요  
(1) 다른 앱 테스트? 
- kakao, google을 이용해서 webview로 들어가 로그인을 해보니 로그인 가능, 상태 유지

(2) 계획? 
- 웹앱과 마찬가지로 redirect -> react /login으로 redirect 
- recoil 상태 정보(local storage정보)가 없으면? -> react /login으로 redirect 