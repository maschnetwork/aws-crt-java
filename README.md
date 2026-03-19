<p align="center">
  <h1 align="center">AWS CRT Java</h1>
  <p align="center">
    <strong>High-performance Java bindings for the AWS Common Runtime</strong>
  </p>
</p>

<p align="center">
  <a href="https://github.com/awslabs/aws-crt-java/actions"><img src="https://img.shields.io/github/actions/workflow/status/awslabs/aws-crt-java/ci.yml?branch=main&style=flat-square&logo=github&label=CI" alt="Build Status"></a>
  <a href="https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt"><img src="https://img.shields.io/maven-central/v/software.amazon.awssdk.crt/aws-crt?style=flat-square&logo=apache-maven&label=Maven%20Central" alt="Maven Central"></a>
  <a href="https://github.com/awslabs/aws-crt-java/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square" alt="License"></a>
  <a href="https://www.java.com"><img src="https://img.shields.io/badge/Java-8%2B-orange?style=flat-square&logo=openjdk" alt="Java 8+"></a>
</p>

<p align="center">
  <a href="https://awslabs.github.io/aws-crt-java/">API Docs</a> &bull;
  <a href="#getting-started">Getting Started</a> &bull;
  <a href="#samples">Samples</a> &bull;
  <a href="https://github.com/awslabs/aws-crt-java/issues">Issues</a>
</p>

---

