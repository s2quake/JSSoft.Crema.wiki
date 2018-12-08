# 데이터 베이스 구성
테이블의 내용은 [xml](../../CremaResource/blob/master/tables/Templates/ProjectInfo.xml) 로 저장됩니다. 테이블의 형태는 [xsd](../../CremaResource/blob/master/tables/Templates/ProjectInfo.xsd) 로 저장되며 테이블에서 사용되는 타입도 [xsd](../../CremaResource/blob/master/types/ProjectType.xsd) 형태로 저장됩니다. 만약 테이블이 상속된 경우라면 xml 파일만 저장됩니다.

테이블은 xsd 와 xml 로 이루어져 있으므로 Microsoft Visual Studio와 같은 툴로 xml 파일을 열면 Intellisense 기능이 동작해 오류를 확인하거나 테이블의 내용을 직접 작성할 수 있습니다.

아래의 내용은 데이터베이스의 일반적인 구조입니다.

    * database
        - .version
        - .acs(보안 설정시)
        - types
            * .acs(보안 설정시)
            * sub-directory
                - ...
            * type1.xsd
            * type1.acs(보안 설정시)
        - tables
            * .acs(보안 설정시)
            * sub-directory
                - ...
            * table1.xsd
            * table1.xml
            * table1.acs(보안 설정시)
            * derivedTable1.xml(상속된 테이블)


[CremaResource](../../CremaResource) 에서 데이터 베이스의 구조를 확인하실 수 있습니다.
            
## types
types 경로는 타입이 저장되는 곳입니다. 

각각의 타입에는 네이스페이스가 정의되어 있습니다. 네임스페이스는 타입의 경로를 가지고 만들어지며 기본 네임스페이스는 다음과 같습니다.

    http://schemas.ntreev.com/crema/types
    
만약 CustomTypes 경로내에 Type1.xsd 가 있다면 네임스페이스는 다음과 같습니다.    
    
    http://schemas.ntreev.com/crema/types/CustomTypes/Type1 이 됩니다.
    
## tables
tables 경로는 테이블이 저장되는 곳입니다. 기본 구조는 types 와 동일하나 테이블은 [xsd](../../CremaResource/blob/master/tables/Templates/ProjectInfo.xsd), [xml](../../CremaResource/blob/master/tables/Templates/ProjectInfo.xml) 2개의 파일로 저장되는 차이점이 있으며 기본 네임스페이스는 다음과 같습니다.

    http://schemas.ntreev.com/crema/tables

테이블도 타입과 같이 경로를 가지고 네임스페이스를 정의합니다. xsd, xml 파일 2곳 모두 정의 되며 일반적인 테이블의 2곳 모두 동일한 네임스페이스가 정의됩니다.

다음은 xml 파일에 정의된 네임스페이스입니다.

    xsi:schemaLocation="http://schemas.ntreev.com/crema/tables/Templates/ProjectInfo ProjectInfo.xsd"

[상속된 테이블](../../CremaResource/blob/master/tables/common/CommonPresentation.xml)의 경우에는 xsd 가 없기 때문에 xml 파일을 통해 xsd 위치를 유추할 수 있습니다.

    xsi:schemaLocation="http://schemas.ntreev.com/crema/tables/common/CommonPresentation ../Templates/StringTable.xsd"

## 보안 설정 파일
데이터 베이스, 경로, 타입 및 테이블은 각각 보안을 설정할 수 있습니다. 보안이 설정되면 각각 자신이 위치한 곳에 .acs 의 확장자를 가진 파일이 생성됩니다. 타입과 테이블은 자신의 이름과 같은 acs 파일이 생성되고 경로는 .acs 파일이 생성됩니다. 보안 설정이 해제되면 해당 acs 파일은 삭제됩니다.