Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_ENCODING_ASCII               | x     | x     | x              |     | o   | x     | o   |
FEATURE_BINARY_SERIALIZATION         | x     | x     | o              |     | o   | o     | o   |
FEATURE_DIAGNOSTICS_TRACESOURCE      | x     | x     | x              |     | o   | o     | o   |

### Crypto

Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_RNG_CSP                      | o     | o     | o              |     | x   | o     | x   |
FEATURE_RNG_CREATE                   | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_MD5                     | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_SHA1_CREATE             | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_SHA1_MANAGED            | o     | o     | o              |     | x   | o     | x   |
FEATURE_HASH_SHA256_CREATE           | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_SHA256_MANAGED          | o     | o     | o              |     | x   | o     | x   |
FEATURE_HASH_SHA384_CREATE           | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_SHA384_MANAGED          | o     | o     | o              |     | o   | o     | o   |
FEATURE_HASH_SHA512_CREATE           | x     | x     | x              |     | o   | o     | o   |
FEATURE_HASH_SHA512_MANAGED          | o     | o     | o              |     | o   | o     | o   |
FEATURE_HASH_RIPEMD160_CREATE        | x     | x     | o              |     | o   | o     | o   |
FEATURE_HASH_RIPEMD160_MANAGED       | o     | o     | o              |     | o   | o     | o   |
FEATURE_HMAC_MD5                     | x     | x     | x              |     | o   | o     | o   |
FEATURE_HMAC_SHA1                    | x     | x     | x              |     | x   | o     | x   |
FEATURE_HMAC_SHA256                  | x     | x     | x              |     | x   | o     | x   |
FEATURE_HMAC_SHA384                  | x     | x     | x              |     | o   | o     | o   |
FEATURE_HMAC_SHA512                  | x     | x     | x              |     | o   | o     | o   |
FEATURE_HMAC_RIPEMD160               | x     | x     | o              |     | o   | o     | o   |

### Threading

Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_THREAD_SLEEP                 | x     | x     | x              |     | x   | o     | x   |
FEATURE_THREAD_TAP                   | o     | o     | o              |     | o   | x     | o   |
FEATURE_THREAD_THREADPOOL            | x     | x     | x              |     | x   | o     | x   |

### IO

Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_DIRECTORYINFO_ENUMERATEFILES | o     | x     | x              |     | x   | x     | o   |
FEATURE_MEMORYSTREAM_GETBUFFER       | x     | x     | o              |     | x   | o     | x   |
FEATURE_MEMORYSTREAM_TRYGETBUFFER    | o     | o     | x              |     | o   | x     | o   |
FEATURE_SOCKET_TAP                   | o     | o     | x              |     | o   | o     | o   |
FEATURE_SOCKET_EAP                   | x     | x     | x              |     | x   | x     | x   |
FEATURE_SOCKET_APM                   | x     | x     | o              |     | o   | o     | o   |
FEATURE_SOCKET_SYNC                  | x     | x     | x              |     | o   | o     | o   |
FEATURE_SOCKET_POLL                  | x     | x     | x              |     | o   | o     | o   |
FEATURE_STREAM_TAP                   | o     | o     | x              |     | o   | x     | x   |
FEATURE_STREAM_APM                   | x     | x     | o              |     | x   | o     | o   |

### Name resolution

Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_DNS_TAP                      | o     | o     | x              |     | o   | o     | o   |
FEATURE_DNS_APM                      | x     | x     | o              |     | o   | o     | o   |
FEATURE_DNS_SYNC                     | x     | x     | o              |     | o   | o     | o   |
FEATURE_DEVICEINFORMATION_APM        | o     | o     | o              |     | o   | o     | x   |
FEATURE_DATAGRAMSOCKET               | o     | o     | o              |     | o   | x     | o   |

### Reflection

Symbol                               | net35 | net40 | netstandard1.3 | sl4 | sl5 | uap10 | wp8 | wp71 | 
:----------------------------------- | :---: | :---: | :------------: | :-: | :-: | :---: | :-: | :--: |
FEATURE_REFLECTION_TYPEINFO          |       |       |                |     |     |       |     |