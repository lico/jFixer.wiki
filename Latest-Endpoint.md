## Getting the most recent rates for a currency

```java
List<ExchangeRate> rates = fixerApiLoader.getLatest();     
or     
List<ExchangeRate> rates = fixerApiLoader.getLatest("USD,JPY,CAD");    
or    
List<ExchangeRate> rates = fixerApiLoader.getLatest(arrayListOfCurrencies);
```

