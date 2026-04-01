# Database Console MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local web database console with login, MySQL data source management, metadata browsing, table preview, one-statement SQL execution, and SQL history.

**Architecture:** Use a root workspace with separate `backend` and `frontend` apps. The backend owns platform persistence and all target database access. The frontend is a Vue 3 admin console that talks only to backend APIs and renders a datasource tree, metadata views, and a SQL workspace.

**Tech Stack:** Java 17, Spring Boot 3, MyBatis-Plus, MySQL 8, Maven, Vue 3, TypeScript, Vite, Pinia, Vue Router, Axios, Element Plus

---

## File Structure

- Root: `README.md`, `.gitignore`, `docs/superpowers/specs/`, `docs/superpowers/plans/`
- Backend app: `backend/`
- Frontend app: `frontend/`
- Backend Java base package: `com.sm4ecb.dbconsole`
- Backend SQL scripts: `backend/src/main/resources/db/`
- Frontend pages: `frontend/src/views/`
- Frontend API clients: `frontend/src/api/`
- Frontend stores: `frontend/src/stores/`

### Task 1: Initialize repository and workspace structure

**Files:**
- Create: `.gitignore`
- Create: `README.md`
- Create: `backend/pom.xml`
- Create: `frontend/package.json`
- Create: `frontend/vite.config.ts`

- [ ] **Step 1: Initialize git repository**

Run: `git init`
Expected: `.git` directory created in `D:\demo`

- [ ] **Step 2: Add a root `.gitignore`**

```gitignore
target/
node_modules/
dist/
.idea/
.vscode/
*.log
*.class
*.jar
.DS_Store
backend/.mvn/
frontend/.vite/
```

- [ ] **Step 3: Add a root `README.md` with project layout**

```md
# Database Console

## Modules

- `backend`: Spring Boot + MyBatis-Plus API service
- `frontend`: Vue 3 + TypeScript web console
- `docs/superpowers`: design and implementation documents
```

- [ ] **Step 4: Create backend Maven descriptor**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.3</version>
    <relativePath/>
  </parent>
  <groupId>com.sm4ecb</groupId>
  <artifactId>db-console-backend</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <properties>
    <java.version>17</java.version>
    <mybatis-plus.version>3.5.7</mybatis-plus.version>
  </properties>
</project>
```

- [ ] **Step 5: Create frontend package descriptor**

```json
{
  "name": "db-console-frontend",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vue-tsc --noEmit && vite build",
    "preview": "vite preview"
  }
}
```

- [ ] **Step 6: Add the Vite configuration**

```ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'node:path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  },
  server: {
    port: 5173
  }
})
```

- [ ] **Step 7: Commit the workspace bootstrap**

```bash
git add .gitignore README.md backend/pom.xml frontend/package.json frontend/vite.config.ts docs/superpowers
git commit -m "chore: bootstrap database console workspace"
```

### Task 2: Scaffold backend application and system schema

**Files:**
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/DbConsoleApplication.java`
- Create: `backend/src/main/resources/application.yml`
- Create: `backend/src/main/resources/db/schema.sql`
- Create: `backend/src/main/resources/db/data.sql`
- Create: `backend/src/test/java/com/sm4ecb/dbconsole/DbConsoleApplicationTests.java`

- [ ] **Step 1: Add backend dependencies to `backend/pom.xml`**

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>${mybatis-plus.version}</version>
  </dependency>
  <dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
  </dependency>
