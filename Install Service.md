# 서비스 만들기

크레마 서버를 윈도우 서비스를 사용해서 구동할 수 있습니다. 크레마 서버는 윈도우 서비스를 만들기 위한 명령어를 제공합니다.

다음은 크레마 윈도우 서비스를 만들기 위한 명령 구문 방법입니다.

    cremaserver.exe service install <repo-path>

추가적으로 다음과 같은 옵션을 사용할 수 있습니다.

* --port
  * 기본값은 4004입니다.
* --name
  * 서비스의 이름을 나타냅니다. 기본값은 **Crema** 입니다.
* --display-name
  * 윈도우 서비스 창의 이름 열에 표시되는 이름을 나타냅니다. 표시 이름이 설정되지 않았다면 기본 이름 뒤에 "Service" 문구가 추가됩니다.
  * 또한 서비스 속성창의 **표시 이름**이기도 합니다.
* -c 또는 --comment
  * 윈도우 서비스 창의 설명 열에 표시되는 설명을 나타냅니다.

이 명령을 수행하기 위해서는 반드시 콘솔창을 **관리자 권한으로 실행** 해야만 사용할 수 있습니다.

![service](./Images/Install%20Service/service.png)

![service-property](./Images/Install%20Service/service-property.png)

다음은 [QuickStart-Windows](./QuickStart-Windows) 에서 설정된 경로 기준으로 윈도우 서비스를 만드는 예제입니다.

    cd "%USERPROFILE%\Projects\Crema\build\cremaserver"
    cremaserver.exe service install "%USERPROFILE%\Projects\repo"

![install-command](./Images/Install%20Service/install-command.png)

# 서비스 중지하기

크레마 서비스를 중지하기 위해서는 일반적으로 윈도우 서비스창에서 중지하면 됩니다. 만약에 중지가 되지 않을경우에는 강제로 서비스를 종료해야 합니다.

작업 관리자 -> 세부 정보에서 cremaservice.exe 를 찾아 작업 끝내기를 하시면 됩니다.

# 서비스 삭제하기

서비스를 삭제하기 위해서는 역시 콘솔창을 **관리자 권한으로 실행** 해야만 사용할 수 있습니다. 일반적으로 윈도우에서 제공하는 명령어를 통해 삭제할 수 있습니다.

    sc delete "CremaService"

크레마 서버에서도 서비스를 삭제할 수 있도록 명령어를 제공합니다.

    cremaserver.exe service uninstall <repo-path>
