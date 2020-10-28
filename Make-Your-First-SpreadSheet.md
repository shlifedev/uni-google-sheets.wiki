
첫번째 시트를 작성하는 방법에 대한 문서입니다.

[Setup-Guide](https://github.com/shlifedev/UnityGoogleSheet/wiki/Setup-Guide) 를 따라서 모든 세팅을 완료했다면 이 가이드 문서에서 시작하십시오.

## 1.매니저 윈도우 열기

 유니티 상단 탭에서 **HamsterLib->ZGS->Manager** 눌러 매니저 윈도우를 엽니다.  
 아래와 같은 윈도우가 열립니다.  
 ![](https://i.imgur.com/oZ6Khxf.png)


 현재는 폴더를 만든 후 아무런 파일도, 폴더도 추가하지 않았기 때문에 표시되는 항목이 없습니다.  
 새로운 데이터 파일을 만들어봅시다. 윈도우 하단의 **Default Table Creator**를 이용하여 스프레드 시트를 생성하십시오.  
 제대로 생성 된 경우 아래와 같이 구글드라이브의 엑셀 파일이 보여집니다. 

 ![](https://i.imgur.com/e7RSnF8.png)

 해당 파일을 더블클릭하면 기본 브라우저에서 구글 시트가 열립니다. 

 
## 2.구글 시트 작성양식

 구글 시트 작성방법입니다. 처음 디폴트 구글 시트를 생성하면 아래와 같은 양식으로 생성됩니다.  
 첫번째 A열에 대해서는 키값을 입력해야 합니다. 즉, 중복되는 데이터가 있어서는 안됩니다.
 첫번째 줄과 두번째 줄엔 아래 이미지와 같이 양식을 자유롭게 작성하고 그 외 나머지 줄엔 데이터를 입력하십시오.

![](https://i.imgur.com/CRGup5u.png)

 구글 시트의 상단 스프레드 파일 이름은 CodeGenerator에서 네임스페이스로 사용됩니다.  
 그리고 스프레드시트(SpreadSheet) 안의 하위 시트(Sheet)데이터는 클래스로 분류됩니다.

![](https://i.imgur.com/Nncpzfc.png)


### 지원되는 데이터 타입
 
 구글 시트의 첫번째 줄엔 아래와 같은 데이터 타입이 **기본적으로** 지원됩니다.  
 추후 다른 데이터타입에 대한 지원이 필요한경우 추가할 수 있습니다. 이것은 다른 문서에서 설명하겠습니다.  
 아래 문서의 타입들은 [Here](https://github.com/shlifedev/UnityGoogleSheet/tree/main/Assets/ZG/ZG.Core/Type/Impl) 에서 프로그래머가 커스텀 할 수 있습니다.

| Type   | Sheet Form    | Example Value
| --     | ------------- |-------
| Int    | fieldName : int| 100
| Float  | fieldName : float | 2.5
| Byte[]  | fieldName : byte[]| 
| Byte  | fieldName : byte | 1
| Char | fieldName : char| G
| Decimal| fieldName : decimal | 1.5
| Double| fieldName : double | 5.0
| List<Int>| fieldName : List<int>| [100,200,300]
| (int,int) Tuple| fieldName : (int,int)| [10,10]
| long  | fieldName : long | 1000000000000

..etc all c# default type support

## 3.유니티에 데이터 불러오기

 매니저 윈도우에서 **Generate** 버튼을 눌러서 구글 시트로부터 코드와 데이터를 유니티에 생성할 수 있습니다.  
 ![](https://i.imgur.com/VY7AZLC.png)
 
 생성된 데이터를 사용하기 위해 아래와같이 테스트 코드를 작성하십시오.
 ```cs
 using UnityEngine;
public class Test : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        GameData.Data.Load(); //It need call load function one time.

        foreach (var data in GameData.Data.DataList)
        {
            Debug.Log($"{data.index}\t{data.intValue}\t{data.strValue}");
        }
    } 
}
 ```

 아래와 같이 로그가 나오면 정상입니다.  
 이제부터 구글시트에서 데이터를 수정 후 Generate 버튼만 누르면 바로바로 게임에 데이터가 적용됩니다.

![](https://i.imgur.com/leeYFp8.png)


