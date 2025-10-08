# Common Issues / Error Messages

```Fatal: Trying to re-import the generated classes.
Try hiding the class(es) in import
```

This occurs if you have included a class in your `classes` block that is already
included in the set of core Java types bundled by default. For example, given 
this `jnigen.yaml` file, including `java.lang.Integer` will cause an error and
try to double import the class.

```yaml
output:
  dart:
    path: lib/gen/

source_path:
  - 'java/'
classes:
  - 'dev.dart.Example'
 #- 'java.lang.Integer'        # causes error
  - 'java.time.Instant'
  - 'java.time.ZoneOffset'
  - 'java.time.ZonedDateTime'
```

You can see the Java types that are pre-included [here](https://github.com/dart-lang/native/tree/d3c3acb4c67331e5b22010555f7d4f19d4fb5689/pkgs/jni/lib/src/lang). There are a number from `java.lang`, `java.util`, and `java.nio`.

```yaml
Build failed due to use of deleted Android v1 embedding.
```

Update your project to a more recent version of Flutter. You can do it manually but it is more failsafe to create a 
new project and copy over the needed files.
