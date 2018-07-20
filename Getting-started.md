It takes two lines of code to get the latest exchange rates:

```java
FixerApiLoader fixerApiLoader = (baseUrl, accessKey, baseCurrency);    
List<ExchangeRate> rates = fixerApiLoader.getLatest();
```

where : 

* **baseUrl** is the URL of Fixer.io web service. Depending on your subscription plan, this can be one of the following:
    * http://data.fixer.io/api/
    * or, https://data.fixer.io/api/

* **accessKey** is the unique identification key of your Fixer.io account

* **baseCurrency** is the base currency that will serve to calculations

To get a detailed description of each web service, please read the pages related to the endpoints:
* [Supported Symbols Endpoint](https://github.com/lico/jFixer/wiki/Supported-Symbols-Endpoint)
* [Latest Endpoint](https://github.com/lico/jFixer/wiki/Latest-Endpoint)
* [Historical Endpoint](https://github.com/lico/jFixer/wiki/Historical-Endpoint)
* [Time-Series Endpoint](https://github.com/lico/jFixer/wiki/Time-Series-Endpoint)
* [Fluctuation Endpoint](https://github.com/lico/jFixer/wiki/Fluctuation-Endpoint)
* [Conversion Endpoint](https://github.com/lico/jFixer/wiki/Conversion-Endpoint)

Also, you can read the [documentation](https://fixer.io/documentation) at Fixer.io.