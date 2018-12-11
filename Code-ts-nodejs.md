# 개요

코드와 데이터를 TypeScript 로 출력해 node.js 에서 사용하는 방법입니다.

아래의 예제는 build 된 파일이 %USERPROFILE%\Projects\Crema\build 경로에 있다는 가정하에 진행됩니다.


# 실행 환경

* [Visual Studio Code](https://code.visualstudio.com/)
* [node.js](https://nodejs.org/)


# Visual Studio Code 와 Node.js 설치

    https://code.visualstudio.com/ 에서 Visual Studio Code 를 설치합니다.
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

    "%USERPROFILE%\Projects\Crema\build\cremadev\cremadev.exe" get localhost "%USERPROFILE%\Projects\codes\ts" --database master --lang ts


# Visual Studio Code 실행

Visual Studio Code 를 직접 실행해서 폴더열기로 직접 여시거나 또는 아래의 명령을 실행합니다.

    code "%USERPROFILE%\Projects\codes\ts"


# 타입스크립트 컴파일 설정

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

# 타입 정의 파일 설치

새 명령 창을 띄훈후 작업 위치로 이동하여 타입 정의 파일을 설치합니다.

    code "%USERPROFILE%\Projects\codes\ts"
    npm install --save @types/node


# 코드 추가

    1. 상단의 메뉴에서 View(보기) -> Command Palette(명령 팔레트) 을 선택
    2. New File 를 입력후 엔터
    3. 파일명을 app.ts 으로 입력

생성된 app.ts 의 내용을 다음과 같이 기재합니다.

```typescript
import {CremaDataSet} from "./crema-code-tables";

let dataSet: CremaDataSet = CremaDataSet.createFromFile("./crema.dat", false);
console.log(dataSet.name);
console.log(dataSet.revision);

```


# 빌드 작업 구성

다음 단계를 실행해서 빌드 구성(tasks.json)을 생성합니다.

    1. 상단의 메뉴에서 Terminal(터미널) -> Configure Default Build Task...(기본 빌드 작업 구성) 을 선택
    2. tsc: build 를 선택


생성된 tasks.json 파일의 내용은 다음과 같습니다.

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "typescript",
            "tsconfig": "tsconfig.json",
            "problemMatcher": [
                "$tsc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

# 실행 구성

다음 단계를 실행해서 실행 구성(launch.json)을 생성합니다.

    1. 상단의 메뉴에서 Terminal(터미널) -> Add Configuration...(기본 빌드 작업 구성) 을 선택
    2. .NET Core 를 선택

생성된 launch.json 파일의 내용은 아래처럼 수정합니다.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "program": "${workspaceFolder}/app.js"
        }
    ]
}
```

# 빌드 및 실행

    1. 상단의 메뉴에서 Terminal(터미널) -> Run Build Task(빌드 작업 실행)
    2. 상단의 메뉴에서 Debug(디버그) -> Start Debugging(디버깅 시작)

