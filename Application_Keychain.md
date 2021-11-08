# Application.Keychain

``` swift
struct Keychain 
```

## Methods

### `config(for:)`

``` swift
public func config<T: KeychainConfig>(for jwkIdentifiableType: T.Type) -> T 
```

### `configure(signer:config:)`

``` swift
public func configure<T: KeychainConfig>(signer: JWTSigner, config: T) 
```
