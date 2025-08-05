# Dynamic Project Structure

```mermaid
flowchart TD
    Root((Root))
    Root --> Client_Side
    Root --> Sever_side
    Root --> wiki
```
<details>
<summary>📁 Client-Side/</summary>

```mermaid
flowchart TD
    Client_Side --> .dockerignore
    Client_Side --> .github
    Client_Side --> .gitignore
    Client_Side --> dist
    Client_Side --> docker_compose.yml
    Client_Side --> Dockerfile
    Client_Side --> index.html
    Client_Side --> nginx.conf
    Client_Side --> node_modules
    Client_Side --> package_lock.json
    Client_Side --> package.json
    Client_Side --> public
    Client_Side --> src
    Client_Side --> tsconfig.json
    Client_Side --> vite.config.ts
    Client_Side --> webpack.config.ts
    Client_Side --> webpackdev.config.ts
```
</details>

<details>
<summary>📁 Sever-side/</summary>

```mermaid
flowchart TD
    Sever_side --> .env
    Sever_side --> dist
    Sever_side --> Dockerfile
    Sever_side --> node_modules
    Sever_side --> package_lock.json
    Sever_side --> package.json
    Sever_side --> src
    Sever_side --> tsconfig.json
    Sever_side --> views
```
</details>

<details>
<summary>📁 wiki/</summary>

```mermaid
flowchart TD
    wiki --> Structure.md
```
</details>

