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
 
    <details>
<summary>📂 test/</summary>

```mermaid
flowchart LR
    test --> Test1
    test --> Test2
```
</details>

```