<!-- @guidance:
Generate or update the content as follows.  
**Important:** If any section or content already exists, update it with the latest and most accurate information instead of duplicating or skipping it.
1. **Project Title and Overview:**  
   - Provide the project name and a brief description of its purpose and main features.
   - If a title or overview already exists, update it to ensure accuracy and completeness.
2. **Module List:**  
   - Generate a table listing all modules in the project with the following columns:
     - **Name**: Display the module name as a clickable link in the format `[name]([artifactId]/)`. Obtain `[name]` and `[artifactId]` from the module's `pom.xml` file.
     - **Description**: Provide a comprehensive description for each module, using content from `[module_dir]/src/site/markdown/index.md`.
   - If a module list already exists, update it to reflect any new, removed, or changed modules and descriptions.
3. **Project Structure:**  
   - Create a project structure overview based on the `.puml` files provided.
   - Do not include file names in the description.
   - Use the project structure diagram at `./images/project-structure.png` (`src/site/puml/project-structure.puml`).
   - Include this image in the section to visually represent the project structure.
   - If a project structure section already exists, update it with the latest diagram and description.
4. **Installation Instructions:**  
   - Describe how to clone the repository and build the project using Maven.
   - Include prerequisites such as Java version and build tools.
   - If installation instructions already exist, update them for accuracy and completeness.
5. **Usage:**  
   - Explain how to run or use the project and its modules.
   - Provide example commands or code snippets if applicable.
   - If a usage section already exists, update it with the latest information and examples.
6. **Troubleshooting and Debugging:**
   - Explain how to configure application logging for diagnostic and troubleshooting purposes using SLF4J SimpleLogger.
   - Describe how to adjust logging levels by creating or modifying a simplelogger.properties file in the classpath, or by overriding properties via JVM system flags at runtime.
   - Provide a clear example configuration snippet of simplelogger.properties showing how to:
        - Enable debug/trace logging globally or for specific package prefixes (e.g., org.slf4j.simpleLogger.log.org.machanism=debug).
        - Redirect log outputs to standard output (System.out), standard error (System.err), or a dedicated log file path.
        - Customize format layouts (e.g., toggling thread names, log levels in brackets, package name shortening, and date-time formatting).
   - Detail how to pass these configurations as command-line parameters when executing jar files (e.g., java -Dorg.slf4j.simpleLogger.defaultLogLevel=debug -jar ...).
   - If a troubleshooting and debugging section already exists, update it with the latest logging properties, configurations, and commands.
7. **Contributing:**  
   - Outline guidelines for contributing to the project, including code style, pull request process, and issue reporting.
   - If a contributing section already exists, update it to reflect current guidelines.
8. **License:**  
   - State the project's license and provide a link to the license file: https://raw.githubusercontent.com/machanism-org/machai/refs/heads/main/LICENSE.txt.
   - If a license section already exists, update it to ensure it matches the current license.
9. **Contact and Support:**  
   - Include contact information or links for support and further questions.
   - If a contact or support section already exists, update it as needed.
**Formatting Requirements:**
- Do not use UTF symbols in the content.
- Use Markdown syntax for headings, lists, code blocks, and links).
- Ensure clarity and conciseness in each section.
- Organize the README for easy navigation and readability.
- If you use a relative path, make sure it will be valid after generating the project site.
-->

# Machai Project

Machai is a multi-module Java toolkit for GenAI-enabled developer automation. It provides provider-neutral GenAI access and embeddings, project-layout discovery, Bindex metadata and semantic library discovery, reusable MCP server infrastructure, Maven integrations, and Ghostwriter workflows for processing source code, tests, documentation, site content, configuration, diagrams, and other project files. Its Python wrapper also makes Ghostwriter workflows accessible to Python applications and command-line users.

Applications can use individual libraries directly, run repository automation through the CLI or Maven plugins, discover and register library metadata, or expose tools to MCP-compatible clients. The modules share common foundations so these workflows can be configured and reused across projects.

## Modules

