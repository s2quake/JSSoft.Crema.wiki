# Domain 은?

도메인은 타입과 테이블의 편집을 위한 작업 영역을 나타냅니다.

타입 생성 및 편집, 테이블 생성, 형태편집, 내용편집이 시작되면 서버에서는 작업 영역이 생성되고 저장소의 domains 경로에 작업 내용이 기록됩니다. 

편집이 종료되면 작업 영역은 삭제되며 domains 경로에 생겼던 내역들도 삭제됩니다.

# Domain 위치

저장소내에 도메인이 생성되는 위치는 다음과 같습니다.

    domains/databaseID/domainID

일반적으로 databaseID 와 domainID 는 아래와 같이 Guid 형태로 표시됩니다.

> [domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced)

# Domain 구조

    /
    ├─ source
    ├─ header.xml
    ├─ posted
    ├─ completed
    ├─ 0.xml
    ├─ 1.xml
    ├─ 2.xml
    ├─ ...

## [source](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/source)

소스는 작업이 시작되면서 사용되는 최초 데이터를 나타냅니다. 소스는 경로일 수도 있으며 단일 파일일 수도 있습니다.

이는 작업 영역의 형태에 따라 다르게 표현됩니다.

## [header.xml](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/header.xml)

header.xml 파일은 작업 영역에 대한 기본 정보를 나타냅니다.

## [posted](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/posted)

posted 는 사용자가 어떤 작업을 요청했는지에 대한 목록을 나타내는 파일입니다.

각 행의 내용은 아래와 같으며 항목은 \t 로 구분됩니다.

    작업 번호 | 사용자 아이디 | 요청 시간 | 작업 타입

posted 의 내용은 간략한 정보만 담겨 있습니다. 각각의 작업에 대한 세부적인 정보는 [0.xml](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/0.xml), [1.xml](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/1.xml), [2.xml](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/2.xml) ... 처럼 인덱스에 해당하는 xml 파일에 담겨 있습니다.

## [completed](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/completed)

completed 는 요청된 작업 내용중 작업이 성공한 것들에 대한 목록을 나타내는 파일입니다.

각 행의 내용은 아래와 같으며 항목은 \t 로 구분됩니다.

    작업 번호 | 완료 시간

# Domain 복구

각각의 도메인은 사용자가 작업을 마무리 하지 않는 이상 저장소내에 남아 있게 됩니다. 따라서 서버 및 클라이언트가 비정상적으로 종료되어도 도메인 정보를 기반으로 완벽히 복구가 가능합니다.

서버가 실행되면 도메인 복구 과정은 다음과 같습니다.

* domains 폴더내의 도메인 정보를 탐색
* 각각의 도메인 내의 header.xml 파일을 읽어들여 도메인을 구성
* source 를 참고해서 최초 데이터를 메모리에 적재
* posted 파일을 내용을 읽어들여 성공한 작업들을 차례대로 실행

# Domain 복구 실패시

서버 실행시 일부 도메인이 실패 한다면 해당 경로는 삭제해도 상관 없습니다. 