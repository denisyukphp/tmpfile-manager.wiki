- [Default configuration](#default-configuration)
- [Removing temp files](#removing-temp-files)
- [Usage in CLI](#usage-in-cli)

## Default configuration

You can configure TmpFileManager with config builder. By default temp files will purge automatically. Unclosed resources check and garbage collection are off. Below is the default configuration:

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
## Usage in CLI

In CLI use `createTmpFileContext()` method to create and handle temp files. Temp files will immediately removed after finished callback.

```php
<?php

use Bulletproof\TmpFile\TmpFile;
use Bulletproof\TmpFileManager\TmpFileManager;

$tmpFileManager = new TmpFileManager();

$tmpFileManager->createTmpFileContext(function (TmpFile $tmpFile) {
    // ...
});
```