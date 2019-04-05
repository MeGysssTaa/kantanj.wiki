It may sometimes be needed to save and/or read a GZIP file, and sometimes even an **encrypted** one. kantanj provides a handy **apache commons-io** library extension to assist you in such tasks with its `FileUtils` class located in package `me.darksidecode.kantanj.system`.


## OverwriteMode enum

Whenever saving a file with kantanj's `FileUtils`, you have to provide `OverwriteMode` which defines the behavior kantanj will follow if it finds out the specified file already exists. The supported modes are:

**`THROW_STATE_EXCEPTION`** — Throw an `IllegalStateException`, specifying the existing file's absolute path.

**`DO_NOT_WRITE`** — Do nothing, and do not save the requested data. Pretend like the write method was never called.

**`OVERWRITE`** — Delete the already existing file and proceed with new data.

**`BACKUP`** — Move the already existing file to `"{orig_name}.{cur_time_millis}~"`, where `{orig_name}` denotes file's absolute path and `{cur_time_millis}` denotes, well, current time millis, with a trailing tilde `~` symbol.


## Writing/reading a GZIP-compressed file

To save a file with **GZIP compression**, use method

```java
public static void writeGZIP(File file, byte[] data, OverwriteMode overwriteMode)
```

To read it as an array of bytes, use method

```java
public static byte[] readGZIP(File gzipFile)
```


## Writing/reading an encrypted GZIP-compressed file.

**Write workflow:** compress → encrypt → save.

**Read workflow:** decrypt → decompress → return.

> kantanj uses its **Encryptor** class for encryption. [See Cryptography for details.](https://github.com/MeGysssTaa/kantanj/wiki/Cryptography)


To save a file with **GZIP compression** and **encryption**, use method

```java
public static void writeEncryptedGZIP(File gzipFile, byte[] data,
                                      Encryptor encryptor, OverwriteMode overwriteMode)
```

To read it as an array of bytes (decrypted), use method

```java
public static byte[] readEncryptedGZIP(File gzipFile, Encryptor encryptor)
```