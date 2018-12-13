# 저장소 구성

최초 저장소 생성시 저장소는 .repository 라는 숨겨진 폴더만 존재합니다.
서버 구동시 여러개의 폴더가 생성됩니다.

    * .repository
        - databases
        - users
        - file
        - repo
    * caches
    * databases
    * domains
    * logs
    * users
    * configs.xml
    * configs.xsd
    * README.md

# .repository

데이터가 저장되는 곳입니다. 기본적으로 숨김 처리가 되어 있습니다.

## .repository/databases

데이터 베이스가 저장되는 실제 위치를 나타냅니다. 저장소의 각 브랜치는 데이터 베이스의 이름을 나타냅니다.

## .repository/users

사용자 정보가 저장되는 실제 위치를 나타냅니다.

## .repository/file

데이터가 저장되는 파일의 포맷을 나타냅니다. 기본값은 xml 입니다.

## .repository/repo

데이터가 저장되는 저장소의 형식을 나타냅니다. 기본값은 git 입니다.

# caches

서버가 효율적으로 또는 빠르게 동작하기 위한 여러 캐시 데이터가 저장되어 있는 곳입니다.

# databases

데이터 베이스가 활성화 되면 .repository/databases 에서 해당 브랜치를 clone 합니다. clone 되는 이름은 각 데이터베이스의 고유 아이디 입니다. 

데이터 베이스가 비활성화 되면 .repository/databases 에 push 합니다.

서버가 구동중이지 않을때 이 경로를 삭제해도 되지만 push 되지 않은 내용이 있을 경우가 있으니 가급적 수동으로 commit 또는 revert 및 push 등을 진행하는 것이 좋습니다.

# domains

데이터 베이스가 활성화 되고 타입 및 테이블등의 편집이 시작되면 이곳에 작업 내용이 저장됩니다.

# logs

로그 정보가 저장되는 곳입니다.

# users

이곳은 서버가 실제 사용하기 위한 사용자 정보가 저장되는곳입니다.
서버가 구동되면 .repository/users 에서 master 브랜치를 clone 합니다.
서버가 종료되면 해당 내용을 .repository/user 에 push 됩니다.

# config.xml, config.xsd

크레마 서버의 환경 설정 파일입니다.