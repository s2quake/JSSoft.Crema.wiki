# 시작하기 전에
크레마에서 제공하는 App은 WPF로 제작되었습니다. 따라서 리눅스 환경에서는 콘솔 형태의 프로그램만 실행이 가능합니다.

# MonoDevelop 설치
Mac OS 에서는 Visaul Studio On Mac 을 설치하시면 됩니다.

https://visualstudio.microsoft.com/downloads

Linux 에서는 MonoDevelop 이 필요합니다.
    
https://www.monodevelop.com

# Clone
Clone 전에 예제를 보다 수월히 진행하기 위하여 기준이 되는 경로를 설정하겠습니다.

터미널을 실행한 후에 Projects 경로를 생성하고 이동합니다.
    
    mkdir -p Projects
    cd Projects

그리고 Github 에서 크레마 소스를 Clone 합니다.

    git clone https://github.com/s2quake/Crema.git --recursive

크레마는 3개의 서브모듈이 존재하기 때문에 clone 명령 구문 끝에 --recursive 스위치를 포함시켜서 clone 시에 서브 모듈까지 같이 clone 하도록 합니다.

# Build
아래의 명령을 실행하여 clone 된 Crema 경로로 이동합니다.

    cd Crema

그리고 빌드 명령을 실행합니다.

    ./build.sh

빌드가 성공하면 Crema/build 경로에 결과물이 생성됩니다.

다음 예제를 위해서 build 경로로 이동합니다.

    cd build

# 저장소 생성
크레마 서버를 구동하기 위해서는 저장소가 필요합니다. 

저장소에 대한 자세한 내용은 [Repository](./Repository) 에서 확인이 가능합니다.

build 경로에서 아래의 명령을 실행하여 주어진 경로에 저장소를 생성합니다.

원할한 예제를 실행하기 위해서 준비된 데이터를 사용해 저장소를 생성하도록 합니다.

    mono ./cremaserver/cremaserver.exe init "~/Projects/repo" --force --database-url https://github.com/s2quake/CremaResource.git

![init-repo](./Images/QuickStartOnLinux/init-repo.png)

빈 저장소를 생성하기 원할 경우에는 맨 뒤에 ~~--database-url https://<span></span>github.<span></span>com/<span></span>s2quake/CremaResource.git~~ 부분을 제거하시면 됩니다.

    크레마 저장소 생성후 접속할 수 있는 기본 계정과 암호는 admin / admin 입니다.


저장소의 주 데이터는 저장소 경로 내에 .repository 경로에 있습니다. 해당 경로는 감추어져 있기 때문에 볼 수 없습니다.

만약 Mac OS 의 Finder 에서 확인하시려면 아래 단축키를 이용하시기 바랍니다.

    CMD + SHIFT + .

# 서버 실행
생성된 저장소의 경로를 가지고 서버를 실행합니다.

    mono ./cremaserver/cremaserver.exe run ~/Projects/repo --prompt -- master

![run-repo](./Images/QuickStartOnLinux/run-repo.png)

* --prompt 스위치는 서버를 REPL 모드로 실행함을 나타냅니다.
* -- master 는 -- 뒤에 나열된 데이터 베이스의 목록을 확인하여 서버 실행후 활성화를 시키도록 합니다.
 
# 클라이언트 실행
새 터미널 창을 띄운후 Crema 가 빌드된 경로로 이동합니다.

    cd ~/Projects/Crema/build

크레마를 실행후 서버에 접속합니다.

    mono ./cremaconsole/cremaconsole.exe connect localhost -l admin:admin

![rconnect-to-server](./Images/QuickStartOnLinux/connect-to-server.png)

프롬프트에 help 명령을 입력하여 가능한 명령어의 목록을 확인할 수 있습니다.
    
# 코드와 바이너리 데이터 생성
마찬가지로 새 터미널 창을 띄훈후 Crema 가 빌드된 경로로 이동합니다.

    cd ~/Projects/Crema/build

아래의 명령을 실행하여 코드와 데이터를 생성합니다.

    mono ./cremadev/cremadev.exe get localhost "~/Projects/codes" --database master --lang cs

![gen-code](./Images/QuickStartOnLinux/gen-code.png)

코드는 typescript와 c++ 로도 출력이 가능합니다. --lang cs 대신에 --lang ts 또는 --lang cpp 를 사용하여 해당 언어로 출력할 수 있습니다.    