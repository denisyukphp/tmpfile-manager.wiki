- [Default configuration](#default-configuration)
- [Removing temp files](#removing-temp-files)

## Default configuration

You can configure TmpFileManager with config builder.

```php
<?php

use Bulletproof\TmpFileManager\ConfigBuilder;
use Bulletproof\TmpFileManager\TmpFileManager;

$config = (new ConfigBuilder())
    ->setTmpFileDirectory(sys_get_temp_dir())
    ->setTmpFilePrefix('php')
    ->setDeferredPurge(true)
    ->setUnclosedResourcesCheck(false)
    ->setGarbageCollectionProbability(0)
    ->setGarbageCollectionDivisor(100)
    ->setGarbageCollectionLifetime(3600)
    ->build()
;

$tmpFileManager = new TmpFileManager($config);
```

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

## Removing temp files

When `setDeferredPurge()` is true temp files will purge automatically.

```php
<?php

use Bulletproof\TmpFile\TmpFile;
use Bulletproof\TmpFileManager\TmpFileManager;

$tmpFileManager = new TmpFileManager();

/** @var TmpFile $tmpFile */
$tmpFile = $tmpFileManager->createTmpFile();
```

You can remove temp files by manual with `removeTmpFile()` method:

```php
$tmpFileManager->removeTmpFile($tmpFile);
```

If you need to purge all temp files by force call `purge()`:

```php
$tmpFileManager->purge();
```