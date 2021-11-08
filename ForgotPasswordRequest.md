# ForgotPasswordRequest

``` swift
public protocol ForgotPasswordRequest: ValidatableRequest 
```

## Inheritance

`ValidatableRequest`

## Default Implementations

### `sendToken(on:currentDate:)`

``` swift
static func sendToken(on request: Request, currentDate: Date = Date()) -> EventLoopFuture<Void> 
```

## Requirements

### Config

``` swift
associatedtype Config: KeychainConfig
```

### sendToken(\_:​user:​config:​request:​)

``` swift
static func sendToken(
        _ token: String,
        user: Config.JWTPayload.User,
        config: Config,
        request: Request
    ) -> EventLoopFuture<Void>
```

### findUser(request:​)

``` swift
func findUser(request: Request) -> EventLoopFuture<Config.JWTPayload.User?>
```
