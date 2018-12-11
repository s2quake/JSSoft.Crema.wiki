# 내용 작성중.....

# ~~개요~~

~~코드와 데이터를 TypeScript 로 출력해 node.js 에서 사용하는 방법입니다.~~

~~아래의 예제는 build 된 파일이 %USERPROFILE%\Projects\Crema\build 경로에 있다는 가정하에 진행됩니다.~~


# 실행 환경

* [Visual Studio Code](https://code.visualstudio.com/)
* [node.js](https://nodejs.org/)


# Node.js 설치

    https://nodejs.org/ 에서 node.js 를 설치합니다.


# TypeScript Compiler 설치

새 명령 창을 띄훈후 아래의 명령을 실행해 타입스크립트 컴파일러를 설치합니다.

    npm install -g typescript

설치가 정상적으로 되었는지 아래의 명령으로 확인합니다.

    tsc --version

    
# 코드와 데이터 생성

새 명령 창을 띄훈후 Crema 가 빌드된 경로로 이동합니다.

    cd "%USERPROFILE%\Projects\Crema\build"

아래의 명령을 실행하여 코드와 데이터를 생성합니다. (서버가 실행되어 있는지 확인)

    .\cremadev\cremadev.exe get localhost "%USERPROFILE%\Projects\codes\ts" --database master --lang ts


# 빌드 및 실행 환경 구성

Visual Studio Code 를 직접 실행해서 폴더열기로 직접 여시거나 또는 아래의 명령을 실행합니다.

    code "%USERPROFILE%\Projects\codes\ts"

Visual Studio Code 가 실행되고 나서 아래의 단계를 실행해 tsconfig.json 파일을 생성합니다.

    1. 상단의 메뉴에서 View(보기) -> Command Palette(명령 팔레트) 을 선택
    2. New File 를 입력후 엔터
    3. 파일명을 tsconfig.json 으로 입력

생성된 tsconfig.json 의 내용을 다음과 같이 기재합니다.

```json
{
    "compilerOptions": {
        "target": "es5",
        "module": "commonjs",
        "sourceMap": true
    }
}
```

다음 단계를 실행해서 빌드 구성(tasks.json)을 생성합니다.

    1. 상단의 메뉴에서 Terminal(터미널) -> Run Build Task...(빌드 작업 실행) 을 선택
    2. tsc: build 를 선택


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

좌측 탐색기에서 Program.cs 파일 선택후 열어서 아래와 같이 기재합니다.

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