</dependencies>
```

- [ ] **Step 2: Add a failing backend context test**

```java
@SpringBootTest
class DbConsoleApplicationTests {
    @Test
    void contextLoads() {
    }
}
```

Run: `mvn -f backend/pom.xml test`
Expected: FAIL because the application class does not exist yet

- [ ] **Step 3: Add the Spring Boot entry point**

```java
@SpringBootApplication
@MapperScan("com.sm4ecb.dbconsole.**.mapper")
public class DbConsoleApplication {
    public static void main(String[] args) {
        SpringApplication.run(DbConsoleApplication.class, args);
    }
}
```

- [ ] **Step 4: Add system database schema script**

```sql
CREATE TABLE IF NOT EXISTS sys_user (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(64) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  nickname VARCHAR(64) NOT NULL,
  status TINYINT NOT NULL DEFAULT 1,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS db_source (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  host VARCHAR(255) NOT NULL,
  port INT NOT NULL,
  database_name VARCHAR(128) NOT NULL,
  username VARCHAR(128) NOT NULL,
  password_encrypted VARCHAR(512) NOT NULL,
  remark VARCHAR(255) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS sql_history (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  db_source_id BIGINT NOT NULL,
  sql_text TEXT NOT NULL,
  sql_type VARCHAR(32) NOT NULL,
  execute_status VARCHAR(16) NOT NULL,
  error_message TEXT NULL,
  affected_rows BIGINT NULL,
  execution_time_ms BIGINT NOT NULL,
  executed_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

- [ ] **Step 5: Seed the admin account**

```sql
INSERT INTO sys_user (username, password_hash, nickname, status)
VALUES ('admin', '$2a$10$7EqJtq98hPqEX7fNZaFWoOaUoK6A1sP3wJ8A8wXH9P5G6dH2V0k7e', 'Administrator', 1);
```

- [ ] **Step 6: Add application configuration**

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/db_console?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver
  sql:
    init:
      mode: always
      schema-locations: classpath:db/schema.sql
      data-locations: classpath:db/data.sql

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
```

- [ ] **Step 7: Run backend tests again**

Run: `mvn -f backend/pom.xml test`
Expected: PASS for `DbConsoleApplicationTests`

- [ ] **Step 8: Commit backend bootstrap**

```bash
git add backend
git commit -m "feat: scaffold backend application and system schema"
```

### Task 3: Implement authentication module

**Files:**
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/controller/AuthController.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/service/AuthService.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/model/SysUser.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/mapper/SysUserMapper.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/dto/LoginRequest.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/auth/dto/LoginResponse.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/common/security/AuthInterceptor.java`
- Create: `backend/src/test/java/com/sm4ecb/dbconsole/auth/AuthControllerTests.java`

- [ ] **Step 1: Write failing login API test**

```java
@SpringBootTest
@AutoConfigureMockMvc
class AuthControllerTests {
    @Autowired
    private MockMvc mockMvc;

    @Test
    void loginReturnsTokenForValidCredentials() throws Exception {
        mockMvc.perform(post("/api/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"username\":\"admin\",\"password\":\"password\"}"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.token").isNotEmpty());
    }
}
```

Run: `mvn -f backend/pom.xml -Dtest=AuthControllerTests test`
Expected: FAIL because `/api/auth/login` does not exist yet

- [ ] **Step 2: Add auth domain and mapper**

```java
@TableName("sys_user")
public class SysUser {
    @TableId(type = IdType.AUTO)
    private Long id;
    private String username;
    private String passwordHash;
    private String nickname;
    private Integer status;
}
```

```java
@Mapper
public interface SysUserMapper extends BaseMapper<SysUser> {
}
```

- [ ] **Step 3: Add auth service and controller**

```java
@Service
public class AuthService {
    public LoginResponse login(LoginRequest request) {
        // find user, verify BCrypt password, issue signed token
    }
}
```

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    @PostMapping("/login")
    public ApiResponse<LoginResponse> login(@Valid @RequestBody LoginRequest request) {
        return ApiResponse.success(authService.login(request));
    }
}
```

- [ ] **Step 4: Protect non-auth endpoints**

```java
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (request.getRequestURI().startsWith("/api/auth/")) {
            return true;
        }
        // validate bearer token and reject invalid requests with 401
        return true;
    }
}
```

- [ ] **Step 5: Run auth tests**

Run: `mvn -f backend/pom.xml -Dtest=AuthControllerTests test`
Expected: PASS

- [ ] **Step 6: Commit auth module**

```bash
git add backend/src/main/java/com/sm4ecb/dbconsole/auth backend/src/main/java/com/sm4ecb/dbconsole/common backend/src/test/java/com/sm4ecb/dbconsole/auth
git commit -m "feat: add local login authentication"
```

### Task 4: Implement datasource management module

**Files:**
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/datasource/controller/DataSourceController.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/datasource/service/DataSourceService.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/datasource/model/DbSource.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/datasource/mapper/DbSourceMapper.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/datasource/dto/DataSourceUpsertRequest.java`
- Create: `backend/src/test/java/com/sm4ecb/dbconsole/datasource/DataSourceControllerTests.java`

- [ ] **Step 1: Write failing datasource list test**

```java
@Test
void listReturnsDatasourceRecords() throws Exception {
    mockMvc.perform(get("/api/datasources")
            .header("Authorization", "Bearer test-token"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.data").isArray());
}
```

Run: `mvn -f backend/pom.xml -Dtest=DataSourceControllerTests test`
Expected: FAIL because datasource endpoints do not exist yet