| Name | Description |
| --- | --- |
| [Project Layout](project-layout/) | A Java library for describing and detecting conventional project directory layouts across Maven, Gradle, JavaScript/TypeScript, Python, and MS Access projects. It provides shared access to project metadata, modules, source, test and documentation roots, path utilities, and exclusion-aware filesystem traversal for build tools and repository automation. |
| [GenAI Client](genai-client/) | A provider-neutral Java library for integrating generative AI into Machai applications. It supports provider resolution, prompts and instructions, tool and resource registration, embeddings, usage tracking, and AI-powered workflows through a shared API. |
| [Machai MCP Server](machai-mcp-server/) | A reusable Java 17 Model Context Protocol server runtime that discovers and routes configured functional tools and prompts to MCP clients over STDIO or HTTP, including stateless and streamable HTTP transports. |
| [MCP Server Maven Plugin](mcp-server-maven-plugin/) | A Java 17 Maven plugin whose aggregator goals start the Machai MCP server in stateless or streamable HTTP mode. It supplies Maven project metadata, directory and port context, loads server configuration, registers configured tools, and exposes one server for a reactor build. |
| [Bindex Core](bindex-core/) | Core services for Bindex metadata retrieval, JSON registration and validation, classification, embeddings, MongoDB-backed persistence, semantic library recommendations, and AI-assisted project assembly. |
| [Ghostwriter](ghostwriter/) | An AI-powered project-wide processing engine and command-line tool for guidance-driven file processing and reusable Acts. It automates updates to source code, tests, documentation, site content, configuration, diagrams, and other project files. |
| [Ghostwriter-Py (mgw)](ghostwriter-py/) | A Python 3.9-or-newer API and CLI wrapper for Ghostwriter, bundling its Java runtime and starting JPype lazily after validating `JAVA_HOME`. Its `gw`, `gdp`, and `adw` operations cover CLI invocation, guidance processing, and Act execution; direct processor calls can resolve local JARs or Maven coordinates through `jgo`. |
| [GW Maven Plugin](gw-maven-plugin/) | The primary Maven adapter for Ghostwriter. Its goals run guidance-driven processing and named or prompt-based Acts on selected project files, supporting project-wide and per-module workflows, Maven settings integration, and Java class introspection. |
| [Ghostwriter MCP Server](gw-mcp-server/) | An executable Java 17 MCP server distribution combining Ghostwriter project-assistance workflows and Bindex metadata, registration, schema, and library-recommendation capabilities through the Machai MCP runtime over STDIO or HTTP. |
| [Bindex Maven Plugin](bindex-maven-plugin/) | A Maven plugin integrating Ghostwriter workflows with Bindex Core to generate and register metadata for Maven projects and reactor builds, with reactor-wide and per-module goals and shared workflow configuration. |
| [Bindex MCP Server](bindex-mcp-server/) | A standalone Java 17 MCP server distribution exposing Bindex Core through the Machai MCP runtime. It provides metadata retrieval, JSON validation and registration, schema access, and semantic library recommendations over STDIO or HTTP. |

## Project Structure

The project is organized as a Maven parent and eleven cooperating modules. Foundation libraries provide project-layout conventions and provider-neutral GenAI abstractions. Core services build on these foundations to deliver Bindex metadata and semantic discovery, Ghostwriter processing, and the reusable MCP runtime. A Python integration embeds and invokes Ghostwriter, while Maven plugins integrate automation, metadata operations, and server startup into builds. Ready-to-run MCP server distributions package Ghostwriter and Bindex capabilities on the shared MCP runtime. External Maven builds invoke the plugins, GenAI providers supply model and embedding services, and MCP clients access packaged capabilities through the standard protocol. All modules inherit the parent project.

![Machai project structure](./images/project-structure.png)

## Installation

### Prerequisites

- JDK 17 or newer to build the complete reactor. Several libraries and plugins target Java 8 bytecode, but the MCP runtime, its Maven plugin, Bindex Core, Ghostwriter-Py, Bindex Maven Plugin, and MCP server distributions require Java 17.
- Apache Maven 3.8.1 or newer.
- Git and network access to clone the repository and resolve dependencies.
- Provider credentials and service configuration for workflows using GenAI, Bindex repositories, or external tools.

### Build from source

```bash
git clone https://github.com/machanism-org/machai.git
cd machai
mvn clean verify
```

To build and stage the project site, set `MACHAI_SITE` to a writable staging directory, then run:

```bash
mvn clean install site site:stage
```

Some packaging profiles write delivery artifacts to `${env.MACHANISM_PACK_DIR}`. Set `MACHANISM_PACK_DIR` to a writable output directory before using a packaging profile. The reactor-wide `pack` profile also builds Ghostwriter-Py and requires Python 3.9 or newer, the Python `build` package (`python -m pip install build`), and a configured `JAVA_HOME`.

## Usage

### Add a library dependency

For example, add GenAI Client to a Maven application (use a published version available to your repository):

```xml
<dependency>
  <groupId>org.machanism.machai</groupId>
  <artifactId>genai-client</artifactId>
  <version>1.5.1</version>
</dependency>
```

Use the module documentation for APIs, provider configuration, and workflow-specific examples.

### Run an MCP server

Build the reusable MCP server's executable distribution with its packaging profile, then run in STDIO mode with configured functional tools on the classpath:

```bash
mvn -pl machai-mcp-server -Ppack install
java -jar path/to/machai-mcp-server.jar
```

