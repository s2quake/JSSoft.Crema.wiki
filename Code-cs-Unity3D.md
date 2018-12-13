# 개요

코드와 데이터를 C# 으로 출력해 Unity3D에서 사용하는 방법입니다.

아래의 예제는 build 된 파일이 %USERPROFILE%\Projects\Crema\build 경로에 있다는 가정하에 진행됩니다.

# 실행 환경

* [Unity3D](https://unity3d.com)

# Unity3D 프로젝트 생성

아래의 명령을 실행하여 새로운 Unity3D 프로젝트를 생성합니다.

## Windows

    "C:\Program Files\Unity\Editor\Unity.exe" -createProject "%USERPROFILE%\Projects\New Unity Project"

## Mac OS

    /Applications/Unity/Unity.app/Contents/MacOS/Unity -createProject ~/Projects/New\ Unity\ Project

# 코드와 데이터 생성

아래의 명령을 실행하여 유니티 프로젝트 경로내에 코드를 생성합니다. (서버가 실행중인지 확인)

# Windows

    cd "%USERPROFILE%\Projects\Crema\build\cremadev"
    .\cremadev.exe get localhost "%USERPROFILE%\Projects\New Unity Project\Assets\Codes" --database master --lang cs

## Mac OS

    cd ~/Projects/Crema/build/cremadev
    mono .\cremadev.exe get localhost ~/Projects/New\ Unity\ Project/Assets/Codes --database master --lang cs

# 스크립트 설정

    1. 상단의 메뉴 GameObject -> CreateEmpty 를 클릭해서 새로운 오브젝트를 생성
    2. 좌측 Hierarychy 패널에서 GameObject 오브젝트를 선택
    3. 우측 Inspector 패널에서 Add Component 버튼을 클릭후 New script 항목을 선택해 새로운 스크립트를 생성
    4. 하단의 Project 패널에서 Assets 내에 생성된 NewBehaviourScript.cs 파일을 더블클릭하여 편집기를 실행

![unity](./Images/Code/unity3d.png)

# 스크립트 편집

NewBehaviourScript.cs 파일의 내용을 아래와 같이 작성합니다.

```csharp
using Ntreev.Crema.Code;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class NewBehaviourScript : MonoBehaviour
{
    void Start()
    {
        var dataSet = new CremaDataSet("Assets/Codes/crema.dat", false);
        Debug.Log("revision: " + dataSet.Revision);
        Debug.Log("database: " + dataSet.Name);
    }

    void Update()
    {

    }
}

```

# 실행

    1. 상단에 메뉴에서 Edit -> Play 를 선택하여 실행
    2. 하단의 Console 패널에서 데이터를 읽어들임을 확인하는 로그 메세지 확인

![unity3d-console](./Images/Code/unity3d-console.png)