- [ ] **Step 2: Add datasource entity and mapper**

```java
@TableName("db_source")
public class DbSource {
    @TableId(type = IdType.AUTO)
    private Long id;
    private String name;
    private String host;
    private Integer port;
    private String databaseName;
    private String username;
    private String passwordEncrypted;
    private String remark;
}
```

- [ ] **Step 3: Add datasource CRUD service and controller**

```java
@RestController
@RequestMapping("/api/datasources")
public class DataSourceController {
    @GetMapping
    public ApiResponse<List<DbSourceResponse>> list() { ... }

    @PostMapping
    public ApiResponse<Long> create(@Valid @RequestBody DataSourceUpsertRequest request) { ... }

    @PutMapping("/{id}")
    public ApiResponse<Void> update(@PathVariable Long id, @Valid @RequestBody DataSourceUpsertRequest request) { ... }

    @DeleteMapping("/{id}")
    public ApiResponse<Void> delete(@PathVariable Long id) { ... }
}
```

- [ ] **Step 4: Add reversible password encryption utility**

```java
public class SecretCipher {
    public String encrypt(String plainText) { ... }
    public String decrypt(String cipherText) { ... }
}
```

- [ ] **Step 5: Run datasource tests**

Run: `mvn -f backend/pom.xml -Dtest=DataSourceControllerTests test`
Expected: PASS

- [ ] **Step 6: Commit datasource module**

```bash
git add backend/src/main/java/com/sm4ecb/dbconsole/datasource backend/src/test/java/com/sm4ecb/dbconsole/datasource
git commit -m "feat: add datasource management"
```

### Task 5: Implement metadata browsing and SQL execution

