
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
- `referer`, string or `null`, the referer .

Some examples, assuming that the scan is completed, as in the previous examples (suppose I want to get the first result of the scan):
```php
debug($LinkScanner->ResultScan->first())
```
Output:
```php
########## DEBUG ##########
object(LinkScanner\ScanEntity) {
        'code' => (int) 200,
        'external' => false,
        'location' => '',
        'type' => 'text/html; charset=UTF-8',
        'url' => 'http://localhost/mirkopagliai',
        'referer' => null
}
###########################
```

Another example (suppose I want to get an array of all the scanned external urls):
```php
$externalUrls = $LinkScanner->ResultScan
	->match(['external' => true])
	->extract('url')
	->toList();
debug($externalUrls);
```
Output:
```php
########## DEBUG ##########  
[  
(int) 0 => 'http://maps.google.it/maps?hl=it&tab=wl',  
(int) 1 => 'https://play.google.com/?hl=it&tab=w8',  
(int) 2 => 'http://youtube.com/?gl=IT&tab=w1',  
(int) 3 => 'http://news.google.it/nwshp?hl=it&tab=wn',  
(int) 4 => 'https://mail.google.com/mail/?tab=wm',  
(int) 5 => 'https://drive.google.com/?tab=wo',  
(int) 6 => 'https://accounts.google.com/ServiceLogin?hl=it&passive=true&continue=http://www.google.it/',  
(int) 7 => 'https://plus.google.com/101652436578946786044'  
]  
###########################
```

Precisely, because results are a `Collection` instance, this allows you to do many useful things. Another example (suppose I want to filter all results that are neither "ok" nor a redirect, so those that are errors):
```php
$errorResults = $LinkScanner->ResultScan->filter(function($result) {
    return !$result->isOk() && !$result->isRedirect();
});

print PHP_EOL;
print 'There are ' . $errorResults->count() . ' results that are error:';
print PHP_EOL;
foreach ($errorResults->toList() as $result) {
    print $result->url . PHP_EOL;
}
```
Output:
```
There are 3 results that are error:  
http://google.it/language_tools?hl=it&authuser=0  
http://google.it/setprefdomain?prefdom=US&sig=K_04_j5dfz8-tySoeO0InK1SnshTA%3D  
http://google.it/images/branding/googlelogo/1x/googlelogo_white_background_color_272x92dp.png
```

Now a last complete example:
```php
$LinkScanner = new LinkScanner('http://google.it');
$LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
$LinkScanner->Client->setConfig('timeout', 3);
$LinkScanner->scan();

print PHP_EOL;
print 'Fullbase: ' . $LinkScanner->fullBaseUrl . PHP_EOL;
print 'Hostname: ' . $LinkScanner->hostname . PHP_EOL;
print 'Startime: ' . (new Time($LinkScanner->startTime))->nice() . PHP_EOL;
print 'Endtime: ' . (new Time($LinkScanner->endTime))->nice() . PHP_EOL;

print PHP_EOL;
print 'Total scanned URLs: ' . $LinkScanner->ResultScan->count();

//Matches external urls
$externalUrls = $LinkScanner->ResultScan->match(['external' => true]);
print PHP_EOL;
print 'There are ' . $externalUrls->count() . ' external urls.' . PHP_EOL;

//Filters all results that are neither "ok" nor a redirect,
//so those that are errors
$errorResults = $LinkScanner->ResultScan->filter(function($result) {
    return !$result->isOk() && !$result->isRedirect();
});
print 'There are ' . $errorResults->count() . ' results that are error:' . PHP_EOL;
foreach ($errorResults->toList() as $result) {
    print $result->url . PHP_EOL;
}
```

Output:
```
Fullbase: http://google.it  
Hostname: google.it  
Startime: Feb 28, 2019, 11:00 AM  
Endtime: Feb 28, 2019, 11:00 AM  

Total scanned URLs: 21  
There are 7 external urls.  
There are 3 results that are error:  
http://google.it/language_tools?hl=it&authuser=0  
http://google.it/setprefdomain?prefdom=US&sig=K_F2LhwTc3cjmZg_KC6kLN8WlQEmo%3D  
http://google.it/images/branding/googlelogo/1x/googlelogo_white_background_color_272x92dp.png
```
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