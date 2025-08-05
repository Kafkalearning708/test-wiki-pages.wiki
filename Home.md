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
<summary>?? service/</summary>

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
<summary>?? constants/</summary>

```mermaid
flowchart LR
constants --> GlobalConstants.java

constants --> SaxoResponseConstants.java
```
</details>



