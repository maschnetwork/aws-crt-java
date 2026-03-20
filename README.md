<div align="center">

# AWS CRT Java

**Java Bindings for the AWS Common Runtime**

High-performance JNI bindings to the native AWS C libraries, providing optimized networking, HTTP, MQTT, S3, and more for Java applications.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Java](https://img.shields.io/badge/Java-8%2B-orange.svg)](https://www.oracle.com/java/)
[![Maven Central](https://img.shields.io/maven-central/v/software.amazon.awssdk.crt/aws-crt.svg?label=Maven%20Central)](https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt/)

[API Documentation](https://awslabs.github.io/aws-crt-java/) · [Samples](./samples/) · [Report an Issue](https://github.com/awslabs/aws-crt-java/issues)

</div>

---

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
  - [Installation (Maven)](#installation-maven)
  - [Installation (From Source)](#installation-from-source)
- [Platform-Specific JARs](#platform-specific-jars)
  - [Available Classifiers](#available-classifiers)
  - [Auto-Detection](#auto-detection)
- [FIPS Compliance](#fips-compliance)
- [TLS Behavior](#tls-behavior)
  - [macOS-Specific TLS Behavior](#macos-specific-tls-behavior)
- [System Properties](#system-properties)
- [Building from Source](#building-from-source)
  - [Linux / Unix](#linux--unix)
  - [macOS](#macos)
  - [Windows](#windows)
  - [Android](#android)
- [Testing](#testing)
- [IDE Setup](#ide-setup)
- [Debugging Native Code](#debugging-native-code)
- [License](#license)

---

## Features

| Feature | Description |
|---------|-------------|
| **HTTP** | High-performance HTTP/1.1 and HTTP/2 client |
| **MQTT 3.1.1 & 5** | Full-featured MQTT clients for IoT applications |
| **S3** | Optimized S3 transfer utilities |
| **Event Streams** | Support for AWS event stream protocol |
| **Checksums** | CRC32, CRC32C, and other checksum algorithms |
| **Auth** | AWS Signature V4 signing and credential management |
| **TLS** | Native TLS using OS libraries (not JSSE) |
| **Cross-Platform** | Linux, macOS, Windows, and Android support |

## Getting Started

### Installation (Maven)

Add the dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>0.20.5</version>
</dependency>
```

> Browse all versions on [Maven Central](https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt/).

### Installation (From Source)

```bash
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn install
```

---

## Platform-Specific JARs

The default `aws-crt` JAR on Maven Central is a large "uber" JAR containing compiled native libraries for all supported platforms (Windows, Linux, macOS, etc.). If size is a concern, you can select a smaller platform-specific JAR using a Maven `<classifier>`.

**Platform-specific JAR:**

```xml
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>0.20.5</version>
    <classifier>linux-x86_64</classifier>
</dependency>
```

**Uber JAR (all platforms):**

```xml
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>0.20.5</version>
</dependency>
```

### Available Classifiers

| Classifier | Auto-Detect |
|---|:---:|
| `linux-x86_64` | Yes |
| `linux-x86_32` | Yes |
| `linux-aarch_64` | Yes |
| `linux-armv6` | No |
| `linux-armv7` | No |
| `linux-x86_64-musl` | No |
| `linux-armv7-musl` | No |
| `linux-aarch_64-musl` | No |
| `osx-x86_64` | Yes |
| `osx-aarch_64` | Yes |
| `windows-x86_64` | Yes |
| `windows-x86_32` | Yes |
| `fips-where-available` | No |

### Auto-Detection

The [os-maven-plugin](https://github.com/trustin/os-maven-plugin) can automatically detect your platform's classifier at build time:

```xml
<build>
    <extensions>
        <!-- Generate os.detected.classifier property -->
        <extension>
            <groupId>kr.motd.maven</groupId>
            <artifactId>os-maven-plugin</artifactId>
            <version>1.7.0</version>
        </extension>
    </extensions>
</build>

<dependencies>
    <dependency>
        <groupId>software.amazon.awssdk.crt</groupId>
        <artifactId>aws-crt</artifactId>
        <version>0.20.5</version>
        <classifier>${os.detected.classifier}</classifier>
    </dependency>
</dependencies>
```

> [!NOTE]
> The auto-detected `linux-arm_32` classifier is **not** supported. You must specify `linux-armv6` or `linux-armv7` manually.
> Additionally, musl vs. glibc detection is not supported. If you are deploying to a musl-based system and want to use a classifier-based JAR, you must specify the classifier yourself.

---

## FIPS Compliance

The `fips-where-available` classifier provides an uber JAR with FIPS compliance on **select platforms**. Non-FIPS platforms are also included in this JAR for compatibility. Use `CRT.isFIPS()` at runtime to verify you are on a FIPS-compliant platform.

| Status | Platforms |
|--------|-----------|
| **FIPS compliant** | `linux-aarch_64`, `linux-x86_64` |
| **Not compliant** | `linux-armv6`, `linux-armv7`, `linux-armv7-musl`, `linux-aarch_64-musl`, `linux-x86_32`, `linux-x86_64-musl`, `osx-aarch_64`, `osx-x86_64`, `windows-x86_32`, `windows-x86_64` |

> [!WARNING]
> The classifier name and which platforms include FIPS compliance are subject to change in the future.

---

## TLS Behavior

The CRT uses **native TLS libraries** rather than Java's Secure Socket Extension (JSSE), KeyStore, or TrustStore:

| Platform | TLS Provider |
|----------|-------------|
| Windows | [Windows Security (SChannel)](https://learn.microsoft.com/en-us/windows/win32/security) |
| macOS / iOS | [Apple Security Framework](https://developer.apple.com/documentation/security) |
| Linux / Unix | [s2n-tls](https://github.com/aws/s2n-tls) |

If you need to add certificates to the trust store, add them to your **OS trust store**. The CRT does not use the Java TrustStore.

For more customization options, see the API docs for
[TlsContextOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsContextOptions.html) and
[TlsConnectionOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsConnectionOptions.html).

### macOS-Specific TLS Behavior

On macOS, once a private key is used with a certificate, that certificate-key pair is imported into the Mac Keychain. All subsequent uses of that certificate will use the stored private key and ignore anything passed in programmatically.

Beginning in **v0.6.6**, when a stored private key from the Keychain is used, the following is logged at the `info` level:

```
static: certificate has an existing certificate-key pair that was previously imported into the Keychain.
Using key from Keychain instead of the one provided.
```

---

## System Properties

Configure the CRT's behavior using Java system properties (`-Dproperty=value`):

### Logging

| Property | Description | Values |
|----------|-------------|--------|
| `aws.crt.log.level` | Log verbosity level | `None`, `Fatal`, `Error`, `Warn` (default), `Info`, `Debug`, `Trace` |
| `aws.crt.log.destination` | Where logs are written | `Stderr` (default), `Stdout`, `File`, `None` |
| `aws.crt.log.filename` | Log file path | Any valid file path (used when destination is `File`) |

### Runtime

| Property | Description | Values |
|----------|-------------|--------|
| `aws.crt.lib.dir` | Directory for native library extraction | Any valid directory (default: `java.io.tmpdir`) |
| `aws.crt.libc` | Force libc selection (Linux only) | `musl`, `glibc` |
| `aws.crt.memory.tracing` | Enable native memory tracing | `0` (default, none), `1` (track bytes), `2` (detailed) |

> Setting `aws.crt.memory.tracing` to `1` or `2` enables `CRT.nativeMemory()` and `CRT.dumpNativeMemory()` to report native memory usage.

---

## Building from Source

### Linux / Unix

**Requirements:**

- Clang 3.9+ or GCC 4.4+
- CMake 3.1+
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

```bash
apt-get install cmake3 maven openjdk-8-jdk-headless -y
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

### macOS

**Requirements:**

- CMake 3.1+
- Ninja
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

```bash
brew install maven cmake
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

### Windows

**Requirements:**

- Visual Studio 2015 or above
- CMake 3.1+
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

```bat
choco install maven
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

> [!IMPORTANT]
> Run commands from a **VS Developer Command Prompt**, or execute `VCVARSALL.BAT` in your shell so that CMake can locate Visual Studio.

### Android

See the [Android build guide](./android/ANDROID.md) for detailed instructions.

---

## Testing

Many tests require AWS IoT environment variables. Tests that depend on these variables are silently skipped when the required properties are not set.

Set environment variables before running tests:

```bash
export AWS_TEST_MQTT311_IOT_CORE_HOST="<your-iot-endpoint>"
export AWS_TEST_MQTT311_IOT_CORE_RSA_CERT="/path/to/certificate.pem.crt"
export AWS_TEST_MQTT311_IOT_CORE_RSA_KEY="/path/to/private.pem.key"
```

<details>
<summary><strong>Full list of test environment variables</strong></summary>

| Variable | Description |
|----------|-------------|
| `AWS_TEST_MQTT311_IOT_CORE_HOST` | AWS IoT endpoint hostname for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_CERT` | Path to the IoT thing certificate for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_KEY` | Path to the IoT thing private key for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_CERT` | Path to the IoT thing EC-based certificate for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_KEY` | Path to the IoT thing ECC private key for MQTT3 * |
| `AWS_TEST_MQTT311_ROOT_CA` | Path to the root certificate |
| `AWS_TEST_HTTP_PROXY_HOST` | Hostname of HTTP proxy |
| `AWS_TEST_HTTP_PROXY_PORT` | Port of HTTP proxy |
| `NETWORK_TESTS_DISABLED` | Set to disable tests requiring network access |

\* The ECC key file should contain only the ECC Private Key section to work on macOS.

Additional variables can be found in the `SetupTestProperties()` function in [CrtTestFixture.java](https://github.com/awslabs/aws-crt-java/blob/main/src/test/java/software/amazon/awssdk/crt/test/CrtTestFixture.java).

</details>

<details>
<summary><strong>Persistent Maven settings</strong></summary>

You can set test properties persistently in your Maven settings file (usually `~/.m2/settings.xml`):

```xml
<settings>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <crt.test.endpoint>XXXXXXXXXX-ats.iot.us-east-1.amazonaws.com</crt.test.endpoint>
        <crt.test.certificate>/path/to/XXXXXXXX-certificate.pem.crt</crt.test.certificate>
        <crt.test.privatekey>/path/to/XXXXXXXX-private.pem.key</crt.test.privatekey>
        <crt.test.rootca>/path/to/AmazonRootCA1.pem</crt.test.rootca>
        <!-- ... additional properties ... -->
      </properties>
    </profile>
  </profiles>
</settings>
```

</details>

---

## IDE Setup

| IDE | Setup Instructions |
|-----|-------------------|
| **CLion** | Build once with Maven, then import the project as a [Compilation Database Project](https://www.jetbrains.com/help/clion/compilation-database.html). The database is at `target/cmake-build/compile_commands.json`. |
| **VS Code** | Automatically detects the Java project. Install the CMake extension and point it at `CMakeLists.txt` for native code support. |
| **IntelliJ IDEA** | Open as a Maven project. Java/Kotlin debugging works through the built-in tooling. |

---

## Debugging Native Code

Java and Kotlin tests can be debugged using the built-in tooling in VS Code and IntelliJ. Debugging native (C) code requires a few extra steps:

1. **Find your `mvn` launch command**

   Locate the actual launch script (e.g., `realpath $(which mvn)`) and extract the Java command line from it. This varies between Maven versions.

   Example for Maven 3.6.0 on Linux:

   ```bash
   /path/to/java \
     -classpath /usr/share/java/plexus-classworlds-2.5.2.jar \
     -Dclassworlds.conf=/usr/share/maven/bin/m2.conf \
     -Dmaven.home=/usr/share/maven \
     -Dlibrary.jansi.path=/usr/share/maven/lib/jansi-native \
     -Dmaven.multiModuleProjectDirectory=. \
     org.codehaus.plexus.classworlds.launcher.Launcher \
     test -DforkCount=0 -Ddebug.native \
     -Dtest=HttpClientConnectionManager#testMaxParallelConnections
   ```

2. **Key flags**

   | Flag | Purpose |
   |------|---------|
   | `-DforkCount=0` | Prevents Maven from forking a child process for tests, so the debugger attaches to the correct process |
   | `-Ddebug.native` | Compiles JNI bindings and native libraries in debug mode (default is release with symbols) |

3. **Configure your debugger**
   - Set the executable to your `java` binary (e.g., `/usr/bin/java`)
   - Set the parameters from the `mvn` launch command above
   - Set the working directory to the `aws-crt-java` project root

4. **Windows note**: You will need to manually load the PDB file via the Modules window in Visual Studio, as it is not embedded in the JAR. Find it in `target/cmake-build/lib/windows/<arch>/`.

---

## License

This library is licensed under the [Apache 2.0 License](./LICENSE).