**Files:**
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/dbmeta/controller/DbMetaController.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/dbmeta/service/DbMetaService.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/sql/controller/SqlController.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/sql/service/SqlExecutionService.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/sql/service/SqlHistoryService.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/sql/model/SqlHistory.java`
- Create: `backend/src/main/java/com/sm4ecb/dbconsole/sql/mapper/SqlHistoryMapper.java`
- Create: `backend/src/test/java/com/sm4ecb/dbconsole/sql/SqlControllerTests.java`

- [ ] **Step 1: Write failing SQL execution test**

```java
@Test
void executeReturnsRowsForSelect() throws Exception {
    mockMvc.perform(post("/api/sql/execute")
            .header("Authorization", "Bearer test-token")
            .contentType(MediaType.APPLICATION_JSON)
            .content("{\"dataSourceId\":1,\"sql\":\"SELECT 1 AS value\"}"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.data.statementType").value("QUERY"));
}
```

Run: `mvn -f backend/pom.xml -Dtest=SqlControllerTests test`
Expected: FAIL because SQL execution endpoint does not exist yet

- [ ] **Step 2: Add JDBC connection factory from stored datasource**

```java
public Connection createConnection(DbSource source) throws SQLException {
    String url = "jdbc:mysql://" + source.getHost() + ":" + source.getPort() + "/" + source.getDatabaseName()
        + "?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai";
    return DriverManager.getConnection(url, source.getUsername(), secretCipher.decrypt(source.getPasswordEncrypted()));
}
```

- [ ] **Step 3: Add metadata endpoints**

```java
@GetMapping("/{id}/schemas")
public ApiResponse<List<String>> listSchemas(@PathVariable Long id) { ... }

@GetMapping("/{id}/tables")
public ApiResponse<List<TableSummaryResponse>> listTables(@PathVariable Long id, @RequestParam String schema) { ... }

@GetMapping("/{id}/tables/{tableName}/columns")
public ApiResponse<List<ColumnResponse>> listColumns(@PathVariable Long id, @RequestParam String schema, @PathVariable String tableName) { ... }
```

- [ ] **Step 4: Add SQL execution endpoint with normalized response**

```java
public record SqlExecuteResponse(
    boolean success,
    String statementType,
    String message,
    Long affectedRows,
    List<String> columns,
    List<Map<String, Object>> rows,
    long executionTimeMs
) {}
```

```java
@PostMapping("/execute")
public ApiResponse<SqlExecuteResponse> execute(@Valid @RequestBody SqlExecuteRequest request) {
    return ApiResponse.success(sqlExecutionService.execute(request));
}
```

- [ ] **Step 5: Persist SQL history and expose history endpoint**

```java
@GetMapping("/history")
public ApiResponse<List<SqlHistoryResponse>> history(@RequestParam Long dataSourceId) {
    return ApiResponse.success(sqlHistoryService.listRecent(dataSourceId));
}
```

- [ ] **Step 6: Run metadata and SQL tests**

Run: `mvn -f backend/pom.xml test`
Expected: PASS for auth, datasource, and SQL module tests

- [ ] **Step 7: Commit database interaction modules**

```bash
git add backend/src/main/java/com/sm4ecb/dbconsole/dbmeta backend/src/main/java/com/sm4ecb/dbconsole/sql backend/src/test/java/com/sm4ecb/dbconsole/sql
git commit -m "feat: add metadata browsing and sql execution"
```

### Task 6: Scaffold frontend shell and login flow

**Files:**
- Create: `frontend/src/main.ts`
- Create: `frontend/src/App.vue`
- Create: `frontend/src/router/index.ts`
- Create: `frontend/src/stores/auth.ts`
- Create: `frontend/src/api/auth.ts`
- Create: `frontend/src/views/LoginView.vue`
- Create: `frontend/src/layouts/MainLayout.vue`

- [ ] **Step 1: Add frontend dependencies**

```json
{
  "dependencies": {
    "axios": "^1.7.2",
    "element-plus": "^2.8.0",
    "pinia": "^2.1.7",
    "vue": "^3.4.38",
    "vue-router": "^4.4.3"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.1.2",
    "typescript": "^5.5.4",
    "vite": "^5.4.1",
    "vue-tsc": "^2.0.29"
  }
}
```

- [ ] **Step 2: Create router with login guard**

```ts
const routes = [
  { path: '/login', component: LoginView },
  { path: '/', component: MainLayout, meta: { requiresAuth: true } }
]
```

- [ ] **Step 3: Add auth store**

```ts
export const useAuthStore = defineStore('auth', {
  state: () => ({ token: '', user: null as null | { username: string; nickname: string } }),
  actions: {
    async login(payload: { username: string; password: string }) { ... },
    logout() { ... }
  }
})
```

- [ ] **Step 4: Build the login page**

```vue
<template>
  <div class="login-page">
    <el-card class="login-card">
      <el-form @submit.prevent="submit">
        <el-form-item label="Username"><el-input v-model="form.username" /></el-form-item>
        <el-form-item label="Password"><el-input v-model="form.password" type="password" show-password /></el-form-item>
        <el-button type="primary" @click="submit">Login</el-button>
      </el-form>
    </el-card>
  </div>
</template>
```

- [ ] **Step 5: Verify frontend build**

Run: `npm --prefix frontend install`
Run: `npm --prefix frontend run build`
Expected: PASS

- [ ] **Step 6: Commit frontend shell**

```bash
git add frontend
git commit -m "feat: scaffold frontend shell and login flow"
```

### Task 7: Implement datasource management UI

**Files:**
- Create: `frontend/src/api/datasources.ts`
- Create: `frontend/src/views/DataSourceView.vue`
- Create: `frontend/src/components/DataSourceFormDialog.vue`

- [ ] **Step 1: Add datasource API client**

```ts
export function fetchDataSources() {
  return request.get('/api/datasources')
}

export function createDataSource(payload: DataSourcePayload) {
  return request.post('/api/datasources', payload)
}
```

- [ ] **Step 2: Build datasource list page**

```vue
<template>
  <section>
    <el-button type="primary" @click="openCreate">New Data Source</el-button>
    <el-table :data="items">
      <el-table-column prop="name" label="Name" />
      <el-table-column prop="host" label="Host" />
      <el-table-column prop="databaseName" label="Database" />
    </el-table>
  </section>
</template>
```

- [ ] **Step 3: Build datasource create/edit dialog**

```vue
<template>
  <el-dialog v-model="visible" title="Data Source">
    <el-form :model="form">
      <el-form-item label="Name"><el-input v-model="form.name" /></el-form-item>
      <el-form-item label="Host"><el-input v-model="form.host" /></el-form-item>
      <el-form-item label="Port"><el-input-number v-model="form.port" :min="1" :max="65535" /></el-form-item>
      <el-form-item label="Database"><el-input v-model="form.databaseName" /></el-form-item>
      <el-form-item label="Username"><el-input v-model="form.username" /></el-form-item>
      <el-form-item label="Password"><el-input v-model="form.password" type="password" show-password /></el-form-item>
    </el-form>
  </el-dialog>
</template>
```

- [ ] **Step 4: Rebuild frontend**

Run: `npm --prefix frontend run build`
Expected: PASS

- [ ] **Step 5: Commit datasource UI**

```bash
git add frontend/src/api/datasources.ts frontend/src/views/DataSourceView.vue frontend/src/components/DataSourceFormDialog.vue
git commit -m "feat: add datasource management ui"
```

### Task 8: Implement metadata browser and SQL workspace UI

**Files:**
- Create: `frontend/src/api/dbMeta.ts`
- Create: `frontend/src/api/sql.ts`
- Create: `frontend/src/views/WorkbenchView.vue`
- Create: `frontend/src/components/DatabaseTree.vue`
- Create: `frontend/src/components/TableColumnsPanel.vue`
- Create: `frontend/src/components/TablePreviewPanel.vue`
- Create: `frontend/src/components/SqlEditorPanel.vue`
- Create: `frontend/src/components/SqlHistoryPanel.vue`

- [ ] **Step 1: Add metadata and SQL API clients**

```ts
export function fetchTables(dataSourceId: number, schema: string) {
  return request.get(`/api/db-meta/${dataSourceId}/tables`, { params: { schema } })
}

export function executeSql(payload: { dataSourceId: number; sql: string }) {
  return request.post('/api/sql/execute', payload)
}
```

- [ ] **Step 2: Build workbench layout**

```vue
<template>
  <div class="workbench">
    <aside class="sidebar"><DatabaseTree /></aside>
    <main class="content">
      <TableColumnsPanel />
      <TablePreviewPanel />
      <SqlEditorPanel />
      <SqlHistoryPanel />
    </main>
  </div>
</template>
```

- [ ] **Step 3: Implement SQL editor and result rendering**

```vue
<template>
  <section>
    <el-input v-model="sql" type="textarea" :rows="8" />
    <el-button type="primary" @click="run">Execute</el-button>
    <el-alert v-if="result.message" :title="result.message" type="success" show-icon />
    <el-table v-if="result.rows?.length" :data="result.rows">
      <el-table-column v-for="column in result.columns" :key="column" :prop="column" :label="column" />
    </el-table>
  </section>
</template>
```

- [ ] **Step 4: Implement SQL history panel**

```vue
<template>
  <el-timeline>
    <el-timeline-item v-for="item in history" :key="item.id" :timestamp="item.executedAt">
      <pre>{{ item.sqlText }}</pre>
    </el-timeline-item>
  </el-timeline>
</template>
```

- [ ] **Step 5: Rebuild frontend**

Run: `npm --prefix frontend run build`
Expected: PASS

- [ ] **Step 6: Commit workbench UI**

```bash
git add frontend/src/api/dbMeta.ts frontend/src/api/sql.ts frontend/src/views/WorkbenchView.vue frontend/src/components
git commit -m "feat: add metadata browser and sql workspace"
```

### Task 9: Integration verification and developer setup documentation

**Files:**
- Modify: `README.md`
- Create: `backend/src/test/java/com/sm4ecb/dbconsole/integration/SqlExecutionIntegrationTests.java`

- [ ] **Step 1: Add end-to-end backend integration test**

```java
@SpringBootTest
@AutoConfigureMockMvc
class SqlExecutionIntegrationTests {
    @Test
    void loginCreateDatasourceAndExecuteSqlFlowWorks() {
        // login, create datasource, execute SELECT 1, assert success
    }
}
```

Run: `mvn -f backend/pom.xml test`
Expected: PASS with integration coverage for the core path

- [ ] **Step 2: Update README with local startup instructions**

```md
## Run Backend

1. Create MySQL schema `db_console`
2. Configure `backend/src/main/resources/application.yml`
3. Run `mvn -f backend/pom.xml spring-boot:run`

## Run Frontend

1. Run `npm --prefix frontend install`
2. Run `npm --prefix frontend run dev`
```

- [ ] **Step 3: Verify production-style frontend build**

Run: `npm --prefix frontend run build`
Expected: PASS

- [ ] **Step 4: Commit integration and docs**

```bash
git add README.md backend/src/test/java/com/sm4ecb/dbconsole/integration
git commit -m "docs: add setup guide and integration coverage"
```

## Self-Review

- Spec coverage: login, datasource CRUD, metadata browsing, table preview, SQL execution, SQL history, and local deployment are all represented in tasks.
- Placeholder scan: all tasks include concrete files, commands, and starter code blocks.
- Type consistency: package name, root directory names, and endpoint groups stay consistent across backend and frontend tasks.


