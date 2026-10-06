> **This page describes the API before 1.0** (up to 0.25, under the RNFetchBlob names). For 1.0 see [Home](Home), the [README](https://github.com/RonRadtke/react-native-blob-util#readme) and [Migrating from 0.x](Migrating-from-0.x).

# RNFetchBlob.net

- [getCookies](#user-content-getcookieshoststring-domainstring--string-)
- [removeCookies](#user-content-removecookiesshoststring)


## getCookies(host:string):{ [domain:string] : string }

`0.10.0` **REMOVED IN `0.11.0`**

Get cookies of a specific domain.

### host:?string

The domain of the cookies to return.

## removeCookies(host:string)

`0.10.3`**REMOVED IN `0.11.0`**

Remove cookies for a specific domain, if `host` is not specified remove all cookies.

### host:?string

The domain of the cookies to remove.