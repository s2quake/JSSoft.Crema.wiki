# 시작하기 전에

크레마의 데이터는 git 을 사용해서 저장됩니다. 따라서 윈도우에 git 이 설치되어 있지 않으면 실행이 불가능합니다.

만약 콘솔창에서 git --version 을 입력하여 정상적으로 실행이 된다면 git 을 설치하실 필요는 없습니다.

그렇지 않다면 <https://git-scm.com/> 에 가셔서 git 을 설치하시기 바랍니다.

![git-setup](./Images/QuickStart-Windows/git-setup.png)

    설치 과정중 반드시 위 그림과 같은 옵션을 선택해서 명령창에서 git 사용이 가능하도록 합니다.

# Visual Stduio 2017 설치

아래 사이트에서 Community 이상의 버전을 설치합니다.

<https://visualstudio.microsoft.com/downloads>

구성요소중 **.NET 데스크톱 개발** 이 설치되어야 합니다.

# Clone

Clone 전에 예제를 보다 수월히 진행하기 위하여 기준이 되는 경로를 설정하겠습니다.

명령창에서 "%USERPROFILE%\Projects" 경로를 생성합니다. **%USERPROFILE%** 는 사용자의 경로를 나타냅니다.

    md "%USERPROFILE%\Projects"

그리고 Github 에서 크레마 소스를 Clone 합니다.

    cd "%USERPROFILE%\Projects"
    git clone https://github.com/s2quake/Crema.git --recursive

크레마는 3개의 서브모듈이 존재합니다.

명령 구문 끝에 --recursive 스위치를 포함시켜서 서브 모듈까지 같이 clone 하도록 합니다.

# Build

아래의 명령을 실행하여 빌드 명령을 실행합니다.

    cd "%USERPROFILE%\Projects\Crema"
    .\build.bat

빌드가 성공하면 "%USERPROFILE%\Projects\Crema\build" 경로에 결과물이 생성됩니다.

# 저장소 생성

크레마 서버를 구동하기 위해서는 저장소가 필요합니다. 

저장소에 대한 자세한 내용은 [Repository](./Repository) 에서 확인이 가능합니다.

build 경로에서 아래의 명령을 실행하여 주어진 경로에 저장소를 생성합니다.

원할한 예제를 실행하기 위해서 준비된 데이터를 사용해 저장소를 생성하도록 합니다.

    cd "%USERPROFILE%\Projects\Crema\build\cremaserver"
    .\cremaserver.exe init "%USERPROFILE%\Projects\repo" --database-url https://github.com/s2quake/CremaResource.git

![init-repo](./Images/QuickStart-Windows/init-repo.png)

빈 저장소를 생성하기 원할 경우에는 맨 뒤에 구문을 제거하시면 됩니다.

~~--database-url <https://github.com/s2quake/CremaResource.git>~~

저장소의 주 데이터는 저장소 경로 내에 .repository 경로에 있습니다. 해당 경로는 감추어져 있기 때문에 볼 수 없습니다.

만약 탐색기에서 내용을 확인하려면 보기 메뉴에서 숨긴 항목을 체크후에 확인하시면 됩니다.

# 서버 실행

생성된 저장소의 경로를 가지고 서버를 실행합니다.

    cd "%USERPROFILE%\Projects\Crema\build\cremaserver"
    .\cremaserver.exe run "%USERPROFILE%/Projects/repo" --prompt -- master

![run-repo](./Images/QuickStart-Windows/run-server.png)

* --prompt 스위치는 서버를 REPL 모드로 실행함을 나타냅니다.
* -- master 는 -- 뒤에 나열된 데이터 베이스의 목록을 확인하여 서버 실행후 활성화를 시키도록 합니다.
* Exit 입력 또는 콘솔창을 닫으면 크레마 서버가 종료됩니다.

# 클라이언트 실행
> 크레마 저장소 생성후 접속할 수 있는 기본 계정과 암호는 admin / admin 입니다.

## 콘솔 모드로 실행하기

크레마를 실행후 서버에 접속합니다.

    cd "%USERPROFILE%\Projects\Crema\build\cremaconsole"
    .\cremaconsole.exe connect localhost -l admin:admin

![connect-to-server](./Images/QuickStart-Windows/run-client.png)

프롬프트에 help 명령을 입력하여 가능한 명령어의 목록을 확인할 수 있습니다.

## 앱으로 실행하기

크레마 실행후 서버에 접속합니다.

    cd "%USERPROFILE%\Projects\Crema\build\crema"
    .\crema.exe --address crema://admin:admin@localhost/master

![run-crema](./Images/QuickStart-Windows/run-client-app.png)

![run-crema2](./Images/QuickStart-Windows/crema-app.png)

    위 실행 방법은 편의상 실행시 바로 접속할 수 있도록 한것입니다. 
    crema.exe 를 실행하여 접속 정보를 입력하고 접속하는것이 일반적인 방법입니다.

# 코드와 바이너리 데이터 생성

아래의 명령을 실행하여 코드와 데이터를 생성합니다.

    cd "%USERPROFILE%\Projects\Crema\build\cremadev"
    .\cremadev.exe get localhost "%USERPROFILE%\Projects\codes" --database master --lang cs

![gen-code](./Images/QuickStart-Windows/gen-code.png)

코드는 typescript와 c++ 로도 출력이 가능합니다. --lang cs 대신에 --lang ts 또는 --lang cpp 를 사용하여 해당 언어로 출력할 수 있습니다.