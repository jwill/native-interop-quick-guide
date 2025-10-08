# Example Projects


## Integrating with Health Connect by Android



Code from IO demo, need to bump to 0.14.2.

## LevelDB 

https://github.com/flutter/demos/tree/main/jnigen_db_native_interop

This app demonstrates a Dart standalone app that calls to a Java database.
The comments about spawning a JNI instance don't apply to Android apps. A 
notable thing to look at is the [leveldb.dart file][]. 

That was written by hand to provide a readable Dart layer between the user and JNI internals. 

## Embedding languages in Dart

It is possible via jnigen or ffigen to call/embed languages in an applications and interact with them from Dart.
This app uses Graalvm libraries to embed an [addressable JS instance][] in Dart via JNI.

https://github.com/flutter/demos/tree/main/graalvm_test_native_interop

This is the file of note to see the embedding in action.

https://github.com/flutter/demos/blob/main/graalvm_test_native_interop/bin/graalvm_test.dart

This is a what-if example, not expected to be apropros of anything.


[leveldb.dart file]:https://github.com/flutter/demos/blob/main/jnigen_db_native_interop/lib/src/leveldb.dart
[addressable JS instance]:https://www.graalvm.org/latest/reference-manual/js/
