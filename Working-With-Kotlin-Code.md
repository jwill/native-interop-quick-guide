# Working with Kotlin Code

Kotlin alongside Java is a first class language for creating Android apps and 
to create JVM libraries. Kotlin is bytecode compatible but adds and remove 
features to its implementation. This level of extraction over type of the JVM 
means that things might slightly mutate when they move from Kotlin to Dart 
bindings.

## Handling top-level functions

Java disallows functions outside of a class whereas Kotlin and Dart do not.
To compensate for this mismatch, when calling these functions from Java, a
synthetic class is created using the file name. For example, given this `multiply` 
function in a file named `Example3.kt`.

```kotlin
package dev.dart

// This file is an example of package level functions

fun multiply(a: Int, b: Int) : Int {
    return a*b
}
```

The above becomes a `Example3Kt` class in Java land, it would need to be 
included in the `classes` section of `jnigen.yaml` as `dev.dart.Example3Kt`

On the Dart side, [`multiply`][] becomes a top-level function again.


## JClass vs KClass

`JClass` is a `jni` container for a reference to the `java.lang.Class` that 
is widely used in Java for reflection purposes.

However, in Kotlin, `KClass` is used instead as there are a number of 
enhancements that are specific to Kotlin. When operating in native Kotlin code,
classes will be decorated with a `KClass` automatically.

When calling Kotlin code via a Java binding, you have to do these conversions
by hand. The `kotlin.jvm.JvmClassMappingKt` class provides a `getKotlinClass`
function to do the conversion.

Below shows the code to get permissions using the KClass (`::class`) called
from Dart through the binding.


```kotlin
val permissions = setOf(
    HealthPermission.getReadPermission(BloodPressureRecord::class),
    HealthPermission.getWritePermission(BloodPressureRecord::class),
  )
```


```dart
Future<void> _checkHealthConnectPermissions() async {
    var perms = await healthConnectClient
        ?.getPermissionController().getGrantedPermissions();

    var kClass = getKotlinClass(BloodPressureRecord.type.jClass,
        T: BloodPressureRecord.type);

    var PERMISSIONS = {
      HealthPermission.getReadPermission(kClass),
      HealthPermission.getWritePermission(kClass)
    };
    
    try {
      final result = await platform.invokeMethod('checkPermissions');
      healthConnectSignal.value = result;
    } on PlatformException catch (ex) {}
  }
```

 
## Type erasure and function overloading

Kotlin and Java allow method overloading whereas Dart does not. One of the means
that `jnigen` bindings handles this is to use [`$<numeral>`][] notation to make sure
that functions don't collide.

Another thing that is at play in Java code is type erasure. That's to say that
type information is removed when bytecode is generated. Kotlin library maintainers
may choose to use the Java annotation `@JvmName` to specify that the difference.

Here's the full `Example3.kt` file from above with an overloaded `multiply` 
function.

```kotlin
package dev.dart

// This file is an example of package level functions

fun multiply(a: Int, b: Int) : Int {
    return a*b
}

// Sometimes there is a need for things to be named differently in bytecode because of things like
// type erasure.
// Here is an overriden function that takes Doubles instead of Ints

@JvmName("multiplyDouble")
fun multiply(a: Double, b: Double) : Double {
    return a*b
}
```

On the Dart side, these both `multiply` and `multiplyDouble` will be available
with the appropriate parameter lists.

## Automated function overloading with `@JvmOverloads` 

The `@JvmOverloads` annotation creates multiple overloads, omitting default 
parameters one by one starting from the end.

For the following example in Kotlin, multiple functions will be generated
with a decreasing number of parameters for the constructor and draw functions.

Constructor signatures are omitted.



```kotlin
package dev.dart

class Circle @JvmOverloads constructor(centerX: Int, centerY: Int, radius: Double = 1.0) {
    @JvmOverloads fun draw(label: String, lineWidth: Int = 1, color: String = "red") { /*...*/ }
}
```

```dart
// Draw functions

static final _id_draw = _class.instanceMethodId(
    r'draw',
    r'(Ljava/lang/String;ILjava/lang/String;)V',
  );

static final _id_draw$1 = _class.instanceMethodId(
    r'draw',
    r'(Ljava/lang/String;I)V',
  );
static final _id_draw$2 = _class.instanceMethodId(
    r'draw',
    r'(Ljava/lang/String;)V',
  );
```



[`multiply`]: https://github.com/jwill/dart-kotlin-interop/blob/c191c529ca93aa4812b2fddb20e389eb5e0be5e0/bin/dart_kotlin_interop.dart#L17
[`$<numeral>`]: https://github.com/dart-lang/native/blob/main/pkgs/jnigen/doc/java_differences.md#method-overloading
[`@JvmOverloads`]: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.jvm/-jvm-overloads/
[`@JvmName`']: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.jvm/-jvm-overloads/
