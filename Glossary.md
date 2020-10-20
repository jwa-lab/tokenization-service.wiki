1. [Token](#token)
2. [Tokenization Service](#tokenization-service)
3. [Tokenization Service Fast Storage](#tokenization-service-fast-storage)
4. [Tokenization Service Persistent Storage](#tokenization-service-persistent-storage)
5. [Custodian](#custodian)
6. [Tokenization Service User](#tokenization-service-user)
7. [Token User](#token-user)

### Token

A Token is an item, asset or collectible that completely contains all its relevant information. A Token is the unit managed by the Tokenization Service.
Tokens can be of any kind, such as a game collectible, a representation of a physical object, a

### Tokenization Service

The Tokenization Service is the service in the JWA Platform that manages tokens. It can persist them in the Fast Storage  or in the Persistent Storage based on the business needs. It can retrieve a token and all its past modifications. It can search for multiple tokens given a search request. It can transfer tokens between users and applications. It's accessed via the JWA Airlock and using a NATS interface.

### Tokenization Service Fast Storage

The Fast Storage is the way the Tokenization service can quickly store tokens and changes to tokens. The storage is fast and cheap and highly available making it the preferred storage for tokens. Only when tokens need changes to be persisted "for ever" will they be stored in the Persistent Storage

### Tokenization Service Persistent Storage

The Persistent Storage is where tokens are persisted "for ever". Tokens, their data, owner etc. are persisted in a blockchain technology when its owner determines that its current value must be materialized, either for long-term safe keeping, exchange, etc.

### Custodian

A Custodian is a legal entity that guarantees safe keeping of tokens. A Custodian offers a service to a token owner, guaranteeing that the token will never be lost and will forever be attributed to its legal owner. A token can be exchanged between custodians but some termsT and conditions apply.

### Tokenization Service User

A User of the service can be an application or video game. A user may in turn have their own users. A Tokenization Service User is usually not a physical person but rather an "account" having access to a number of tokens that can be made available to their own users. A Tokenization Service User is usually a Software that access tokens using a programmatic interface.

### Token User

A Token User is most often a physical person accessing tokens via a video game or application. The Token User is the end user and owner of a token. A Token User may delegate ownership of a token to a Custodian either directly or via a Tokenization Service User.