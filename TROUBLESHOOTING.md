# Troubleshooting & Common Issues Guide

This guide covers the top errors developers encounter when running the companion project and their immediate 1-line fixes.

---

### 1. `java.lang.UnsupportedClassVersionError: class file version 65.0`
* **Cause:** The project requires **Java 21** (class version 65). Your local terminal is likely using Java 17 or Java 11.
* **Fix:**
  Check your current version:
  ```bash
  java -version
  ```
  Switch your environment to Java 21 (using `sdkman` or `jEnv`):
  ```bash
  sdk use java 21.0.4-tem
  # or export JAVA_HOME to your Java 21 path
  export JAVA_HOME=$(/usr/libexec/java_home -v 21)
  ```

---

### 2. `Bind for 0.0.0.0:5432 failed: port is already allocated`
* **Cause:** You already have a local PostgreSQL instance running on your machine occupying port `5432`.
* **Fix:**
  Either stop your local PostgreSQL:
  ```bash
  # On macOS:
  brew services stop postgresql
  # On Linux:
  sudo systemctl stop postgresql
  ```
  Or change the external port mapping in `docker-compose.yml`:
  ```yaml
  ports:
    - "5433:5432" # Map external 5433 to container 5432
  ```
  And update `application.yml`:
  ```yaml
  spring:
    datasource:
      url: jdbc:postgresql://localhost:5433/enterprise_ai_db
  ```

---

### 3. `org.postgresql.util.PSQLException: ERROR: type "vector" does not exist`
* **Cause:** The PostgreSQL container started, but the `pgvector` extension was not enabled in the database.
* **Fix:**
  Run this one-liner to manually activate the extension inside the container:
  ```bash
  docker exec -it enterprise-pgvector-db psql -U postgres -d enterprise_ai_db -c "CREATE EXTENSION IF NOT EXISTS vector;"
  ```

---

### 4. `401 Unauthorized` or `Invalid API Key` from OpenAI
* **Cause:** The `OPENAI_API_KEY` environment variable is either unset or expired.
* **Fix:**
  Set the key in your terminal before running Maven:
  ```bash
  export OPENAI_API_KEY="sk-proj-your-actual-api-key-here"
  mvn spring-boot:run
  ```
  *Alternative (Free / Local with Ollama):* If you prefer not to pay for OpenAI, change the starter to Ollama in `pom.xml` (`spring-ai-ollama-spring-boot-starter`) and run `ollama run llama3` locally for \$0 cost.

---

### 5. `Could not resolve dependencies ... spring-ai-bom`
* **Cause:** Spring AI releases reside in the Spring Milestone and Snapshot repositories, which must be declared in Maven.
* **Fix:**
  Ensure the following repository block is present in your `pom.xml` (already included in our starter `pom.xml`):
  ```xml
  <repositories>
      <repository>
          <id>spring-milestones</id>
          <name>Spring Milestones</name>
          <url>https://repo.spring.io/milestone</url>
      </repository>
  </repositories>
  ```
  Then run Maven with update-snapshots:
  ```bash
  ./mvnw clean install -U
  ```

---

### 6. Where to Ask for Help
If you encounter an issue not listed here:
1. Open an issue on our reader GitHub repository.
2. Email the author support address provided with your Gumroad/Leanpub receipt.
All issues are reviewed and resolved promptly.
