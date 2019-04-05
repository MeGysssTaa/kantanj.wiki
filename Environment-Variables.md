kantanj provides a really handy class [Env](https://github.com/MeGysssTaa/kantanj/blob/master/src/main/java/me/darksidecode/kantanj/system/Env.java) in package `me.darksidecode.kantanj.system` that allows you to read optional and/or required environment variables with ease.


## Under the hood

All envs are `String`s by default, and methods like `getVarLong`, for example, work by converting them using Java's String parse utils (e.g. `Long#parseLong`). A `NumberFormatException` is thrown whenever kantanj is unable to parse an environment variable into a specified desired value type. Such exceptions should be treated as invalid input.

> **NOTE:** `Boolean` values are parsed in an untraditional way. The value is first lowercased, and then compared to either `1`/`yes`/`true` or `0`/`no`/`false`, which result in `true` and `false` values respectively. All other values (e.g. `dsfsdfj`) will be regarded as input errors, and a `NumberFormatException` will be thrown.


## Optional envs

*Variables that have a set default/fallback value, and that are not required to be present at runtime.*

The basic concept is: `Optional<TYPE> getVarTYPE(String key)`. For example:

```java
// Try to get environment variable "CHAT_APP_HOST". And if it is not present, just use "localhost".
// Then do basically the same for the port, expected to be stored in "CHAT_APP_PORT".
String host = Env.getVarString("CHAT_APP_HOST").orElse(() -> "localhost");
int port = Env.getVarInteger("CHAT_APP_PORT").orElse(() -> 8085);
```


## Required envs

*Variables with instant type conversion (without the intermediate `Optional` thing) that do not have a set default/fallback value and that are required to be present at runtime.*

The basic concept is: `TYPE requireVarTYPE(String key)`. For example:

```java
// A NoSuchElementException is thrown if any of the requested envs is missing.
long pid = Env.requireVarLong("SOME_SPECIAL_PID");
boolean autoKill = Env.requireVarBoolean("AUTO_KILL");
```