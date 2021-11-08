# AuthenticationRequest

``` swift
public protocol AuthenticationRequest 
```

## Default Implementations

### `authenticationResponse(for:on:currentDate:)`

``` swift
static func authenticationResponse(
        for user: User,
        on request: Request,
        currentDate: Date = Date()
    ) throws -> AuthenticationResponse<User> 
```

## Requirements

### User

``` swift
typealias User = AccessKeychainConfig.JWTPayload.User
```

### AccessKeychainConfig

``` swift
associatedtype AccessKeychainConfig: KeychainConfig
```

### RefreshKeychainConfig

``` swift
associatedtype RefreshKeychainConfig: KeychainConfig
        where RefreshKeychainConfig.JWTPayload.User == User
```
