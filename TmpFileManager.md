## Default configuration

By default temp files will purge automatically. Unclosed resources check and garbage collection are off. Below is the default configuration:

```
+-----------------------------------+-------------------+--------------------------------------+
| Config                            | Default           | Description                          |
+-----------------------------------+-------------------+--------------------------------------+
| setTmpFileDirectory()             | sys_get_tmp_dir() | Temp dir to store temp files         |
| setTmpFilePrefix()                | php               | Temp files prefix name               |
| setDeferredPurge()                | true              | Automatically remove temp files      |
| setUnclosedResourcesCheck()       | false             | Close opened resources on temp files |
| setGarbageCollectionProbability() | 0                 | Garbage collection probability       |
| setGarbageCollectionDivisor()     | 100               | Garbage collection divisor           |
| setGarbageCollectionLifetime()    | 3600              | Garbage collection lifetime          |
+-----------------------------------+-------------------+--------------------------------------+
```
