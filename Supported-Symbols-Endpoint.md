### Getting the List of Currencies from Fixer.io

```java
List<Currency> currencies = fixerApiLoader.getSupportedCurrencies();     
for(Currency currency : currencies) {    
  log.debug("{}->{}", currency.getSymbol(), currency.getDisplayName());     
}
```


