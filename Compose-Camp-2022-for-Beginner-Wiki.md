# Compose Camp 2022 for Beginner Wiki
기술적인 부분을 보다 자세하게 안내드리기 위한 Compose Camp의 위키 페이지입니다.🎉  
우측 목차를 활용하시면 원하는 정보를 보다 빠르게 확인하실 수 있습니다.

## 1. Github 활용방법 ⚙️ 
### 1.1 Repository fork 하기
1. Github 로그인 후 위 사진처럼 ComposeCamp2022-for-Beginners 페이지 우측 상단에 Fork를 클릭!!
![](https://i.imgur.com/rQyQ7M1.png)
#    
2.  Create a new fork로 넘어온 뒤 "Create fork" 버튼을 눌러 생성 완료!!
![](https://i.imgur.com/IVtvEDd.png)
###### fork 브랜치는 main 브랜치에 영향을 주지 않습니다. 마음껏 코드랩을 진행해보세요!

### 1.2. 코드랩 진행사항 업데이트하기
1. Fork 브랜치를 로컬로 가져오기 위해서 Github 주소가 필요하기에, 아래 사진 등을 참고하여 주소를 복사합니다.
![](https://i.imgur.com/5e5vyzD.png)
2. git clone을 이용해 fork한 개인 브랜치를 로컬로 다운받습니다.  
`예시: $git clone https://github.com/(Github아이디)/ComposeCamp2022-for-Beginners.git`
3. 일정 별 각 주차에 맞는 폴더 위치에서 코드랩을 진행합니다. (~/week 1,2,3,4/Compose .../XXXComposeCodelab)
4. 완성된 코드를 개인 fork 브랜치로 push하여 업데이트 합니다.
5. **(필수) 코드랩 수료 확인을 위해 직접 진행한 코드의 commit 히스토리를 꼭 남겨주세요!!**

### 1.3. Issue 탭을 활용한 질문방법
1. 아래 사진 처럼 gdgand/ComposeCamp2022-forBeginner 레포지토리의 Issue 탭으로 이동 후 'Issue' 버튼 클릭!
![](https://i.imgur.com/DwlcxKZ.png)
2. 이동 후 주어진 "CampQuestions" 이름의 Issue 템플릿 사용을 위해 'Get Started' 버튼 클릭!
![](https://i.imgur.com/uA8dhee.png)
3. 주어진 양식에 맞춰 본인이 궁금하거나 질문하고 싶은 내용을 기입하고 라벨을 추가하여 제출!
![](https://i.imgur.com/9lETnN2.png)

### 1.4. Pull Request로 코드랩 수료 제출하기
(TBD)
모든 코드랩 과정 및 push가 완료 후 "main" 브랜치로 Pull Request를 작성해 제출해주세요!

## 2. Android 개발 과정
### 2.1. Kotlin & Compose 버전 확인
1. Kotlin 버전 확인
Perferences -> Languages & Frameworks -> Kotlin
아래 사진 참고
![](https://i.imgur.com/wxtOnqX.png)

2. Compose 버전 확인
(TBD)


### 2.2. Compose 버전 최신화
1. 앱 또는 모듈의 build.gradle 파일에 들어갑니다.
![](https://i.imgur.com/XH9NIIM.png)  
2. 다음과 같이 앱 또는 모듈의 build.gradle 파일에 필요한 아티팩트의 종속 항목을 추가합니다. 
 ```
android {
    buildFeatures {
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.3.2"
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```   


## 3. FAQ
상시 추가 예정 (TBD)