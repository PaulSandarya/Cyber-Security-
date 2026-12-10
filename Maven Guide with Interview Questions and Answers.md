# Maven Guide with Interview Questions and Answers

*A practical guide to Apache Maven for Java developers and QA/automation engineers, followed by interview questions with model answers.*

## 1. What is Maven?

Apache Maven is a build automation and dependency management tool, mainly used for Java projects. You describe your project in one file, `pom.xml` (Project Object Model), and Maven handles compiling, testing, packaging, dependency download and more using conventions rather than custom scripts.

**Why teams use it**

- Standard project structure, so any developer can open any Maven project and know where things are.
- Automatic download of libraries (and their dependencies) from repositories.
- A fixed build lifecycle (compile, test, package, install, deploy).
- Huge plugin ecosystem (Surefire for tests, Shade/Assembly for fat JARs, Checkstyle, JaCoCo, etc.).
- Works well with CI/CD tools such as Jenkins and GitHub Actions.

## 2. Installation and Setup

1. Install a JDK (11, 17 or 21) and set `JAVA_HOME`.
2. Download Maven from maven.apache.org, extract it, and add its `bin` folder to `PATH`.
3. Verify with `mvn -version`.

The local repository lives at `~/.m2/repository`. Global and user settings (proxies, mirrors, credentials) live in `~/.m2/settings.xml`.

## 3. Standard Directory Layout

```
my-app/
├── pom.xml
├── src/
│   ├── main/java          (application code)
│   ├── main/resources     (config files)
│   ├── test/java          (test code)
│   └── test/resources
└── target/                (build output, generated)
```

## 4. The POM File

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <junit.version>5.10.2</junit.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>${junit.version}</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
      </plugin>
    </plugins>
  </build>
</project>
```

**Coordinates** uniquely identify an artifact: `groupId` (organisation), `artifactId` (project name), `version`, and optionally `packaging` and `classifier`.

## 5. Build Lifecycle, Phases and Goals

Maven has three built-in lifecycles: **clean**, **default** (build) and **site**.

Key phases of the default lifecycle, in order:

| Phase | Purpose |
| --- | --- |
| validate | Check the project is correct and info is available |
| compile | Compile main source code |
| test | Run unit tests |
| package | Create JAR/WAR |
| verify | Run integration checks |
| install | Copy artifact to local `~/.m2` repository |
| deploy | Upload artifact to a remote repository |

Running a phase runs every phase before it. A **goal** is a specific task provided by a plugin, written `plugin:goal`, for example `compiler:compile` or `surefire:test`. Phases are bound to goals by default depending on the packaging type.

## 6. Essential Commands

| Command | What it does |
| --- | --- |
| `mvn clean` | Delete the `target` folder |
| `mvn compile` | Compile main code |
| `mvn test` | Compile and run tests |
| `mvn package` | Build the JAR/WAR |
| `mvn clean install` | Clean build and install to local repo |
| `mvn clean install -DskipTests` | Build but skip running tests |
| `mvn -Dmaven.test.skip=true install` | Skip compiling and running tests |
| `mvn test -Dtest=LoginTest` | Run one test class |
| `mvn dependency:tree` | Show the dependency tree |
| `mvn dependency:analyze` | Find unused or undeclared dependencies |
| `mvn -P qa test` | Activate the profile named `qa` |
| `mvn -o package` | Offline mode |
| `mvn -U clean install` | Force update of snapshots |
| `mvn help:effective-pom` | Show the final merged POM |

## 7. Dependency Management

**Scopes**

- `compile` (default): available everywhere, packaged.
- `provided`: needed to compile, supplied at runtime by the container (e.g. Servlet API).
- `runtime`: not needed to compile, needed to run (e.g. JDBC driver).
- `test`: only for test compilation and execution.
- `system`: like provided but from a local path (avoid).
- `import`: used inside `dependencyManagement` to import a BOM.

**Transitive dependencies**: if A depends on B and B depends on C, Maven brings C automatically. Use `<exclusions>` to remove an unwanted one.

**dependencyManagement**: declares versions centrally (usually in a parent POM) without adding the dependency to every child. Children then declare the dependency without a version.

**Conflict resolution**: Maven uses *nearest definition wins*; if two paths are the same depth, the first declared wins.

## 8. Repositories

- **Local**: `~/.m2/repository`, a cache on your machine.
- **Central**: the default public repository (repo.maven.apache.org).
- **Remote/private**: company repositories such as Nexus or Artifactory, configured in `pom.xml` or `settings.xml` (often as a mirror).

Resolution order: local, then remote repositories.

## 9. Plugins Worth Knowing

- **maven-compiler-plugin**: compiles Java.
- **maven-surefire-plugin**: runs unit tests.
- **maven-failsafe-plugin**: runs integration tests (`*IT.java`) in the `verify` phase.
- **maven-jar-plugin / maven-war-plugin**: package artifacts.
- **maven-shade-plugin**: builds an executable "fat" JAR.
- **maven-release-plugin**: automates versioned releases.
- **jacoco-maven-plugin**: code coverage.
- **maven-checkstyle-plugin / spotbugs-maven-plugin**: code quality.

## 10. Profiles and Properties

Profiles let you change build behaviour per environment.

```xml
<profiles>
  <profile>
    <id>qa</id>
    <properties>
      <env>qa</env>
    </properties>
  </profile>