Use HTTP mode on port 45000 with:

```bash
java -jar path/to/machai-mcp-server.jar --port 45000
```

These commands assume an assembled runtime JAR. Configure any required functional tools and server properties as described in the server module documentation. In HTTP mode, an MCP client can connect to `http://localhost:45000/mcp`; add `--session` when streamable HTTP sessions are required. Keep diagnostic logging off standard output for STDIO servers.

### Run Ghostwriter with Maven or Python

Process files containing guidance tags through the Maven plugin:

```bash
mvn org.machanism.machai:gw-maven-plugin:1.5.1-SNAPSHOT:gw
```

Run a named Act or prompt against a selected path:

```bash
mvn org.machanism.machai:gw-maven-plugin:1.5.1-SNAPSHOT:act -Dgw.act="review Focus on public APIs" -Dgw.path=src/main/java
```

After installing the Python wrapper, inspect its command-line options:

```bash
python -m pip install mgw
python -m mgw --help
```

Configure the required AI provider, model, credentials, Bindex repository, and tool-specific settings before running AI-backed workflows. See the Ghostwriter and plugin module pages for options, Acts, and configuration.

## Troubleshooting and Debugging

For modules using SLF4J SimpleLogger, adjust diagnostic levels with a `simplelogger.properties` file at the root of the runtime classpath. For example, place it in `src/main/resources` before packaging. Package-specific levels override the global default. This configuration enables debug logging globally and trace logging for Machai packages:

```properties
org.slf4j.simpleLogger.defaultLogLevel=debug
org.slf4j.simpleLogger.log.org.machanism=debug
org.slf4j.simpleLogger.log.org.machanism.machai=trace
org.slf4j.simpleLogger.logFile=System.out
# Alternatives: System.err or a writable file path such as logs/machai.log
# org.slf4j.simpleLogger.logFile=System.err
# org.slf4j.simpleLogger.logFile=logs/machai.log
org.slf4j.simpleLogger.showThreadName=true
org.slf4j.simpleLogger.showLogName=true
org.slf4j.simpleLogger.showShortLogName=true
org.slf4j.simpleLogger.levelInBrackets=true
org.slf4j.simpleLogger.showDateTime=true
org.slf4j.simpleLogger.dateTimeFormat=yyyy-MM-dd HH:mm:ss.SSS
```

Set `logFile` to `System.out` or `System.err` for console output, or to a writable path for a dedicated log file; create any required parent directory first. For STDIO MCP servers, use `System.err` or a file because standard output is reserved for protocol messages. To adjust the layout, set `showThreadName=false` to hide thread names, `levelInBrackets=false` to remove level brackets, `showShortLogName=false` to show full logger names, `showLogName=false` to hide logger names, or `showDateTime=false` to omit timestamps. Supported levels include `trace`, `debug`, `info`, `warn`, `error`, and `off`.

JVM system properties can override the classpath configuration when launching a JAR. Put the flags before `-jar`:

```bash
java -Dorg.slf4j.simpleLogger.defaultLogLevel=debug \
     -Dorg.slf4j.simpleLogger.log.org.machanism.machai=trace \
     -Dorg.slf4j.simpleLogger.logFile=System.err \
     -Dorg.slf4j.simpleLogger.showDateTime=true \
     -jar machai-mcp-server.jar
```

On Windows, the equivalent is a single-line command: `java -Dorg.slf4j.simpleLogger.defaultLogLevel=debug -Dorg.slf4j.simpleLogger.logFile=System.err -jar machai-mcp-server.jar`. If changes do not take effect, check that `slf4j-simple` is on the runtime classpath, that the properties file is on the effective classpath, and that another SLF4J provider has not been selected.

## Contributing

1. Open a GitHub issue describing a bug, documentation gap, feature proposal, or design question.
2. Create a focused branch from the main branch and keep the change aligned with the issue.
3. Follow the existing Java and Markdown conventions, preserve guidance comments, and update affected module documentation when behavior changes.
4. Add or update tests for code changes and run `mvn clean verify` from the project root.
5. Submit a pull request with a clear summary, testing details, and compatibility or configuration impacts; respond to review feedback.

## License

Machai is distributed under the [Apache License, Version 2.0](https://raw.githubusercontent.com/machanism-org/machai/refs/heads/main/LICENSE.txt). The project POM declares this license for all modules.

## Contact and Support

- [Machai project site](https://machai.machanism.org/)
- [GitHub repository](https://github.com/machanism-org/machai)
- [GitHub issue tracker](https://github.com/machanism-org/machai/issues)
- [Machanism organization](https://machanism.org/)
- Maintainer: Viktor Tovstyi, [viktor.tovstyi@gmail.com](mailto:viktor.tovstyi@gmail.com)
