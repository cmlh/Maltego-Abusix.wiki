# Maltego Transform

## Supported Abusix API Endpoints

1. [ContactDB](https://abusix.com/contactdb.html)

1. [LeakDB](https://leakdb.abusix.com/)

## Maltego Configuration
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-Abusix.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration-Abusix.mtz)

### Maltego Transforms
All Abusix API endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`Abusix LeakDB`](https://leakdb.abusix.com/)

1. From "_Phrase_" `maltego.Phrase` (representing a password) To [`Abusix LeakDB`](https://leakdb.abusix.com/)

1. From "_IPv4 Address_" `maltego.IPv4Address` To [`Abusix ContactDB`](https://abusix.com/contactdb.html)

### Maltego Transform Set
The Maltego Transforms for [`Abusix LeakDB`](https://leakdb.abusix.com/) belong to the `Breached` Transform Set, which is shared with the [Maltego Transforms for haveibeenpwned](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/).  This Transform Set allows concurrent execution of the `Email Address` and `Password` (represented as a phrase) Maltego Transforms.

The Maltego Transforms for [`Abusix ContactDB`](https://abusix.com/contactdb.html) belong to the `WHOIS Abuse Contact` Transform Set.

 