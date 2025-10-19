## commit 
게하르방 프론트 commit 컨벤션은 다음과 같이 정의합니다.

* type: 
  * `feat` : 새로운 기능을 추가하는 경우
  * `fix` : 애플리케이션에 대한 버그를 수정하는 경우
  * `design` : CSS 등 사용자 UI 디자인 변경
  * `!HOTFIX` : 급하게 치명적인 버그를 고쳐야하는 경우
  * `!BREAKING CHANGE` : 주요 API를 변경하는 경우
  * `style`: 코드 스타일 변경 (세미 콜론, 인덴트 등의 스타일적인 부분만)
  * `refactor` : 프로덕션 코드 리팩토링
  * `comment`: 필요한 주석 추가 및 변경
  * `docs`: 문서를 수정한 경우
  * `chore`: 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
  * `rename`: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
  * `remove`: 파일을 삭제하는 작업만 수행한 경우

* scope(optional) : 해당 기능이 포함된 컴포넌트 또는 페이지
* description : 코드 변경에 대한 간략한 요약
* body(optional) : 변경 사항에 대한 자세한 설명
* footer(optional) : 이슈 번호 또는 REAKING CHANGE



```
형식

<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```


``` 
예시

<feat>[홈 화면]: 홈 화면에서 스텝 바로가기 기능을 추가합니다.

홈 화면에서 스텝 바로가기 기능을 추가합니다.
~~~

#1 
```