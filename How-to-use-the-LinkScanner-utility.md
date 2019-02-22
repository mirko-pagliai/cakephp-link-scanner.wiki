
First of all, you have to instantiate the `LinkScanner` class, passing the fullbase url (from which the scan will start) as argument:

    $LinkScanner = new LinkScanner('http://google.com');

If the argument is not passed or if it's `null`, the [`App.fullBaseUrl`](https://book.cakephp.org/3.0/en/development/configuration.html#general-configuration) value will be used.

Alternatively, you can also use the `setFullBaseUrl()` method later:

    $LinkScanner = new LinkScanner();
    $LinkScanner = $LinkScanner->setFullBaseUrl('http://google.com');

The `LinkScanner` class uses the [`InstanceConfigTrait`](https://api.cakephp.org/3.7/class-Cake.Core.InstanceConfigTrait.html) and then you can set up the configuration using the [`setConfig()`](https://api.cakephp.org/3.7/class-Cake.Core.InstanceConfigTrait.html#_setConfig) method.  
You can check the [default configuration](https://mirko-pagliai.github.io/cakephp-link-scanner/class-LinkScanner.Utility.LinkScanner.html#$_defaultConfig) in our API. Example:

    $LinkScanner = new LinkScanner('http://google.com');
    $LinkScanner->setConfig('maxDepth', 2);

The method can also accept an array, so for example:

    $LinkScanner = new LinkScanner('http://google.com');
    $LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);

The class owns the `$Client` property, which is an instance of the `\Cake\Http\Client` and will be used to make each GET request.  
Also in this case it is possible to use the `setConfig()` method ([default configuration for the `Client` class](https://api.cakephp.org/3.7/class-Cake.Http.Client.html#$_defaultConfig)). Example:

    $LinkScanner = new LinkScanner('http://google.com');
    $LinkScanner->Client->setConfig('timeout', 3);

Now you can start scanning, using the `scan()` method.  
A complete example:

    $LinkScanner = new LinkScanner('http://google.com');
    $LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
    $LinkScanner->Client->setConfig('timeout', 3);
    $LinkScanner->scan();

This means that:
- the scan will take place starting from `http://google.com`;
- the scan will have a maximum depth of 2 levels;
- external links will not be followed (against the initial URL);
- the `Client` who will make the GET requests will use a 3 second timeout.

When the scan is completed, you can export the results with the `export()` method. Continuing the previous example:

    $exported = $LinkScanner->export(TMP . ' my_results');

After the scan, you can get some `LinkScanner` properties. Full example:

    $LinkScanner = new LinkScanner('http://google.com');
    $LinkScanner->setConfig(['externalLinks' => true, 'maxDepth' => 2]);
    $LinkScanner->Client->setConfig('timeout', 3);
    $LinkScanner->scan();
    $exported = $LinkScanner->export();

    print PHP_EOL;
    print 'Fullbase: ' . $LinkScanner->fullBaseUrl . PHP_EOL;
    print 'Hostname: ' . $LinkScanner->hostname . PHP_EOL;
    print 'Startime: ' . (new Time($LinkScanner->startTime))->nice() . PHP_EOL;
    print 'Endtime: ' . (new Time($LinkScanner->endTime))->nice() . PHP_EOL;
    print 'Exported to: ' . $exported;

Output:

    Fullbase: http://google.com
	Hostname: google.com
	Startime: Feb 22, 2019, 1:16 PM
	Endtime: Feb 22, 2019, 1:16 PM
	Exported to: /tmp/cakephp-link-scanner/results_google.com_1550841387


The `LinkScanner` owns the `$ResultScan` property (a `ResultScan` instance), which at the end of the scan will be populated with results.
In fact, each scanned url becomes a `ScanEntity` instance and will be added to the `ResultScan` instance.  
`ResultScan` extends `Cake\Collection\Collection` and then you can use [all the methods described in the CookBook](https://book.cakephp.org/3.0/en/core-libraries/collections.html).

## Event list
The `LinkScanner` can trigger a number of events:

* `LinkScanner.afterScanUrl` will be triggered after a single url is scanned;
* `LinkScanner.beforeScanUrl` will be triggered before a single url is scanned;
* `LinkScanner.foundLinkToBeScanned` will be triggered  when other links to be scanned are found;
* `LinkScanner.foundRedirect` will be triggered if a redirect is found;
* `LinkScanner.resultsImported` will be triggered when the results have been exported;
* `LinkScanner.responseNotOk` will be triggered when a single url is scanned and the response is not ok;
* `LinkScanner.resultsExported` will be triggered when the results have been exported;
* `LinkScanner.scanStarted` will be triggered before the scan starts;
* `LinkScanner.scanCompleted` will be triggered after the scan is finished.