AWS CRT Java provides Java/JNI bindings for the [AWS Common Runtime](https://docs.aws.amazon.com/sdkref/latest/guide/common-runtime.html) -- a collection of high-performance C libraries that power networking, cryptography, and protocol support across AWS SDKs. It delivers native-level performance for TLS, HTTP, MQTT, and S3 operations directly from Java.

## Feature Highlights

- **Networking** -- TLS, sockets, event loops, host resolution, and client/server bootstrap (`io`)
- **HTTP** -- HTTP/1.1 and HTTP/2 clients, connection pooling, and proxy support (`http`)
- **MQTT 3.1.1 & 5.0** -- Full-featured MQTT clients for IoT workloads (`mqtt`, `mqtt5`)
- **S3** -- High-throughput S3 client with transfer acceleration, multipart uploads, and checksums (`s3`)
- **Auth** -- AWS credentials management, SigV4 request signing (`auth`)
- **Checksums** -- CRC32, CRC32C, and more (`checksums`)
- **Event Stream** -- Event stream protocol support (`eventstream`)
- **Crypto** -- Hashing, HMAC, and cryptographic abstractions (`cal`)
- **Cross-platform** -- Linux, macOS, Windows, and Android from a single dependency
- **FIPS** -- FIPS-compliant builds available on select platforms
- **Native TLS** -- Uses OS-native TLS libraries for best performance and security

## Table of Contents

- [Getting Started](#getting-started)
  - [Maven](#maven)
  - [Gradle](#gradle)
- [Platform-Specific JARs](#platform-specific-jars)
  - [Available Classifiers](#available-classifiers)
  - [Auto-Detect with os-maven-plugin](#auto-detect-with-os-maven-plugin)
- [FIPS Compliance](#fips-compliance)
- [System Properties](#system-properties)
- [TLS Behavior](#tls-behavior)
  - [macOS-Specific TLS Behavior](#macos-specific-tls-behavior)
- [Building from Source](#building-from-source)
  - [Linux / Unix](#linux--unix)
  - [macOS](#macos)
  - [Windows](#windows)
  - [Android](#android)
- [Testing](#testing)
- [IDE Support](#ide-support)
- [Debugging Native Code](#debugging-native-code)
- [Samples](#samples)
- [Contributing](#contributing)
- [License](#license)

## Getting Started

### Maven

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>LATEST_VERSION</version>
</dependency>
```

> Find the latest version on [Maven Central](https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt/).

### Gradle

Add the following to your `build.gradle`:

```groovy
dependencies {
    implementation 'software.amazon.awssdk.crt:aws-crt:LATEST_VERSION'
}
```

Or in `build.gradle.kts`:

```kotlin
dependencies {
    implementation("software.amazon.awssdk.crt:aws-crt:LATEST_VERSION")
}
```

## Platform-Specific JARs

The default `aws-crt` JAR on Maven Central is a large **uber JAR** containing compiled native libraries for all supported platforms (Windows, Linux, macOS, etc.).

If JAR size is a concern, you can use a **platform-specific JAR** by setting a Maven `<classifier>`:

```xml
<!-- Platform-specific Linux x86_64 JAR (smaller) -->
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>LATEST_VERSION</version>
    <classifier>linux-x86_64</classifier>
</dependency>
```

### Available Classifiers

| Classifier | Platform | Auto-Detect |
|---|---|:---:|
| `linux-x86_64` | Linux x86 64-bit | Yes |
| `linux-x86_32` | Linux x86 32-bit | Yes |
| `linux-aarch_64` | Linux ARM 64-bit | Yes |
| `linux-armv6` | Linux ARMv6 | No |
| `linux-armv7` | Linux ARMv7 | No |
| `linux-x86_64-musl` | Linux x86 64-bit (musl) | No |
| `linux-aarch_64-musl` | Linux ARM 64-bit (musl) | No |
| `linux-armv7-musl` | Linux ARMv7 (musl) | No |
| `osx-x86_64` | macOS x86 64-bit | Yes |
| `osx-aarch_64` | macOS ARM 64-bit (Apple Silicon) | Yes |
| `windows-x86_64` | Windows x86 64-bit | Yes |
| `windows-x86_32` | Windows x86 32-bit | Yes |
| `fips-where-available` | Uber JAR with FIPS (see [below](#fips-compliance)) | No |

### Auto-Detect with os-maven-plugin

The [os-maven-plugin](https://github.com/trustin/os-maven-plugin) can automatically detect your platform's classifier at build time:

```xml
<build>
    <extensions>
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
        <version>LATEST_VERSION</version>
        <classifier>${os.detected.classifier}</classifier>
    </dependency>
</dependencies>
```

> [!NOTE]
> **Limitations of auto-detect:**
> - The auto-detected `linux-arm_32` classifier is **not supported**. You must specify `linux-armv6` or `linux-armv7` manually.
> - musl vs glibc detection is **not supported**. If deploying to a musl-based system, specify the classifier explicitly.

## FIPS Compliance

The `fips-where-available` classifier provides an uber JAR with FIPS-compliant native libraries on **select platforms**. Platforms without FIPS compliance are also included for compatibility.

Use `CRT.isFIPS()` at runtime to verify that you are running on a FIPS-compliant platform.

| Status | Platforms |
|---|---|
| **FIPS compliant** | `linux-x86_64`, `linux-aarch_64` |
| **Not compliant** | `linux-armv6`, `linux-armv7`, `linux-armv7-musl`, `linux-aarch_64-musl`, `linux-x86_32`, `linux-x86_64-musl`, `osx-aarch_64`, `osx-x86_64`, `windows-x86_32`, `windows-x86_64` |

> [!WARNING]
> The classifier name and the set of FIPS-compliant platforms are subject to change in the future.

## System Properties

Configure CRT behavior at runtime using the following Java system properties:

| Property | Description | Values |
|---|---|---|
| `aws.crt.log.level` | Log verbosity level | `None`, `Fatal`, `Error`, `Warn` (default), `Info`, `Debug`, `Trace` |
| `aws.crt.log.destination` | Where logs are written | `Stderr` (default), `Stdout`, `File`, `None` |
| `aws.crt.log.filename` | Log file path (when destination is `File`) | File path |
| `aws.crt.libc` | Override C library detection (Linux only) | `musl`, `glibc` |
| `aws.crt.lib.dir` | Directory for extracting native libraries | Directory path (default: `java.io.tmpdir`) |
| `aws.crt.memory.tracing` | Enable native memory tracking | `0` (off, default), `1` (track bytes), `2` (detailed) |

When memory tracing is enabled (`1` or `2`), you can use `CRT.nativeMemory()` and `CRT.dumpNativeMemory()` to inspect native memory usage.

## TLS Behavior

AWS CRT uses **native OS TLS libraries** instead of Java's Secure Socket Extension (JSSE), KeyStore, and TrustStore:

| Platform | TLS Implementation |
|---|---|
| Windows | [Built-in OS security libraries](https://learn.microsoft.com/en-us/windows/win32/security) |
| macOS / iOS | [Apple Security framework](https://developer.apple.com/documentation/security) |
| Linux / Unix | [s2n-tls](https://github.com/aws/s2n-tls) |

> [!IMPORTANT]
> The CRT **does not use** the Java TrustStore. To add certificates to the trust store, add them to your **OS trust store** instead.

For advanced TLS customization, see [TlsContextOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsContextOptions.html) and [TlsConnectionOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsConnectionOptions.html).

### macOS-Specific TLS Behavior

On macOS, once a private key is used with a certificate, that certificate-key pair is imported into the Mac Keychain. All subsequent uses of that certificate will use the stored private key and ignore anything passed in programmatically.

When a stored key from the Keychain is used (starting in v0.6.6), the following is logged at the `info` level:

```
static: certificate has an existing certificate-key pair that was previously imported into the Keychain.
Using key from Keychain instead of the one provided.
```

## Building from Source

### Linux / Unix

**Requirements:** Clang 3.9+ or GCC 4.4+, CMake 3.1+, JDK 8+ (`JAVA_HOME` set), Maven

```bash
# Install dependencies (Debian/Ubuntu)
apt-get install cmake3 maven openjdk-8-jdk-headless -y

# Clone and build
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

### macOS

**Requirements:** CMake 3.1+, Ninja, JDK 8+ (`JAVA_HOME` set), Maven

```bash
# Install dependencies via Homebrew
brew install maven cmake

# Clone and build
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

### Windows

**Requirements:** Visual Studio 2015+, CMake 3.1+, JDK 8+ (`JAVA_HOME` set), Maven

```powershell
# Install dependencies via Chocolatey
choco install maven

# Clone and build
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

> [!NOTE]
> Run the build from a **Visual Studio Developer Command Prompt**, or ensure you have run `VCVARSALL.BAT` in your current shell so CMake can find Visual Studio.

### Android

For Android build instructions, see the [Android Guide](./android/ANDROID.md).

## Testing

Many tests require AWS IoT resources and will be **silently skipped** if the required environment variables are not set.

Set environment variables before running tests:

```bash
export AWS_TEST_MQTT311_IOT_CORE_HOST="your-iot-endpoint"
export AWS_TEST_MQTT311_IOT_CORE_RSA_CERT="/path/to/certificate.pem.crt"
export AWS_TEST_MQTT311_IOT_CORE_RSA_KEY="/path/to/private.pem.key"
export AWS_TEST_MQTT311_ROOT_CA="/path/to/AmazonRootCA1.pem"
```

<details>
<summary><strong>All environment variables</strong></summary>

| Variable | Description |
|---|---|
| `AWS_TEST_MQTT311_IOT_CORE_HOST` | AWS IoT endpoint hostname (MQTT3) |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_CERT` | Path to IoT thing RSA certificate (MQTT3) |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_KEY` | Path to IoT thing RSA private key (MQTT3) |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_CERT` | Path to IoT thing EC certificate (MQTT3) |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_KEY` | Path to IoT thing ECC private key (MQTT3)* |
| `AWS_TEST_MQTT311_ROOT_CA` | Path to root CA certificate |
| `AWS_TEST_HTTP_PROXY_HOST` | Proxy hostname |
| `AWS_TEST_HTTP_PROXY_PORT` | Proxy port |
| `NETWORK_TESTS_DISABLED` | Set to disable network-dependent tests |

\* The ECC key file should contain only the EC Private Key section to work on macOS.

See [`CrtTestFixture.java`](https://github.com/awslabs/aws-crt-java/blob/main/src/test/java/software/amazon/awssdk/crt/test/CrtTestFixture.java) for the full list.

</details>

### Persistent Test Configuration

You can configure test properties persistently via Maven settings (`~/.m2/settings.xml`):

```xml
<settings>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <crt.test.endpoint>XXXXXXXXXX-ats.iot.us-east-1.amazonaws.com</crt.test.endpoint>
        <crt.test.certificate>/path/to/certificate.pem.crt</crt.test.certificate>
        <crt.test.privatekey>/path/to/private.pem.key</crt.test.privatekey>
        <crt.test.rootca>/path/to/AmazonRootCA1.pem</crt.test.rootca>
      </properties>
    </profile>
  </profiles>
</settings>
```

## IDE Support

| IDE | Setup |
|---|---|
| **CLion** | Build once with Maven, then import as a [Compilation Database Project](https://www.jetbrains.com/help/clion/compilation-database.html) using `target/cmake-build/compile_commands.json` |
| **VS Code** | Automatically detected as a Java project. Install the CMake extension and point it at `CMakeLists.txt` for native code support |
| **IntelliJ IDEA** | Open as a Maven project. Java/Kotlin debugging works out of the box |

> CMake exports a compilation database to `target/cmake-build/compile_commands.json` on every build.

## Debugging Native Code

Java and Kotlin tests can be debugged using the built-in tooling in VS Code and IntelliJ. For **native (C/C++) code**, additional setup is required:

1. **Extract the Maven launch command** -- Find your `mvn` script (e.g., `realpath $(which mvn)`) and extract the Java command at the bottom. Example for Maven 3.6.0 on Linux:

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

2. **Key flags:**
   - `-DforkCount=0` -- Prevents Maven from forking a child process, so your debugger stays attached to the right process
   - `-Ddebug.native` -- Compiles JNI bindings and native libraries in debug mode (default is release with symbols)

3. **Configure your debugger** -- Set the executable to your `java` binary, the arguments to the extracted parameters, and the working directory to `aws-crt-java`

4. **Windows note** -- You may need to manually load the PDB file via the Modules window in Visual Studio. It will be in `target/cmake-build/lib/windows/<arch>/`

## Samples

Explore the included sample projects to get started quickly:

| Sample | Description |
|---|---|
| [**MQTT 5.0**](./samples/mqtt5) | MQTT 5.0 client usage examples |
| [**S3**](./samples/s3) | S3 client operations and transfers |
| [**Custom Key Ops**](./samples/CustomKeyOps) | Custom key operations for TLS |

## Contributing

Contributions are welcome! Please open an [issue](https://github.com/awslabs/aws-crt-java/issues) or submit a [pull request](https://github.com/awslabs/aws-crt-java/pulls).

## License

This project is licensed under the [Apache 2.0 License](./LICENSE).
