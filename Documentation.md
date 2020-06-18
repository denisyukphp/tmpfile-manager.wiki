- [Default configuration](#default-configuration)
- [Removing temp files](#removing-temp-files)
- [Usage in CLI](#usage-in-cli)
- [Check unclosed resources](#check-unclosed-resources)
- [Garbage collection](#garbage-collection)
- [Custom handlers](#custom-handlers)
- [Advanced usage](#advanced-usage)

## Default configuration

You can configure TmpFileManager with config builder. By default temp files will purge automatically. Unclosed resources check and garbage collection are off. Below is the default configuration:

```php
<?php

use Bulletproof\TmpFileManager\TmpFileManager;
use Bulletproof\TmpFileManager\ConfigBuilder;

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

## Check unclosed resources

TmpFileManager can close open resources automatically before purge temp files. Configure `setUnclosedResourcesCheck()` to true.

```php
<?php

use Bulletproof\TmpFile\TmpFile;
use Bulletproof\TmpFileManager\TmpFileManager;
use Bulletproof\TmpFileManager\ConfigBuilder;

$config = (new ConfigBuilder())
    ->setUnclosedResourcesCheck(true)
    ->build()
;

$tmpFileManager = new TmpFileManager($config);

for ($i = 0; $i < 10; $i++) {
    /** @var TmpFile $tmpFile */
    $tmpFile = $tmpFileManager->createTmpFile();
    
    $fh = fopen($tmpFile, 'r+');
    
    fwrite($fh, random_bytes(1024));
    
    // ...
}
```

## Garbage collection

The probability is calculated by using probability/divisor, e.g. 1/100 means there is a 1% chance that the garbage collection process start. *Lifetime* is seconds after which temp files will be seen as garbage and potentially cleaned up. 

```php
<?php

use Bulletproof\TmpFileManager\TmpFileManager;
use Bulletproof\TmpFileManager\ConfigBuilder;

$config = (new ConfigBuilder())
    ->setGarbageCollectionProbability(1)
    ->setGarbageCollectionDivisor(100)
    ->setGarbageCollectionLifetime(3600)
    ->build()
;
```

Garbage collector process will start before new the instance of TmpFileManager:

```php
$tmpFileManager = new TmpFileManager($config);
```

Also you can start garbage collection process with only handler:

```php
$handler = $config->getGarbageCollectionHandler();

$handler($config);
```

## Custom handlers

Define your handlers to get more control for manage temp files. Each handler implements yourself interface.

```php
<?php

use Bulletproof\TmpFileManager\ConfigBuilder;
use Bulletproof\TmpFileManager\DeferredPurgeHandler\DeferredPurgeHandler;
use Bulletproof\TmpFileManager\UnclosedResourcesHandler\UnclosedResourcesHandler;
use Bulletproof\TmpFileManager\GarbageCollectionHandler\GarbageCollectionHandler;

$config = (new ConfigBuilder())
    ->setDeferredPurgeHandler(new DeferredPurgeHandler())
    ->setUnclosedResourcesHandler(new UnclosedResourcesHandler())
    ->setGarbageCollectionHandler(new GarbageCollectionHandler())
    ->build()
;
```

## Advanced usage

 Rewrite interfaces and set your dependencies.

```php
<?php

use Bulletproof\TmpFileManager\Config;
use Bulletproof\TmpFileManager\ConfigBuilder;
use Bulletproof\TmpFileManager\ConfigInterface;
use Bulletproof\TmpFileManager\Container;
use Bulletproof\TmpFileManager\ContainerInterface;
use Bulletproof\TmpFileManager\TmpFileHandler;
use Bulletproof\TmpFileManager\TmpFileHandlerInterface;
use Bulletproof\TmpFileManager\TmpFileManager;
use Symfony\Component\Filesystem\Filesystem;

/** @var ConfigInterface $config */
$config = new Config(new ConfigBuilder());

/** @var ContainerInterface $container */
$container = new Container();

/** @var TmpFileHandlerInterface $tmpFileHandler */
$tmpFileHandler = new TmpFileHandler(new Filesystem());

$tmpFileManager = new TmpFileManager($config, $container, $tmpFileHandler);
```