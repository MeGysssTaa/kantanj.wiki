It is often needed to convert currencies in code (e.g. when creating an income calculation program that accepts various currencies from various countries as input). kantanj provides an easy to implement `CurrencyConverter` skeleton (interface) and a basic [currencyconverterapi.com](https://currencyconverterapi.com) implementation, both for **free** and **premium** keys.


## Basic concepts

All currency-related stuff can be found in package `me.darksidecode.kantanj.currency`.

Use interface `CurrencyConverter` to convert a given amount of money from one currency to another and enum `Currency` for enumeration and data retrieval of a few most common/widely-used currencies. In order to convert `float amount` of money from currency `Currency from` to currency `Currency to`, use method `CurrencyConverter#convert(float, Currency, Currency)` which returns `float` — the amount of money in currency `to` approximately equivalent to the amount of money `amount` in currency `from`.


> kantanj's currency conversion API uses stuff from its networking package, and thus also requires Apache HTTP Client/Core to be present in your classpath and at runtime (package `org.apache.http`).


# SimpleCurrencyConverter

An online-based warranties-free `CurrencyConverter` implementation based on [currencyconverterapi.com](https://currencyconverterapi.com) is represented by class `SimpleCurrencyConverter`. It supports both **free** and **premium** keys. Here is a brief example of how you can convert 150.000 Japanese Yen into US Dollars (about 1.346$ is the result on the moment of writing this page — April 3 '19):

```java
CurrencyConverter converter 
                = new SimpleCurrencyConverter("your free api key"); // for premium key use: new SimpleCurrencyConverter(true, "your premium api key")

float yen = 150000f;
float usd = converter.convert(yen, Currency.JPY, Currency.USD);
// that's it!
```

**There are some special cases:** if the given amount of source money (passed in method `convert`) is zero (`0`), then zero is returned immediately without calling the online API.