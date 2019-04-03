It may often be needed by various kinds of applications to get IP (Internet Protocol) address information such as its geolocation and ISP for the sake of security and/or statistics. kantanj comes with an easy to use (like all its stuff) IP API.


## Basic concepts

kantanj's IP API is based on the free keyless [ip-api.com](http://ip-api.com) service. All of this API can be found in package `me.darksidecode.kantanj.ipapi`. Class `IPAPI` is the main utility class, that allows you to easily retrieve information on a given IP address (either `InetHostAddress` or `String`). Since [ip-api.com](http://ip-api.com) supports **internationalization** (not sure if I spelled it right, **i18n** in short, ok?), kantanj also provides you a way to retrieve IP information in a specific language. The supported languages list is enumerated in `IPAPILanguage`. The information [ip-api.com](http://ip-api.com) provides is pretty broad, so kantanj's related utils will return a special `IPAddress` object that holds all the data supported by the service (de-JSON'ed) when you call `info`.


## Rate limits

[ip-api.com](http://ip-api.com) is a free, and moreover a **keyless** service. However, it has also got requests per minute restriction, which is pretty reasonable. **kantanj respects that rate limit and automatically blocks the current thread for a set period of time** in order to prevent your (the requestor's) IP from being banned. By default, kantanj will block the thread for **30 seconds** if it counts over **145 requests in the last minute**. However, you can change this behavior as follows:


```java
// Block for 15 seconds on rate limit excess.
IPAPI.setThreadBlockTime(15, TimeUnit.SECONDS);
```

You can also disable thread blocking (rate limit respecting) at all **(not recommended)**:

```java
// Not recommended!
IPAPI.setBlockOnLimitExcess(false);
```


## Caching

kantanj will cache your request by default. An entry is automatically uncached after **1 day** after being inserted. This is designed both in order to prevent kantanj from using too much memory for these caches and to update IP data in case country/ISP/something-else changes. You can disable IPAPI caching as follows:


```java
// NOTE: this will not invalidate the current caches. If you don't want to cache anything
//       at all at any times, you should invoke this method before your first ever call to IPAPI#info
IPAPI.setEnableCaching(false);
```


## Retrieving IP address information

The main method (called by all other methods) for IP address information retrieval is

```java
public static IPAddress info(String ip, IPAPILanguage lang)
```

This method accepts two parameters: `String` — the IP address you want to learn more about, and an `IPAPILanguage` enum — the language you want the information to be displayed (localized) in. There is also a convenient method for those who don't need any localization:

```java
    public static IPAddress info(String ip) {
        return info(ip, IPAPILanguage.ENGLISH);
    }
```


Additionally, there are two convenience methods which are basically equal to the two aforementioned ones, but accept an `InetAddress` object instead of `String` (for those who are too lazy to call `InetAddress#getHostAddress`):

```java
public static IPAddress info(InetAddress address)
public static IPAddress info(InetAddress address, IPAPILanguage lang)
```

All methods return an `IPAddress` object (de-JSON'ed [ip-api.com](http://ip-api.com) response), which allows you to get IP geolocation (country, state, city, coordinates, ...) and ISP (Internet Service Provider, often also referred to as hoster) information.

For example, let's print some information about a connected `Socket`'s IP with French localization:

```java
public void handleClientConnection(Socket s) { // or whatever other method
    InetAddress addr = s.getInetAddress();
    IPAddress ipInfo = IPAPI.info(addr, IPAPILanguage.FRENCH);

    String frenchCountryName = ipInfo.getCountry();
    String ispName = ipInfo.getIsp();

    System.out.printf("Handled connection from %s (located in %s, hosted by %s)\n",
                addr.getHostAddress(), frenchCountryName, ispName);
}
```

That's it.