## Project Structure
<details>
<summary>📁 Cash-Transfer-Service</summary>

- <details>
  <summary>📁 .github/</summary>
  - 📁 workflows/
  </details>

- <details>
  <summary>📁 src/</summary>
  
  - <details>
    <summary>📁 main/</summary>
    
    - <details>
      <summary>📁 java/</summary>
     - <details>
       <summary> - com/example/integration/cash/transfer/service/ </summary>
          - constants/
          - dto/
          - entity/
          - pojo/
          - repository/
          - route_enhancement/
          - service/
          - serviceImpl/
          - utils/
         </details>
      </details>
    
    - 📁 resources/
      - database/scripts/
    </details>
  
  - <details>
    <summary>📁 test/</summary>
    - java/... (same structure as main)
    - resources/
      - mappings/
      - testdatabase/scripts/
    </details>
  </details>

- 📁 distribution/helm/templates/
</details>