## Getting the most recent rates for a currency

The most basic usage is the following:

```java
List<ExchangeRate> rates = fixerApiLoader.getLatest();     
```

You can narrow down the list of currencies you want to get:
```java
List<ExchangeRate> rates = fixerApiLoader.getLatest("USD,JPY,CAD");    
```

Or you can use a List:
```java
List<String> symList = Arrays.asList(new String[] {"CHF", "JPY"});    
List<ExchangeRate> rates = fixerApiLoader.getLatest(arrayListOfCurrencies);
```

