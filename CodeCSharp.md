# 개요
코드와 데이터를 C# 으로 출력해 사용하는 방법입니다.

아래의 예제는 build 된 파일이 %USERPROFILE%\Projects\Crema\build 경로에 있다는 가정하에 진행됩니다.


# 실행 환경

* [Visual Studio Code](https://code.visualstudio.com/)
* [.NET Core 2.2 SDK](https://dotnet.microsoft.com/download/)
    
# 코드와 데이터 생성
새 명령 창을 띄훈후 Crema 가 빌드된 경로로 이동합니다.

    cd "%USERPROFILE%\Projects\Crema\build"

아래의 명령을 실행하여 코드와 데이터를 생성합니다.

    .\cremadev\cremadev.exe get localhost "%USERPROFILE%\Projects\codes\cs" --database master --lang cs


# 프로젝트 생성

아래의 명령을 실행하여 코드가 생성된 경로로 이동합니다.
    
    cd "%USERPROFILE%\Projects\codes\cs"

아래의 명령을 실행하여 프로젝트를 생성합니다.

    dotnet new console

# 빌드 및 실행 환경 구성

Visual Studio Code 를 직접 실행해서 폴더열기로 직접 여시거나 또는 아래의 명령을 실행합니다.

    code .

.vscode 경로내에 tasks.json 파일을 생성후 다음과 같이 기재합니다.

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

.vscode 경로내에 launch.json 파일을 생성후 다음과 같이 기재합니다.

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

![vscode](./Images/CodeCSharp/vscode.png)


F5 키를 눌러 실행 여부를 확인합니다.
