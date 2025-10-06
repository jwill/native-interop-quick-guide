# Case Study / Best Practices Converting A Plugin

1. Initial problems - age of project 
- Old flutter version
- Old architecture for Gradle on the Android side.....usually this doesn't matter but Java libraries have specific versions that they are built on
and that may be different that the maximum version the underlying version of gradle supports because an Gradle expecting Java 11 can't understand Java 17 or 21 libraries

2. Had to update the project first before doing any work that touched Java because of the Java/Gradle matrix

3. The simplest way is to create a new project and copy over dependencies and source files. 
This is manly because 

TLDR: Updating an existing plugin brings a number of concerns above creating a new greenfield plugin. In addition to learning the new Dart and Flutter APIs to enable the functionality, there are also unrelated challenges when you need to bring the plugin to current Flutter and Android versions. This document walks through moving the [`flutter_vibrate`](https://pub.dev/packages/flutter_vibrate).

`flutter_vibrate` provides APIs (via MethodChannels/PlatformChannels) to allow Flutter apps to access vibration and haptic feedback. 1.3.0 is the most recent version. It was published four years ago and targets Dart versions between 2.12.0 and 3.0.0 and Flutter version above 1.10. 

Between 1.10 and 3.35, there have been a lot of changes both in core Flutter but also on the Android side that it depends on. This document is a walkthrough of updating a plugin to a current Flutter at the same time as removing `MethodChannel`s in favor of native interop with the inline errors preserved.

## Adding `jni` and `jnigen`

Run

```shell
dart pub add jni dev:jnigen
```

to add jni and jnigen as dependencies. However the first error will show up for this plugin because `jnigen` has a minimum Dart SDK version of 3.3. That's incompatible with the current value in the `pubspec.yaml`.

```yaml
environment:
  sdk: '>=2.12.0 <3.0.0'
    flutter: ^1.10.0
```

Changing it to the following will clear the first set of errors by marking the project as a Flutter/Dart 3 project.
```yaml
environment:
  sdk: '>=3.0.0 <4.0.0'
```

To generate bindings, we need to run the setup tasks for `jni` and `jnigen`. These compile the jnigen tools for the host system. 


```shell
dart run jni:setup
dart run jnigen:setup
```


## Specifying the classes to generate bindings

To get the list of classes that needed bindings, I used everthing in the [VibrateMethodCallHandler.java](https://github.com/rodydavis/flutter_vibrate/blob/e49323334e4581a8e1a4c1b0a3be75242b8e5ecd/android/src/main/java/flutter/plugins/vibrate/VibrateMethodCallHandler.java) and [VibratePlugin.java](https://github.com/rodydavis/flutter_vibrate/blob/e49323334e4581a8e1a4c1b0a3be75242b8e5ecd/android/src/main/java/flutter/plugins/vibrate/VibratePlugin.java) besides the `io.flutter` namespace imports.

```yaml
android_sdk_config:
  add_gradle_deps: true
  add_gradle_sources: true
  android_example: "example/"

output:
  dart:
    path: 'lib/vibrate/'
    #path: 'lib/flutter_vibrate_jnigen.dart'
    #structure: single_file

classes:
  - 'android.os.Build'
  - 'android.content.Context'
  - 'android.app.Activity'
  - 'android.os.Vibrator'
  - 'android.os.VibrationEffect'
  - 'android.view.HapticFeedbackConstants'
```

Before running the config need to build the apk

```shell
cd example
flutter build apk
```

Error message: 
Build failed due to use of deleted Android v1 embedding.

This means the project is using firstly a deprecated means of embedding Flutter in Android but also a whole host of incompatibilies.


At this point you can manually update things, specifically a line in the AndroidManifest.xml file, however even with an AI code assistant, you can get yourself into a state where the build is broken and requires deep knowledge to fix.

Additionally, jnigen will be pulling from native libraries which usually track to recent Android and versions.

For all these cascading reasons, the recommendation is to rename the example project and move things over manually.

```shell
mv example/ example_old/
flutter create --platforms=ios,android vibrate_example
mv vibrate_example example/
```

Leaving the project empty is fine because we are using core Android libraries


```shell
dart run jnigen --config jnigen.yaml
```

The above will fail if you aren't running Java 17 (requirement for AGP).

After running the command, you will have generated bindings for the classes in the jnigen.yaml file.

### Migrate 