</profiles>
```

Run with `mvn test -Pqa`. Profiles can also activate automatically by JDK version, OS, property or file existence.

## 11. Multi-Module Projects and Inheritance

A parent POM with `<packaging>pom</packaging>` lists `<modules>`. Child modules inherit dependencies, plugins and properties from the parent. Building the parent from its folder builds all modules in the correct order (the *reactor* decides the order from inter-module dependencies).

Useful flags: `-pl module-a` (build only that module), `-am` (also build the modules it depends on), `-T 4` (parallel build with 4 threads).

## 12. Best Practices

- Pin plugin versions; do not rely on defaults.
- Manage versions centrally with `dependencyManagement` or a BOM.
- Never commit the `target` folder.
- Keep unit tests (Surefire) and integration tests (Failsafe) separate.
- Use properties for versions that repeat.
- Run `mvn dependency:tree` when you hit version conflicts.
- Avoid `system` scope and hard-coded local paths.
- Do not store passwords in `pom.xml`; use `settings.xml` or CI secrets.

## 13. Common Problems and Fixes

| Problem | Likely fix |
| --- | --- |
| `Could not resolve dependencies` | Check version/coordinates, network, mirror settings; try `mvn -U` |
| `Source option 5 is no longer supported` | Set `maven.compiler.source/target` (or `release`) |
| Corrupt jar in `.m2` | Delete that artifact folder and rebuild |
| `ClassNotFoundException` at runtime | Scope is wrong (e.g. `provided`) or a transitive dependency was excluded |
| `NoSuchMethodError` | Version conflict; inspect `dependency:tree` |
| Tests not running | Check naming (`*Test`, `Test*`, `*Tests`) and Surefire version |

## 14. Interview Questions and Answers

**Q1. What is Maven and why use it?** Maven is a build and dependency management tool that uses a declarative `pom.xml` and convention over configuration. It standardises project structure, automates dependency download, and provides a repeatable build lifecycle.

**Q2. What is a POM?** The Project Object Model is an XML file describing the project: coordinates, dependencies, plugins, properties, profiles and build configuration.

**Q3. What are Maven coordinates?** `groupId`, `artifactId` and `version` (plus optional `packaging` and `classifier`). Together they uniquely identify an artifact in a repository.

**Q4. Explain the Maven build lifecycle.** There are three lifecycles: clean, default and site. The default lifecycle has phases such as validate, compile, test, package, verify, install and deploy. Running a phase executes all earlier phases in order.

**Q5. Difference between a phase and a goal?** A phase is a stage in the lifecycle. A goal is a concrete task from a plugin. Goals are bound to phases; you can also run a goal directly, such as `mvn dependency:tree`.

**Q6. Difference between `mvn package`, `install` and `deploy`?** `package` builds the artifact into `target`. `install` additionally copies it into the local repository. `deploy` uploads it to a remote repository for others to use.

**Q7. What is the difference between `clean` and `install`?** `clean` belongs to the clean lifecycle and deletes `target`. `install` belongs to the default lifecycle. They are usually combined: `mvn clean install`.

**Q8. What are the dependency scopes?** `compile`, `provided`, `runtime`, `test`, `system` and `import`. Example: JUnit is `test`, Servlet API is `provided`, a JDBC driver is `runtime`.

**Q9. What are transitive dependencies and how do you exclude one?** These are dependencies of your dependencies, pulled in automatically. Exclude with an `<exclusions>` block inside the dependency declaration.

**Q10. How does Maven resolve version conflicts?** Nearest definition wins (shortest path in the tree). If depths are equal, the first declaration wins. Declaring the version directly in your POM always overrides.

**Q11. What is `dependencyManagement` and how does it differ from `dependencies`?** `dependencyManagement` only declares versions and settings to be inherited; it does not add the dependency. `dependencies` actually adds it to the classpath.

**Q12. What are local, central and remote repositories?** Local is the cache in `~/.m2`. Central is the public default. Remote repositories are private or third-party servers such as Nexus or Artifactory.

**Q13. What is a SNAPSHOT version?** A development version that can change. Maven re-checks remote repositories for newer snapshot builds (daily by default, or immediately with `-U`). Release versions are immutable.

**Q14. What is a Maven profile and when would you use one?** A profile customises the build for a situation, such as different environments (dev, qa, prod), test suites or JDKs. Activate with `-P`, or automatically via activation conditions.

**Q15. What is the difference between Surefire and Failsafe?** Surefire runs unit tests in the `test` phase and fails the build immediately. Failsafe runs integration tests in `integration-test` and `verify`, allowing cleanup in `post-integration-test` before failing.

**Q16. How do you skip tests?** `-DskipTests` compiles tests but does not run them. `-Dmaven.test.skip=true` neither compiles nor runs them.

**Q17. How do you run a specific test or test suite?** `mvn test -Dtest=ClassName` or `-Dtest=ClassName#method`. For TestNG suites, configure `suiteXmlFiles` in Surefire and pass the file via a property.

