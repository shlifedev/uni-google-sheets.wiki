

# 유니티에 ZG 임포트하기
Download : [here](https://github.com/shlifedev/UnityGoogleSheet/releases) 를 통해서 다운로드 할 수 있습니다.

다운로드 후 유니티에 임포트 하십시오.

------------------------

# Google Script Setting
 
 구글스크립트를 이용해서 구글드라이브와 통신하기 때문에 자신만의 구글스크립트 사본을 만들어야합니다.  
 이 문서를 대신할 수 있는 가이드 영상이 있습니다. ([here](https://www.youtube.com/watch?v=WUyZypX3NHw&ab_channel=HamsterCheeseAllergy))

------------------------


## 1.Make a Copy Script
[GoogleScript](https://script.google.com/d/1XukliHOlfrmX26xvYEA3r2ZBaRoRh7baWLvDv56e9Ix3eIBBF1VDyq2W/edit) 링크로 들어가 상단 탭에서 **File-Make a Copy** 버튼을 눌러 스크립트의 사본을 생성하십시오.  
![](https://i.imgur.com/UQvXAeE.png)


## 2.Deploy Setting 


  이후, 상단 탭에서 **Publish-Deploy as Web app..** 버튼을 눌러 웹 앱을 공개합니다.  
 ![](https://i.imgur.com/EaGlet1.png)


------------------------


## 3.Deploy & Update
**Execute the app as** 항목을 **Me(yourAccount@gmail.com)**로 설정하고<p>
**Who has access to the app** 항목은 **Anyone, even anonymous** 로 설정한 후<p> 
**Update** 버튼을 클릭하여 배포하십시오.<p>

![](https://i.imgur.com/X5Tn0Nw.png)
------------------------

## 4.Google Authorization
<p>
처음으로 배포하는경우 구글 권한인증을 해야합니다.<p>
노란색으로 마킹된 버튼을 클릭하여 구글 권한인증을하여 권한을 부여하십시오.
<p>

![](https://i.imgur.com/Ws6TY4w.png)

![](https://i.imgur.com/aWJZOQA.png)

![](https://i.imgur.com/zvr9gQ3.png)


## 5.Unity Setting
구글 인증을 마친후 나타나는 스크립트 링크를 복사하여
아래와 같이 유니티에서 세팅파일에 적용하고 **Save**를 클릭합니다.

![](https://i.imgur.com/KTDS2Jp.png)

--------------------

# Google Drive Setting

구글 드라이브 폴더를 생성하고 유니티에 폴더의 ID를 설정해야합니다.  
아래의 과정을 따르십시오.

## 1.Create Folder
자신의 구글 드라이브로 이동후 자신이 원하는 아무곳에나 폴더를 하나 생성합니다.
![](https://i.imgur.com/GTFbjnf.png)

## 2.Copy & Paste To Unity 
주소의 맨 뒤에서 폴더의 ID값을 복사후 유니티에 붙여넣고 저장 버튼을 누르면 모든 설정이 끝납니다.
![](https://i.imgur.com/5akOtaj.png)

 