<div align="center">

# 🔌 Spring Boot × OSGi

**Add, remove and update features in a running Spring Boot application. No restart, no redeploy.**

[![Java CI](https://github.com/mmornati/springboot-osgi-sample/actions/workflows/build.yaml/badge.svg?branch=main)](https://github.com/mmornati/springboot-osgi-sample/actions/workflows/build.yaml)
![Java 17+](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white)
![Apache Felix 8](https://img.shields.io/badge/Apache%20Felix-8-D22128?logo=apache&logoColor=white)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)

[See it in action](#-see-it-in-action) •
[How it works](#-how-it-works) •
[Write a plugin](#-write-your-own-plugin) •
[Docker](#-docker) •
[Configuration](#%EF%B8%8F-configuration)

</div>

---

## 💡 The idea

A classic Spring Boot application is a closed box: changing one feature means rebuilding and restarting everything.

This sample opens the box. It embeds [Apache Felix](https://felix.apache.org/), an OSGi framework, **inside** a Spring Boot application and uses it as a plugin engine. A plugin is a plain JAR: drop it in the `plugins` folder and it is live a few seconds later, delete it and it is gone.

- 🔥 **Hot deployment**: plugins come and go while the application keeps running
- 🧱 **Isolation**: each plugin has its own classloader and only sees the packages it is allowed to see
- 🤝 **A simple contract**: a plugin implements one Java interface, `IPlugin`
- 🌱 **Regular Spring on the other side**: controllers just look plugins up in a Spring bean

> [!NOTE]
> This is a sample meant to be read, run and borrowed from. It shows the integration in as little code as possible and is not a production-ready plugin platform.

## 🎬 See it in action

You need JDK 17 or later and Maven.

```bash
git clone https://github.com/mmornati/springboot-osgi-sample.git
cd springboot-osgi-sample
mvn clean install
java -jar core/target/core-0.0.1-SNAPSHOT.jar
```

Run it from the project root, because the default paths are relative to it. The build has already put two sample plugins in `plugins/`, so in another terminal:

```console
$ curl localhost:8080/v1/samples
["sample-bundle-scr","sample-bundle"]

$ curl localhost:8080/v1/samples/sample-bundle
{"body":"Action Worked !!"}
```

Now the fun part. **Without stopping the application**, take a plugin away:

```console
$ mv plugins/sample-bundle-0.0.1-SNAPSHOT.jar /tmp/
$ curl localhost:8080/v1/samples
["sample-bundle-scr"]

$ curl localhost:8080/v1/samples/sample-bundle
{"body":"Plugin not found for sample-bundle"}
```

And bring it back:

```console
$ mv /tmp/sample-bundle-0.0.1-SNAPSHOT.jar plugins/
$ curl localhost:8080/v1/samples
["sample-bundle-scr","sample-bundle"]
```

The folder is scanned every couple of seconds, so give it a moment after each move.

## 🏗 How it works

One JVM, two worlds: Spring manages the application, Felix manages the plugins, and a small bridge connects them.

```mermaid
flowchart TB
    client(["🌍 HTTP client"])

    subgraph jvm["Spring Boot application, one JVM"]
        subgraph spring["🌱 Spring context"]
            controller["<b>SampleController</b><br/>REST API"]
            list["<b>PluginList</b><br/>plugin name → IPlugin"]
            listener["<b>SpringAwareBundleListener</b><br/>the bridge"]
        end
        subgraph felix["🔌 Apache Felix, started by PluginService"]
            plugins["<b>Plugins</b><br/>sample-bundle<br/>sample-bundle-scr"]
            fileinstall["<b>File Install</b><br/>watches the folder"]
            scr["<b>SCR</b><br/>handles @Component"]
        end
    end

    folder[("📁 plugins/*.jar")]

    client -->|request| controller
    controller -->|lookup| list
    listener -->|register / unregister| list
    list -.->|direct Java call| plugins
    plugins -->|bundle events| listener
    fileinstall -->|installs| plugins
    scr -->|activates| plugins
    folder -->|new or removed JAR| fileinstall

    classDef springNode fill:#6DB33F,stroke:#3f7a1f,color:#fff
    classDef felixNode fill:#D22128,stroke:#8a1218,color:#fff
    class controller,list,listener springNode
    class plugins,fileinstall,scr felixNode
```

### From a JAR in a folder to a live feature

```mermaid
sequenceDiagram
    autonumber
    actor Dev as You
    participant Dir as plugins/
    participant FI as File Install
    participant Felix
    participant L as BundleListener
    participant PL as PluginList

    Dev->>Dir: copy my-plugin.jar
    FI->>Dir: scan
    FI->>Felix: install and start bundle
    Felix->>Felix: resolve imported packages
    Note over Felix: the plugin registers its IPlugin service
    Felix-->>L: bundle is ACTIVE
    L->>Felix: get IPlugin services
    L->>PL: register("my-plugin", service)
    Note over PL: available through the API

    Dev->>Dir: delete my-plugin.jar
    FI->>Dir: scan
    FI->>Felix: stop and uninstall bundle
    Felix-->>L: bundle is UNINSTALLED
    L->>PL: unregister("my-plugin")
```

### From an HTTP request to a plugin

```mermaid
sequenceDiagram
    actor Client
    participant C as SampleController
    participant PL as PluginList
    participant P as IPlugin (in its bundle)

    Client->>C: GET /v1/samples/sample-bundle
    C->>PL: lookup("sample-bundle")
    alt plugin installed
        PL-->>C: the plugin
        C->>P: doAction()
        P-->>C: ActionResponse
        C-->>Client: 200 {"body":"Action Worked !!"}
    else unknown plugin
        PL-->>C: empty
        C-->>Client: 400 {"body":"Plugin not found for …"}
    end
```

There is no serialization or network hop between Spring and a plugin: it is a regular Java method call.

### The trick: sharing classes across classloaders

A bundle is isolated, so it cannot see the application's classes by default. Yet both sides must use **the very same** `IPlugin` class, otherwise the cast fails.

At startup, `PluginService` scans the classpath for the packages listed in `config.auto.exported.packages` and asks Felix to export them to the bundles. That is how plugins get the shared contract and SLF4J from the application, instead of shipping their own copy.

## 🗂 Project layout

| Module | Role |
|---|---|
| [`commons`](commons) | The contract shared by the application and the plugins: `IPlugin`, its response objects and `AbstractPluginActivator` |
| [`core`](core) | The Spring Boot application: REST API, embedded Felix and the bridge between the two |
| [`sample-bundle`](sample-bundle) | Sample plugin using a `BundleActivator` |
| [`sample-bundle-scr`](sample-bundle-scr) | Sample plugin using annotations (SCR) |
| [`plugins`](plugins) | The watched folder, filled by the build |

If you only read three classes, make it [`PluginService`](core/src/main/java/com/mornati/sample/service/PluginService.java), [`SpringAwareBundleListener`](core/src/main/java/com/mornati/sample/service/SpringAwareBundleListener.java) and [`IPlugin`](commons/src/main/java/com/mornati/sample/commons/plugins/IPlugin.java).

## 🧩 Write your own plugin

Let's add a `hello-bundle` to the application **while it is running**.

**1. Start from the SCR sample**

```bash
cp -r sample-bundle-scr hello-bundle
rm -rf hello-bundle/target hello-bundle/src/main/java/*
mkdir -p hello-bundle/src/main/java/com/example/hello
```

**2. Write the plugin** in `hello-bundle/src/main/java/com/example/hello/Hello.java`

```java
package com.example.hello;

import com.mornati.sample.commons.plugins.IPlugin;
import com.mornati.sample.commons.plugins.dto.ActionResponse;
import com.mornati.sample.commons.plugins.dto.NotificationResponse;
import org.osgi.service.component.annotations.Component;

@Component(service = IPlugin.class)
public class Hello implements IPlugin {

  @Override
  public ActionResponse doAction() {
    return ActionResponse.builder().body("Hello from my plugin!").build();
  }

  @Override
  public NotificationResponse doNotification() {
    return NotificationResponse.builder().body("Hello, notified!").build();
  }
}
```

**3. Adapt `hello-bundle/pom.xml`**: change the artifact id, which becomes the plugin name in the API, and the package names given to bnd.

```xml
<artifactId>hello-bundle</artifactId>
```

```properties
Private-Package: com.example.hello
Export-Service: com.example.hello.Hello
```

**4. Declare the module** in the root `pom.xml`

```xml
<module>hello-bundle</module>
```

**5. Build only the plugin.** The JAR goes straight to `plugins/`, where the running application picks it up.

```console
$ mvn package -pl hello-bundle -am
$ curl localhost:8080/v1/samples/hello-bundle
{"body":"Hello from my plugin!"}
```

### Two ways to register a plugin

Both samples give the same result, pick the style you prefer.

| | `sample-bundle` | `sample-bundle-scr` |
|---|---|---|
| **Style** | Code: an `Activator` extending `AbstractPluginActivator` | Declarative: `@Component(service = IPlugin.class)` |
| **Registered by** | The activator, when the bundle starts | The Felix SCR bundle |
| **Packaged with** | `maven-bundle-plugin` | `bnd-maven-plugin` |
| **Good for** | Full control over start and stop | Minimal boilerplate |

## 🌐 API

| Endpoint | Description |
|---|---|
| `GET /v1/samples` | Names of the installed plugins |
| `GET /v1/samples/{name}` | Calls `doAction()` on a plugin |
| `GET /v1/samples/{name}/notification` | Calls `doNotification()` on a plugin |

An unknown plugin name returns a `400`.

## 🐳 Docker

Build the project first, then the image:

```bash
mvn clean install
docker build -t osgi-sample -f core/src/docker/Dockerfile core
```

```bash
docker run --rm -it -p 8080:8080 \
  -v "$(pwd)/plugins:/app/plugins" \
  -e config.org.osgi.framework.storage=/app/felix-cache \
  -e config.felix.auto.deploy.dir=/app/internal-bundles \
  -e config.felix.fileinstall.dir=/app/plugins \
  osgi-sample
```

The plugins live in a volume, so you can change them **without rebuilding the image**. Libraries have their own layer, so a code change does not ship them again.

## ⚙️ Configuration

Every property starting with `config.` in [`application.properties`](core/src/main/resources/application.properties) is passed to Felix, without the prefix.

| Property | Default | Purpose |
|---|---|---|
| `config.felix.fileinstall.dir` | `./plugins` | Folder watched for plugins |
| `config.felix.auto.deploy.dir` | `./core/target/internal-bundles` | Bundles Felix needs at startup (File Install, SCR and the OSGi APIs) |
| `config.org.osgi.framework.storage` | `./core/target/felix-cache` | Felix bundle cache |
| `config.auto.exported.packages` | `com.mornati.sample.commons,org.slf4j` | Application packages visible to plugins, sub-packages included |

If a plugin fails to start with a `missing requirement … osgi.wiring.package` error, it imports a package that nobody exports. Add it to `config.auto.exported.packages` if the application has it, or embed it in the plugin.

## 📄 License

[Apache License 2.0](LICENSE)
