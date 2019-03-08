
- [How to use the `LinkScanner` utility](#how-to-use-the-linkscanner-utility)
- [Export and import results](#export-and-import-results)
- [Interact and manipulate results](#interact-and-manipulate-results)
- [How to use the cache](#how-to-use-the-cache)
- [Event list](#event-list)
- [The scanning process chart](#the-scanning-process-chart)

## How to use the `LinkScanner` utility
First of all, you have to instantiate the `LinkScanner` class, passing the full base url (from which the scan will start) as argument:
```php
$LinkScanner = new LinkScanner('http://google.com');
```

If the argument is not passed or if it's `null`, the [`App.fullBaseUrl`](https://book.cakephp.org/3.0/en/development/configuration.html#general-configuration) value will be used.

Alternatively, you can also use the `setFullBaseUrl()` method later:
```php
$LinkScanner = new LinkScanner();
$LinkScanner = $LinkScanner->setFullBaseUrl('http://google.com');
```

The `LinkScanner` class uses the [`InstanceConfigTrait`](https://api.cakephp.org/3.7/class-Cake.Core.InstanceConfigTrait.html) and then you can set up the configuration using the [`setConfig()`](https://api.cakephp.org/3.7/class-Cake.Core.InstanceConfigTrait.html#_setConfig) method.  You can check the [default configuration](https://mirko-pagliai.github.io/cakephp-link-scanner/class-LinkScanner.Utility.LinkScanner.html#$_defaultConfig) in our API. Example:
```php
$LinkScanner = new LinkScanner('http://google.com');
$LinkScanner->setConfig('maxDepth', 2);
```

The `setConfig()` method can also accept an array, so for example:
```php
$LinkScanner = new LinkScanner('http://google.com');
$LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
```

The `LinkScanner` class owns the `$Client` property, which is an instance of the `\Cake\Http\Client` and will be used to make each GET request.  
Also in this case it is possible to use the `setConfig()` method ([default configuration for the `Client` class](https://api.cakephp.org/3.7/class-Cake.Http.Client.html#$_defaultConfig)). Example:
```php
$LinkScanner = new LinkScanner('http://google.com');
$LinkScanner->Client->setConfig('timeout', 3);
```

Now you can start scanning, using the `scan()` method.  A complete example:
```php
$LinkScanner = new LinkScanner('http://google.com');
$LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
$LinkScanner->Client->setConfig('timeout', 3);
$LinkScanner->scan();
```

This means that:
- the scan will take place starting from `http://google.com`;
- the scan will have a maximum depth of 2 levels;
- external links will not be followed (against the initial URL);
- the `Client` who will make the GET requests will use a 3 second timeout.

After the scan, you can get some `LinkScanner` properties. A full example:
```php
$LinkScanner = new LinkScanner('http://google.com');
$LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
$LinkScanner->Client->setConfig('timeout', 3);
$LinkScanner->scan();

print PHP_EOL;
print 'Fullbase: ' . $LinkScanner->fullBaseUrl . PHP_EOL;
print 'Hostname: ' . $LinkScanner->hostname . PHP_EOL;
print 'Startime: ' . (new Time($LinkScanner->startTime))->nice() . PHP_EOL;
print 'Endtime: ' . (new Time($LinkScanner->endTime))->nice();
```

Output:
```
Fullbase: http://google.com
Hostname: google.com
Startime: Feb 22, 2019, 1:16 PM
Endtime: Feb 22, 2019, 1:16 PM
```

## Export and import results
When the scan is completed, you can export the `LinkScanner` instance (and its results) with the `export()` method. This method takes as a single argument a path where you want to export; if it's `null`, the filename will be generated automatically.   
The `export()` method returns the path of the export file. Continuing from the previous example:
```php
$exported = $LinkScanner->export(TMP . ' my_results');
```

It is right to point out that not only the raw results are exported, but the whole `LinkScanner` instance, with its properties and with the scan results.

Instead, you can import the results using the `import()` method, which takes a path as the only argument.  
This method can be called statically and returns a `LinkScanner` instance:
```php
$LinkScanner = LinkScanner::import(TMP . ' my_results');
```

## Interact and manipulate results
The `LinkScanner` instance owns the `$ResultScan` property (a `ResultScan` instance), which at the end of the scan will be populated with results. 
`ResultScan` extends `Cake\Collection\Collection` and so you can use [all the `Collection` methods described in the CookBook](https://book.cakephp.org/3.0/en/core-libraries/collections.html).

In fact, each scanned url becomes a `ScanEntity` instance and will be added to the `ResultScan` instance.  In other words, the `$ResultScan`  property contains a collection of results, where each result is a `ScanEntity` instance.

Each `ScanEntity` instance has these properties:
-  `code`, integer, the HTTP status code (eg `200` or `404`);
- `external`, boolean, `true` if is an external link (compared to the full base url);
- `location`, string, the location header (for the url that are redirect);
- `type`, string, the response type (eg `text/html; charset=UTF-8`);
- `url`, string, the current url;
- `referer`, string or `null`, the referer.

Moreover, a `ScanEntity` instance can call all the methods of the [`Cake\Http\Client\Response`](https://api.cakephp.org/3.7/class-Cake.Http.Client.Response.html) class, thanks to the `__call()` method. 

On this wiki you can find some [examples for `ResultScan`](https://github.com/mirko-pagliai/cakephp-link-scanner/wiki/Examples-for-ResultScan).

## How to use the cache
The `LinkScanner` uses the [HTTP Client](https://book.cakephp.org/3.0/en/core-libraries/httpclient.html) to make requests and get responses, which are inspected and processed one by one.  
This can take a lot of resources and generate a lot of network traffic. For this
reason, you can cache responses (except for error responses).

By default, the cache is active. You can enable or disable it using the `cache` option. Example:
```php
$LinkScanner = new LinkScanner('http://google.com');
//Disables the cache
$LinkScanner->setConfig('cache', false);
//Re-enables the cache
$LinkScanner->setConfig('cache', true);
```

`LinkScanner` will use the homonymous cache engine [defined in its bootstrap file](https://github.com/mirko-pagliai/cakephp-link-scanner/blob/master/config/bootstrap.php#L15).

If you want to use your own cache engine or if you want to use a different configuration than the default one, then you have to configure the `LinkScanner` cache engine **before** loading the plugin. Example:
```php
Cache::setConfig('LinkScanner, [
    'className' => 'File',
    'duration' => '+1 day',
    'path' => CACHE,
    'prefix' => 'link_scanner_',
]);
```

For more information on how to configure a cache engine, please refer to the 
[Cookbook](https://book.cakephp.org/3.0/en/core-libraries/caching.html#configuring-cache-engines).

## Event list
The `LinkScanner` can trigger some events:
* `LinkScanner.afterScanUrl` will be triggered after a single url is scanned;
* `LinkScanner.beforeScanUrl` will be triggered before a single url is scanned;
* `LinkScanner.foundLinkToBeScanned` will be triggered when other links to be scanned are found;
* `LinkScanner.foundRedirect` will be triggered if a redirect is found;
* `LinkScanner.resultsImported` will be triggered when the results have been exported;
* `LinkScanner.responseNotOk` will be triggered when a single url is scanned and the response is not ok;
* `LinkScanner.resultsExported` will be triggered when the results have been exported;
* `LinkScanner.scanStarted` will be triggered before the scan starts;
* `LinkScanner.scanCompleted` will be triggered after the scan is finished.

## The scanning process chart
This chart illustrates the entire scanning process.

![Scanning process char](https://raw.githubusercontent.com/mirko-pagliai/cakephp-link-scanner/master/char.gif)