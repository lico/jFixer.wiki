## Instantiating the API

'''
FixerApiLoader fixerApiLoader = (baseUrl, accessKey, baseCurrency);
'''
where **baseUrl** is the URL of Fixer.io web service, can be:
* http://data.fixer.io/api/
* or, https://data.fixer.io/api/
**accessKey** is the unique identification key of your Fixer.io account
**baseCurrency** is the base currency that will serve to calculations

## Supported Symbols Endpoint : Getting the List of Currencies from Fixer.io
'''
List<Currency> currencies = fixerApiLoader.getSupportedCurrencies();
'''

## Latest Endpoint : Getting the most recent rates for a currency
'''
List<ExchangeRate> rates = fixerApiLoader.getLatest();
or
List<ExchangeRate> rates = fixerApiLoader.getLatest("USD,JPY,CAD");
or
List<ExchangeRate> rates = fixerApiLoader.getLatest(arrayListOfCurrencies);
'''



