# Inside the JNIGEN.YAML file

The `jnigen.yaml` file is the place where all particulars of your `jnigen` 
configuration. It is convention to use the file name `jnigen.yaml` but rest
assured you are able to call it anything you want.

The most common sections to have in your configuration file are :
`android_sdk_config` indicating whether or not to attempt to retrieve 
dependencies from the android subproject (if it exists),
`classes` indicating the classes for which to generate bindings,
`output` indicating where to put the generated code


## Specifying sources for Dart bindings

There are a number of ways to include Java/Kotlin source code and libraries to be used by `jnigen`.

You can use the Maven build system to resolve them, either directly from the 
`jnigen.yaml` file, from the build files of an Android subproject, or by 
including the jar file or source code directly in the project.

### Understanding Maven Repositories and `jnigen` dependency management

Android projects and `jnigen` use a build tool called [Maven](https://maven.apache.org)
to resolve dependencies. Maven repositories hold collections of versioned 
libraries in a manner that is similar to [pub.dev](https://pub.dev) with one
key difference. There is only one, pub.dev, there can be any number of Maven
repositories that a build can search for a libraries.

`jnigen` can resolve libraries that are in [Google's Maven Repository](https://maven.google.com/web/index.html)
or [Maven Central](https://mvnrepository.com/).

If the library you need is not in one of those places, you will need to use 
the build.gradle(.kts) file from the Android subproject or add the jar directly.


### Understanding the `maven_downloads` block

`jnigen` prefers to generate its bindings from source code for type preservation
reasons but can also use compiled code(JAR files). 

The locator to resolve a library on Maven is made up of three parts, a group id,
an artifact id and a version number. For example,

`org.apache.pdfbox:pdfbox:2.0.26`

The following snippet shows the same dependency being resolved for the sources 
and compiled JAR code. 

```yaml
maven_downloads:
  source_deps:
    - 'org.apache.pdfbox:pdfbox:2.0.26'
  jar_only_deps: 
    - 'commons-codec:commons-codec:1.19.0'
```

For each library listed in the `source_deps` section, `jnigen` will attempt to 
download the source archive and the compiled JAR file. `jar_only_deps` will only
download the compiled JAR. Both will attempt to download the JAR files of any
transitive dependencies.

By default, these files will be downloaded into the `mvn_java/` (for source) 
and `mvn_jar/` directories, respectively. You can add files to those directly 
if you are not using the bundled system to bundle your JVM code.

### When you should use the `android_sdk_config` directive 

The android directive section specifies whether or not the `jnigen.yaml` file
should use the underlying build files for the Android platform to get 
resources to help create Dart bindings. At present, this is the recommended way
to include dependencies that use `AAR` (Android Archive) file format. 

There is no surefire way to know if the backing library uses AAR or JARs but 
generally if it is available only on Android, for example, the Jetpack libraries,
it is AAR and you should include the dependency in your Android subproject's
build.gradle(.kts) file.

If your project or package only supports Android, at the risk of less 
transparency, you can put the dependencies in the build.gradle(.kts) file. 

## Example `jnigen.yaml` files

Here are a few valid `jnigen.yaml` files with various configurations, learn more
about the possible configuration options [here](https://github.com/dart-lang/native/tree/main/pkgs/jnigen#yaml-configuration-reference).

```yaml
android_sdk_config:
  add_gradle_deps: true

output:
  dart:
    path: lib/android_utils.dart
    structure: single_file

source_path:
  - 'android/app/src/main/java'
classes:
  - 'com.example.in_app_java.AndroidUtils'
```

```yaml
android_sdk_config:
  add_gradle_deps: true
  add_gradle_sources: true

output:
  dart:
    path: lib/health_connect/

classes:
  - 'androidx.health.connect.client.HealthConnectClient'
  - 'androidx.health.connect.client.PermissionController'
  - 'androidx.health.connect.client.units.Pressure'
  - 'androidx.health.connect.client.permission.HealthPermission'
  - 'androidx.health.connect.client.records.BloodPressureRecord'
  - 'androidx.health.connect.client.PermissionController'
  - 'androidx.health.connect.client.records.metadata.Metadata'
  - 'androidx.health.connect.client.records.metadata.DataOrigin'
  - 'androidx.health.connect.client.response.InsertRecordsResponse'
  - 'androidx.health.connect.client.time.TimeRangeFilter'
  - 'androidx.health.connect.client.request.ReadRecordsRequest'
  - 'androidx.health.connect.client.response.ReadRecordsResponse'
  - 'kotlin.jvm.JvmClassMappingKt'
  - 'java.time.Instant'
  - 'java.time.ZoneOffset'
  - 'java.time.ZonedDateTime'
```

```yaml
output:
  dart:
    path: lib/graal/

classes:
  - 'org.graalvm.polyglot.Context'
  - 'org.graalvm.polyglot.Value'

maven_downloads:
  jar_only_deps:
    - 'org.graalvm.polyglot:polyglot:24.2.1'
    - 'org.graalvm.polyglot:js:24.2.2'
```

```yaml
output:
  dart:
    path: 'lib/leveldb/'

classes:
  - 'org.iq80.leveldb.DB'
  - 'org.iq80.leveldb.Options'
  - 'org.iq80.leveldb.DBIterator'
  - 'org.iq80.leveldb.impl.Iq80DBFactory'
  - 'org.iq80.leveldb.impl.SeekingIteratorAdapter'
  - 'java.io.File'

maven_downloads:
  source_deps:
    - 'org.iq80.leveldb:leveldb:0.12'
```
