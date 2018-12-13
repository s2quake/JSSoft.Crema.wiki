# 개요

코드와 데이터를 C# 으로 출력해 .NET Core에서 사용하는 방법입니다.

아래의 예제는 build 된 파일이 %USERPROFILE%\Projects\Crema\build 경로에 있다는 가정하에 진행됩니다.

# 실행 환경

* [Visual Studio Code](https://code.visualstudio.com/)
* [.NET Core 2.2 SDK](https://dotnet.microsoft.com/download/)

# Visual Studio Code 와 .NET Core 설치

    https://code.visualstudio.com/ 에서 Visual Studio Code 를 설치합니다.
    https://dotnet.microsoft.com/download/ 에서 .NET Core 2.2 SDK 를 설치합니다.

# 코드와 데이터 생성

아래의 명령을 실행하여 코드와 데이터를 생성합니다. (서버가 실행되어 있는지 확인)

## Windows

    cd "%USERPROFILE%\Projects\Crema\build\cremadev"
    .\cremadev.exe get localhost "%USERPROFILE%\Projects\codes\cs" --database master --lang cs

## Linux

    cd ~/Projects/Crema/build/cremadev"
    mono ./cremadev.exe get localhost ~/Projects/codes/cs" --database master --lang cs

# 프로젝트 생성

아래의 명령을 실행하여 프로젝트를 생성합니다.

## Windows

    cd "%USERPROFILE%\Projects\codes\cs"
    dotnet new console

## Linux

    cd ~/Projects/codes/cs"
    dotnet new console

# 빌드 및 실행 환경 구성

Visual Studio Code 를 직접 실행해서 폴더열기로 직접 여시거나 또는 아래의 명령을 실행합니다.

## Windows

    cd "%USERPROFILE%\Projects\codes\cs"
    code .

## Linux

    cd ~/Projects/codes/cs"
    code .

Microsoft 에서 제공하는 c# 확장 기능을 설치합니다.

    1. 상단의 메뉴에서 View(보기) -> Extensions(확장) 을 선택
    2. 검색창에서 c# 을 검색
    3. Microsoft 에서 제공하는 c# 확장 기능을 설치
    4. Reload(다시 로드) 를 클릭

다음 단계를 실행해서 빌드 구성(tasks.json)을 생성합니다.

    1. 상단의 메뉴에서 Terminal(터미널) -> Run Build Task...(빌드 작업 실행) 을 선택
    2. No build task to run found. Configure Build Task... (실행할 빌드 작업을 찾을 수 없습니다. 빌드 작업 구성...)클릭
    3. Create tasks.json file from template (템플릿에서 tasks.json 파일 만들기) 클릭
    4. .NET Core 클릭

생성된 tasks.json 파일의 내용은 다음과 같습니다.

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "command": "dotnet build",
            "type": "shell",
            "group": "build",
            "presentation": {
                "reveal": "silent"
            },
            "problemMatcher": "$msCompile"
        }
    ]
}
```

좌측 탐색기에서 Program.cs 파일 선택후 열어서 아래와 같이 작성합니다.

```csharp
using System;
using Ntreev.Crema.Code;

namespace cs
{
    class Program
    {
        static void Main(string[] args)
        {
            var dataSet = new CremaDataSet("crema.dat", false);
            Console.WriteLine(dataSet.Revision);
            Console.WriteLine(dataSet.Name);
        }
    }
}

```

다음 단계를 실행해서 실행 구성(launch.json)을 생성합니다.

    1. 상단의 메뉴에서 Debug(디버그) -> Start Debugging(디버깅 시작) 을 선택
    2. .NET Core 선택

생성된 launch.json 파일의 내용은 다음과 같습니다.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": ".NET Core Launch (console)",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/bin/Debug/netcoreapp2.0/cs.dll",
            "args": [],
            "cwd": "${workspaceFolder}",
            "console": "internalConsole",
            "stopAtEntry": false,
            "internalConsoleOptions": "openOnSessionStart"
        },
        {
            "name": ".NET Core Attach",
            "type": "coreclr",
            "request": "attach",
            "processId": "${command:pickProcess}"
        }
    ]
}
```

![vscode](./Images/Code/vscode.png)

# 실행

상단의 메뉴에서 Debug(디버그) -> Start Debugging(디버깅 시작) 을 선택해 데이터를 읽어들입니다.
