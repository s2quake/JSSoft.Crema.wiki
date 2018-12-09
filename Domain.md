# Domain 은?
도메인은 타입과 테이블의 편집을 위한 작업 영역을 나타냅니다. 타입 생성 및 편집, 테이블 생성, 형태편집, 내용편집이 시작되면 서버에서는 작업 영역이 생성되고 저장소의 domains 경로에 작업 내용이 기록됩니다. 편집이 종료되면 작업 영역은 삭제되며 domains 경로에 생겼던 내역들도 삭제됩니다.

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

소스는 작업이 시작되면서 사용되는 최초 데이터를 나타냅니다. 소스는 경로일 수도 있으며 단일 파일일 수도 있습니다. 이는 작업 영역의 형태에 따라 다르게 표현됩니다.

## [header](../../CremaRepository/tree/master/domains/8fe111c0-b9a3-4da1-86af-2ae07cea6a53/54ebcebc-638b-4bdb-8fd0-c7cecf341ced/header.xml)
