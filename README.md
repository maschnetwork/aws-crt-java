# AWS CRT Java

[![License](https://img.shields.io/github/license/awslabs/aws-crt-java)](https://github.com/awslabs/aws-crt-java/blob/main/LICENSE)
[![Maven Central](https://img.shields.io/maven-central/v/software.amazon.awssdk.crt/aws-crt)](https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt/)

Java bindings for the [AWS Common Runtime](https://docs.aws.amazon.com/sdkref/latest/guide/common-runtime.html) -- a collection of high-performance C libraries that power networking, cryptography, and protocol support across AWS SDKs.

## Overview

AWS CRT Java provides JNI bindings over the native AWS Common Runtime libraries, giving Java applications direct access to highly optimized, battle-tested C implementations. It is the foundation for the [AWS SDK for Java 2.x](https://github.com/aws/aws-sdk-java-v2) HTTP client and is designed to deliver lower latency, reduced memory usage, and higher throughput compared to pure-Java alternatives.

### Key Features

- **HTTP Client** -- HTTP/1.1 and HTTP/2 connection management with connection pooling
- **MQTT 3.1.1 and MQTT 5 Clients** -- Full-featured clients for AWS IoT Core
- **S3 Client** -- High-throughput S3 transfers with automatic multipart upload/download and transfer acceleration
- **Authentication** -- AWS request signing (SigV4/SigV4a) and credential providers
- **Cryptography and Checksums** -- Hashing (SHA-256, MD5), HMAC, and checksum (CRC32, CRC32C, CRC64) utilities
- **Event Stream** -- Support for the AWS event stream protocol
- **TLS** -- Native TLS using OS-level libraries (Schannel on Windows, Secure Transport on macOS, [s2n-tls](https://github.com/aws/s2n-tls) on Linux)
- **Cross-Platform** -- Pre-built native libraries for Linux, macOS, Windows, and Android

## Table of Contents

- [Requirements](#requirements)
- [Installing](#installing)
- [Platform-Specific JARs](#platform-specific-jars)
- [FIPS Compliance](#fips-compliance)
- [Building from Source](#building-from-source)
  - [Linux/Unix](#linuxunix)
  - [macOS](#macos)
  - [Windows](#windows)
  - [Android](./android/ANDROID.md)
- [Documentation](#documentation)
- [Samples](#samples)
- [System Properties](#system-properties)
- [TLS Behavior](#tls-behavior)
- [Testing](#testing)
- [IDEs](#ides)
- [Debugging](#debugging)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Requirements

- **Java**: JDK 8 or above (ensure `JAVA_HOME` is set)
- **Build tool**: [Maven](https://maven.apache.org/) or [Gradle](https://gradle.org/)

Additional requirements for building native code from source are listed in the [Building from Source](#building-from-source) section.

## Installing

### Maven

```xml
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>LATEST</version>
</dependency>
```

Find the latest version on [Maven Central](https://search.maven.org/artifact/software.amazon.awssdk.crt/aws-crt/).

### Gradle

```kotlin
implementation("software.amazon.awssdk.crt:aws-crt:LATEST")
```

### Building and Installing Locally

From the `aws-crt-java` directory:

```sh
mvn install
```

## Platform-Specific JARs

The default `aws-crt` JAR on Maven Central is a large "uber" JAR containing compiled native libraries for all supported platforms (Windows, Linux, macOS, etc.). If JAR size is a concern, you can select a smaller platform-specific JAR by setting the `<classifier>`.

### Using a Platform-Specific Classifier

```xml
<!-- Platform-specific Linux x86_64 JAR (smaller) -->
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>LATEST</version>
    <classifier>linux-x86_64</classifier>
</dependency>
```

```xml
<!-- "Uber" JAR that works on all platforms (larger, default) -->
<dependency>
    <groupId>software.amazon.awssdk.crt</groupId>
    <artifactId>aws-crt</artifactId>
    <version>LATEST</version>
</dependency>
```

### Available Classifiers

| Classifier | Auto-Detect |
|---|---|
| `linux-x86_64` | Yes |
| `linux-x86_32` | Yes |
| `linux-aarch_64` | Yes |
| `linux-armv6` | No |
| `linux-armv7` | No |
| `linux-x86_64-musl` | No |
| `linux-aarch_64-musl` | No |
| `linux-armv7-musl` | No |
| `osx-x86_64` | Yes |
| `osx-aarch_64` | Yes |
| `windows-x86_64` | Yes |
| `windows-x86_32` | Yes |
| `fips-where-available` | No |

### Auto-Detect with os-maven-plugin

The [os-maven-plugin](https://github.com/trustin/os-maven-plugin) can automatically detect your platform's classifier at build time.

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
        <version>LATEST</version>
        <classifier>${os.detected.classifier}</classifier>
    </dependency>
</dependencies>
```

> **Note:** The auto-detected `linux-arm_32` classifier is not supported. You must specify `linux-armv6` or `linux-armv7` explicitly. Additionally, musl vs. glibc detection is not supported; if deploying to a musl-based system, you must specify the classifier manually.

## FIPS Compliance

The `fips-where-available` classifier provides an "uber" JAR with FIPS compliance on select platforms.

Platforms without FIPS compliance are also included in this JAR for compatibility. Use `CRT.isFIPS()` at runtime to verify you are running on a FIPS-compliant platform.

**FIPS-compliant platforms:**
- `linux-aarch_64`
- `linux-x86_64`

**Not FIPS-compliant:**
- `linux-armv6`, `linux-armv7`, `linux-armv7-musl`, `linux-aarch_64-musl`, `linux-x86_32`, `linux-x86_64-musl`, `osx-aarch_64`, `osx-x86_64`, `windows-x86_32`, `windows-x86_64`

> [!WARNING]
> The classifier, and the set of platforms with FIPS compliance, are subject to change in the future.

## Building from Source

All platforms require cloning the repository and initializing submodules:

```sh
git clone https://github.com/awslabs/aws-crt-java.git
cd aws-crt-java
git submodule update --init --recursive
mvn compile
```

### Linux/Unix

**Requirements:**
- Clang 3.9+ or GCC 4.4+
- CMake 3.1+
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

**Quick start (Debian/Ubuntu):**

```sh
apt-get install cmake3 maven openjdk-8-jdk-headless -y
```

### macOS

**Requirements:**
- CMake 3.1+
- Ninja
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

**Quick start (Homebrew):**

```sh
brew install maven cmake
```

### Windows

**Requirements:**
- Visual Studio 2015 or above
- CMake 3.1+
- JDK 8+ (ensure `JAVA_HOME` is set)
- Maven

**Quick start (Chocolatey):**

```sh
choco install maven
```

> **Note:** Run the build from a VS Developer Command Prompt, or run `VCVARSALL.BAT` in your current shell so CMake can find Visual Studio.

### Android

See the [Android build guide](./android/ANDROID.md).

## Documentation

Full API documentation is available at: [https://awslabs.github.io/aws-crt-java/](https://awslabs.github.io/aws-crt-java/)

## Samples

The repository includes sample applications under the [`samples/`](./samples) directory:

- **[CustomKeyOps](./samples/CustomKeyOps)** -- Demonstrates custom private key operations for TLS
- **[MQTT5](./samples/mqtt5)** -- MQTT 5 client usage examples
- **[S3](./samples/s3)** -- S3 transfer examples

## System Properties

| Property | Description |
|---|---|
| `aws.crt.log.level` | Log level. Options: `None`, `Fatal`, `Error`, `Warn` (default), `Info`, `Debug`, `Trace` |
| `aws.crt.log.destination` | Log destination. Options: `Stderr` (default), `Stdout`, `File`, `None` |
| `aws.crt.log.filename` | Log file path. Used when `aws.crt.log.destination` is `File` |
| `aws.crt.libc` | (Linux only) Override C library detection. Options: `musl`, `glibc` |
| `aws.crt.lib.dir` | Directory where CRT extracts its native library. Defaults to `java.io.tmpdir` |
| `aws.crt.memory.tracing` | Memory tracing level. `0` (default, none), `1` (track bytes), `2` (detailed). Enables `CRT.nativeMemory()` and `CRT.dumpNativeMemory()` |

## TLS Behavior

The CRT uses native libraries for TLS rather than Java's Secure Socket Extension (JSSE), KeyStore, or TrustStore:

| Platform | TLS Implementation |
|---|---|
| Windows | [Schannel (Windows Security)](https://learn.microsoft.com/en-us/windows/win32/security) |
| macOS / iOS | [Secure Transport (Apple Security)](https://developer.apple.com/documentation/security) |
| Linux / Unix | [s2n-tls](https://github.com/aws/s2n-tls) |

If you need to add certificates to the trust store, add them to your **OS trust store**. The CRT does not use the Java TrustStore. For more customization, see [TlsContextOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsContextOptions.html) and [TlsConnectionOptions](https://awslabs.github.io/aws-crt-java/software/amazon/awssdk/crt/io/TlsConnectionOptions.html).

### macOS-Specific TLS Behavior

On macOS, once a private key is used with a certificate, that certificate-key pair is imported into the Mac Keychain. All subsequent uses of that certificate will use the stored private key and ignore anything passed in programmatically. Beginning in v0.6.6, when a stored private key from the Keychain is used, the following message is logged at the `info` level:

```
static: certificate has an existing certificate-key pair that was previously imported into the Keychain.  Using key from Keychain instead of the one provided.
```

## Testing

Many tests require AWS credentials and IoT resources. Tests that require unavailable environment variables are silently skipped.

### Environment Variables

Set environment variables before running tests:

```sh
export ENV_VARIABLE_NAME="<variable value>"
```

Many tests require that you have configured an [AWS IoT Thing](https://console.aws.amazon.com/iot).

**Partial list of environment variables:**

| Variable | Description |
|---|---|
| `AWS_TEST_MQTT311_IOT_CORE_HOST` | AWS IoT service endpoint hostname for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_CERT` | Path to the IoT thing certificate for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_RSA_KEY` | Path to the IoT thing private key for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_CERT` | Path to the IoT thing EC-based certificate for MQTT3 |
| `AWS_TEST_MQTT311_IOT_CORE_ECC_KEY` | Path to the IoT thing ECC private key for MQTT3 (should contain only the ECC Private Key section for macOS compatibility) |
| `AWS_TEST_MQTT311_ROOT_CA` | Path to the root certificate |
| `AWS_TEST_HTTP_PROXY_HOST` | Hostname of HTTP proxy |
| `AWS_TEST_HTTP_PROXY_PORT` | Port of HTTP proxy |
| `NETWORK_TESTS_DISABLED` | Set to disable tests that require network access |

See the `SetupTestProperties()` function in [CrtTestFixture.java](https://github.com/awslabs/aws-crt-java/blob/main/src/test/java/software/amazon/awssdk/crt/test/CrtTestFixture.java) for the full list of supported environment variables.

### Persistent Test Configuration via Maven Settings

Test properties can also be set in your Maven settings file (typically `~/.m2/settings.xml`):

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
        <!-- ... etc ... -->
      </properties>
    </profile>
  </profiles>
</settings>
```

## IDEs

- **CLion**: Build once with Maven, then import the project as a [Compilation Database Project](https://www.jetbrains.com/help/clion/compilation-database.html). CMake exports a compilation database at `target/cmake-build/compile_commands.json`.
- **VS Code**: Detects the Java project automatically. If you have the CMake extension installed, point it at `CMakeLists.txt` to use the compilation database.
- **IntelliJ IDEA**: Import as a Maven project. Java and Kotlin debugging works with built-in tooling.

## Debugging

Java and Kotlin tests can be debugged using the built-in tooling in VS Code and IntelliJ. Native code debugging requires additional setup.

### Debugging Native Code

1. Find your `mvn` launch script (e.g., `realpath $(which mvn)`) and extract the Java command line from it. This varies between Maven versions.

   Example for Maven 3.6.0 on Linux:

   ```sh
   /path/to/java -classpath /usr/share/java/plexus-classworlds-2.5.2.jar \
     -Dclassworlds.conf=/usr/share/maven/bin/m2.conf \
     -Dmaven.home=/usr/share/maven \
     -Dlibrary.jansi.path=/usr/share/maven/lib/jansi-native \
     -Dmaven.multiModuleProjectDirectory=. \
     org.codehaus.plexus.classworlds.launcher.Launcher \
     test -DforkCount=0 -Ddebug.native \
     -Dtest=HttpClientConnectionManager#testMaxParallelConnections
   ```

   Important flags:
   - `-DforkCount=0` -- Prevents Maven from forking a separate process for tests, so your debugger stays attached to the right process.
   - `-Ddebug.native` -- Tells CMake to compile the JNI bindings and native libraries in debug mode. Without this flag, libraries are compiled in release mode with symbols (useful for stack traces but less helpful for live debugging).

2. Set the executable in your debugger to your Java binary (e.g., `/usr/bin/java`).
3. Set the parameters to the ones extracted from the `mvn` script above.
4. Set the working directory to the `aws-crt-java` root directory.
5. **Windows only**: You may need to manually load the PDB via the Modules window in Visual Studio. The PDB file is located in `target/cmake-build/lib/windows/<arch>`.

## Security

If you discover a potential security issue, please refer to the [security policy](https://github.com/awslabs/aws-crt-java/security/policy). Please do **not** create a public GitHub issue for security vulnerabilities.

## Contributing

We welcome contributions and feedback! Please read our [contributing guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md) before submitting pull requests or issues.

## License

This library is licensed under the [Apache 2.0 License](LICENSE).