**Q18. What is a multi-module project?** A parent POM with `packaging` set to `pom` that aggregates child modules. Children inherit configuration, and the reactor builds them in dependency order.

**Q19. Difference between inheritance and aggregation?** Inheritance (`<parent>`) shares configuration from parent to child. Aggregation (`<modules>`) lets one command build several projects. They often occur together but are independent.

**Q20. What is a BOM?** A Bill of Materials is a POM that only manages dependency versions, imported with scope `import` in `dependencyManagement`. Spring Boot's BOM is a common example.

**Q21. How do you create an executable JAR?** Use the Shade plugin or the Spring Boot Maven plugin, or Assembly with `jar-with-dependencies`, and set the `Main-Class` in the manifest.

**Q22. How do you debug dependency problems?** Run `mvn dependency:tree` (optionally with `-Dverbose`), `mvn dependency:analyze`, and `mvn help:effective-pom`.

**Q23. What is `settings.xml`?** A configuration file for user or global settings that should not live in the project: mirrors, proxies, server credentials and active profiles.

**Q24. What is the Maven Wrapper?** `mvnw` scripts plus a small config file that download and use a specific Maven version, so everyone and CI use the same version without installing Maven.

**Q25. Maven vs Gradle?** Maven is XML-based, convention-driven and very predictable. Gradle uses a Groovy/Kotlin DSL, is more flexible and often faster due to incremental builds and caching. Maven is simpler to read and standardise; Gradle is easier to customise.

## 15. Quick Revision Checklist

- Know the lifecycle order and what each phase does.
- Be able to read and write a basic `pom.xml` from memory.
- Explain scopes, transitive dependencies and conflict resolution.
- Know the 8 to 10 commands above, especially `dependency:tree`.
- Be ready to explain profiles, multi-module builds and Surefire vs Failsafe.
