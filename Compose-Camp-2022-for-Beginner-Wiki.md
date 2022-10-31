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
1. 질문하고 싶은 내용과 같은 질문이 있는지 확인하기! 없다면 ⬇
2. 아래 사진 처럼 gdgand/ComposeCamp2022-forBeginner 레포지토리의 Issue 탭으로 이동 후 'Issue' 버튼 클릭!
![](https://i.imgur.com/DwlcxKZ.png)
3. 이동 후 주어진 "CampQuestions" 이름의 Issue 템플릿 사용을 위해 'Get Started' 버튼 클릭!
![](https://i.imgur.com/uA8dhee.png)
4. 주어진 양식에 맞춰 본인이 궁금하거나 질문하고 싶은 내용을 기입하고 라벨을 추가하여 제출!
![](https://i.imgur.com/9lETnN2.png)

### 1.4. (중요) Pull Request로 코드랩 수료 제출하기
모든 코드랩 과정 및 push가 완료 후 "main" 브랜치로 Pull Request를 작성해 제출해주세요!  
Pull Request를 진행 후 추후에 작성할 수료 폼에 링크를 넣어주셔야 원활한 코드랩 수료 여부를 확인할 수 있습니다.
체크✔ baseRepository : gdgand/ComposeCamp2022-for-Beginner , base: main 확인하기!!

1. 모든 주차를 완료하면 gdgand/ComposeCamp2022-for-Beginners로 이동하여 Pull Request >'Create Pull Request'클릭! 
![](https://ifh.cc/g/BQzP6y.png)
2. 미리 작성되어 있는 템플릿을 활용하여 수료 완료한 파트에 체크 표시 입력 후 다시 한번 'Create Pull Request' 버튼 클릭! 
![](https://ifh.cc/g/KZT66c.jpg)
3. 작성한 Pull Request 링크를 ComposeCamp 수료 폼에 기입 후 제출! (링크는 아래 그림 참고)
![](https://ifh.cc/g/vogqLP.png)

## 2. Android 개발 과정
### 2.1. Kotlin & Compose 버전 확인
1. Kotlin 버전 확인
Perferences -> Languages & Frameworks -> Kotlin
아래 사진 참고
![](https://i.imgur.com/wxtOnqX.png)

2. Compose 버전 확인
- 앱 또는 모듈의 build.gradle 파일에 들어갑니다.
![](https://i.imgur.com/XH9NIIM.png)  
- 다음과 같이 앱 또는 모듈의 build.gradle 파일에서 버전들을 확인할 수 있습니다.
- 만일 Compose가 1.2 미만의 버전일 경우 다음을 참고하여 변경 후 우측 상단에 'Sync now' 버튼을 눌러 설정을 완료해주세요!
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
**Q1. 수료 기준이 어떻게 되나요?**  
신청하신 캠핑 트래킹 코스를 12월 9일까지 완료 및 Github에 PR을 올리시면 됩니다. 다만, 코드 복사/붙여넣기 및 기타 부정행위 등으로 코스를 진행할 경우 수료 인정은 불가합니다.

**Q2. 궁금한게 있지만 어디에 질문을 해야할지 모르겠어요.**  
Github의 'Issue'탭 또는 카카오톡 단체톡방에 문의해주시면 안내드리겠습니다 😁
