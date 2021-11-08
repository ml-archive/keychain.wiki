# KeychainConfig

``` swift
public protocol KeychainConfig 
```

## Default Implementations

### `authenticator`

``` swift
public static var authenticator: some JWTAuthenticator 
```

### `makeToken(for:on:currentDate:)`

``` swift
public static func makeToken(
        for user: JWTPayload.User,
        on request: Request,
        currentDate: Date = Date()
    ) throws -> String 
```

### `makeToken(for:on:currentDate:)`

``` swift
public func makeToken(
        for user: JWTPayload.User,
        on request: Request,
        currentDate: Date = Date()
    ) throws -> String 
```

### `makeToken(on:currentDate:)`

``` swift
public static func makeToken(
        on request: Request,
        currentDate: Date = Date()
    ) throws -> String 
```

### `makeToken(on:currentDate:)`

``` swift
public func makeToken(
        on request: Request,
        currentDate: Date = Date()
    ) throws -> String 
```

## Requirements

### JWTPayload

``` swift
associatedtype JWTPayload: KeychainPayload
```

### jwkIdentifier

``` swift
static var jwkIdentifier: JWKIdentifier 
```

### expirationTimeInterval

``` swift
var expirationTimeInterval: TimeInterval 
```
