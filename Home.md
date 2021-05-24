![header](https://capsule-render.vercel.app/api?type=wave&color=60a8ff&fontColor=ffffff&height=300&section=header&text=28th%20SOPT%20Additional%20Example&fontSize=45&animation=fadIn)
## 0. 개발 환경 설정

- JDK
  - java 1.8 이상
- IDE
  - Android Studio 4.1 이상
- Android SDK
  - Min SDK API Level 26 권장
    만약 이하 버전에서 버전 별 처리 코드 예제가 필요한 경우 최소 21까지 내릴 수 있다.
  - Target SDK API Level 의 경우 따로 건드리지 않는 것을 권장

## 예제 추가 방법

### 1. 폴더 및  Package명명

> 폴더

- 예제로 만들 기능뒤에 Example을 붙인 네이밍을 사용해야 한다.
  ex) ScreenRotationExample
- 아키텍쳐가 적용된 경우, 아키택쳐명_ + 기능 + Example로 네이밍 한다.
  ex) MVVM_ScreenRotationExample

> Package

- 폴더이름에 페키지 이름으로 사용되지 않는 문자가들어간다면 패키지이름은 다르게 설정한다.

  ex) org.sopt.mvvmscreenrotaion

- 패키지 이름은 자유 형식이나 Java에서 사용하는 Package Naming을 일부 따른다.
  - 소문자만 사용한다.
  - 대문자의 사용은 하지 않는것을 권고한다.
  - 어느정도 파일을 나누어야할 경우만 Package로 묶는다.
    ex) MainActivity하나 혹은 파일 2개정도인데 이를 따로 묶어놓을 필요는 없다는 뜻.

### 2. 예제 추가를 위한 Issue 작성
추가 기능 작성시 반드시 Issue를 작성하고 진행.

1. 서로 준비하는 부분이 겹치지 않도록 하기 위함.
2. 해당 이슈는 반드시 NewFeature 라벨을 붙여야함.
3. 현재 28기를 대상으로 진행함으로 SOPT 28기 Android Part 이외 이슈는 처리하지 않습니다.

### 3. 예제  작성 및 PR

- 예제 작성 규칙
  1. 반드시 해당 예제 사용법 혹은 설명 README를 첨부해주시기 바랍니다.       

[예제 작성후 PR 보내는 방법 · jinsu4755/SOPT28_AdditionalExample Wiki (github.com)](https://github.com/jinsu4755/SOPT28_AdditionalExample/wiki/예제-작성후-PR-보내는-방법)

오픈소스 혹은 fork를 사용한 Pr을 보내는 방법을 모른다면 위 링크를 꼭 참고해주시기 바립니다.

- PR 제목 권장 사항
  어떤 예제 프로젝트인지 제목으로 표시.

- PR 내용 권장 사항

  PR  탬플릿을 따라 내용을 작성해주시기 바랍니다.
