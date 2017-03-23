# Maltego Integration

## Supported Abusix API Endpoint

The [ContactDB](https://abusix.com/contactdb.html) API endpoint is supported.

~~The API endpoints of [LeakDB](https://leakdb.abusix.com/) were closed by [Abusix](https://twitter.com/abusix/status/813689869285396481) at the end of [January 2016](https://www.facebook.com/117459134960826/posts/1113125818727481).~~

# Maltego Configuration
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-Abusix.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration-Abusix.mtz)

## Maltego Transform Seed

The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/abusix`](https://cetas.paterva.com/TDS/runner/showseed/abusix).

### Maltego Transform Hub
![Transform Hub Configuration](https://raw.githubusercontent.com/cmlh/Maltego-Abusix/gh-pages/Images/Abusix-Transform_Hub-Local_Configuration.png)

### Maltego Transforms
All Abusix API endpoints are supported that are applicable to Maltego Entities and include the following:

1. ~~From "_E-mail Address_" `maltego.EmailAddress` To [`Abusix LeakDB`](https://leakdb.abusix.com/)~~

1. ~~From "_Phrase_" `maltego.Phrase` (representing a plaintext password) To [`Abusix LeakDB`](https://leakdb.abusix.com/)~~

1. ~~From "_Hash_" `maltego.Hash` (representing a password hashed with SHA256) To [`Abusix LeakDB`](https://leakdb.abusix.com/)~~

1. From "_IPv4 Address_" `maltego.IPv4Address` To [`Abusix ContactDB`](https://abusix.com/contactdb.html)

#### Maltego Transform Sets
~~The Maltego Transforms for [`Abusix LeakDB`](https://leakdb.abusix.com/) belong to the `Breached` Transform Set, which is shared with the [Maltego Transforms for haveibeenpwned](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/).  This Transform Set allows concurrent execution of the `Email Address` and `Password` (represented as a plaintext phrase and SHA256 hash) Maltego Transforms.~~

The Maltego Transform for [`Abusix ContactDB`](https://abusix.com/contactdb.html) belong to the `Abuse Contact` Transform Set.