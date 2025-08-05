```mermaid
flowchart TD
    Root((Root))
    
    Root --> .github
    Root --> distribution
    Root --> src
    
    .github --> workflows
    distribution --> helm
    helm --> templates
    
    src --> main 
     click main "https://github.com/Kafkalearning708/test-wiki-pages" _blank
    src --> test
    
    main --> avro
    main --> java
    main --> resources
    
    java --> com
    com --> example
    example --> integration
    integration --> cash
    cash --> transfer
    transfer --> service
    
    service --> constants
    service --> dto
    service --> entity
    service --> pojo
    service --> repository
    service --> route_enhancement
    service --> serviceImpl
    service --> utils

   
    
    test --> test-java["java (test)"]
    test --> test-resources["resources (test)"]

```

<details>
<summary>📂 avro/</summary>

```mermaid
flowchart LR
avro -->       accountRecord.avsc
avro -->       actionList.avsc
avro -->       cashTransferReference.avsc
avro -->       cashTransferStatusUpdate.avsc
avro -->       dealerRecord.avsc
avro -->       executionMarketRecord.avsc
avro -->       instrumentRecord.avsc
avro -->       nackResponses.avsc
avro -->       settlementObligation.avsc
avro -->       sourceSystemList.avsc
```
</details>

<details>
<summary>📂 service/</summary>

```mermaid
flowchart LR
service -->	Application.java
service -->	BeanConfig.java
service -->	CrossRef.java
service -->	GenerateJwtTokenProcessor.java
service -->	Mapper.java
service -->	OpenApiRouter.java
service -->	Router.java
service -->	SaxoTransfersProcessor.java
service -->	TokenManager.java
```
</details>


<details>
<summary>📂 constants/</summary>

```mermaid
flowchart LR
constants --> GlobalConstants.java

constants --> SaxoResponseConstants.java
```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

dto -->  AuditableDTO.java
dto -->  AuditHistoryDTO.java
dto -->  CashTransferRequestsDTO.java
dto -->  StaticDataDTO.java
dto -->  StaticDataValuesDTO.java

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

entity -->    AuditableEntity.java
entity -->    CashTransferConfigEntity.java
entity -->    CashTransferRequestsEntity.java
entity -->    CashTransferRequestsEntityListener.java
entity -->    StaticDataEntity.java
entity -->    StaticDataValuesEntity.java

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

pojo -->     CashTransferInitiatePojo.java
pojo -->     Certificate.java

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

repository -->    CashTransferConfigRepository.java
repository -->    CashTransferRequestsRepository.java
repository -->    DataInitializer.java
repository -->    SequenceInitializer.java
repository -->    SequenceRepository.java
repository -->    StaticDataRepository.java
repository -->    StaticDataValuesRepository.java

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

route_enhancement -->     DynamicRouteRegistry.java
route_enhancement -->     RouteCondition.java
route_enhancement -->     RouteRegistryBuilder.java

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

service -->    CashTransferRequestsService.java
service -->    CommonService.java
service -->    KafkaToDatabaseService.java
service -->    SaxoToDatabaseService.java

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

serviceImpl -->     BaseImpl.java
serviceImpl -->     CashTransferRequestsImpl.java
serviceImpl -->     CommonServiceImpl.java
serviceImpl -->     KafkaToDatabaseServiceImpl.java
serviceImpl -->     SaxoToDatabaseServiceImpl.java

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

utils -->      BigDecimalUtils.java
utils -->      CommonUtils.java

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

openapi -->  cashTransferService.yaml
```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

resources -->   application.yml
resources -->   cash_transfer_config_values.json
resources -->   static_data_values.json

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

xjb -->    bindings.xml
xsd -->  CashJournal.xsd

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

common -->     Footer.xsd

common -->     Header.xsd

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

test -->         AppTest.java
test -->         AvroInitializer.java
test -->         CashTransferReferenceTest.java
test -->         FlywayHistoryTableTest.java
test -->         FlywayTestConfig.java
test -->         InitiateDTO.java
test -->         NackCEFTest.java
test -->         NearRealTimeTest.java
test -->         RedeliveryTest.java
test -->         SaxoMockEndpoints.java
test -->         SaxoProcessAndVerifyTest.java
test -->         TestRetryFlagStatus.java

```
</details>


<details>
<summary>?? constants/</summary>

```mermaid

resources(test) -->   application.yml
resources(test) -->   initiateTransferRequestWithAuth.json
resources(test) -->   initiateTransferRequestWithoutAuthAndRequiredFields.json
resources(test) -->   updateTransferRequest.json
resources(test) -->   validateTransferRequest.json

```
</details>

<details>
<summary>?? constants/</summary>

```mermaid

mappings -->    AuthorizeToken.json
mappings -->    GetTransactionWIthExternalReference.json
mappings -->    GetTransactionWIthExternalReferenceEmptyDataD101.json
mappings -->    GetTransactionWIthExternalReferenceEmptyDataD102.json
mappings -->    GetTransactionWIthExternalReferenceEmptyDataW490.json
mappings -->    latestStatus.json
mappings -->    processTransfersResponse.json
mappings -->    saxoInsufficientCashResponse.json
mappings -->    saxoInvalidToAccountKey.json
mappings -->    saxoServiceUnavailable.json

```
</details>


