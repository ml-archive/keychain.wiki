# RegisterRequest

``` swift
public protocol RegisterRequest: AuthenticationRequest, ValidatableRequest 
```

## Inheritance

[`AuthenticationRequest`](./AuthenticationRequest), `ValidatableRequest`

## Default Implementations

### `register(on:currentDate:)`

``` swift
static func register(
        on request: Request,
        currentDate: Date = Date()
    ) -> EventLoopFuture<AuthenticationResponse<Model>> 
```

## Requirements

### Model

``` swift
typealias Model = User
```

### register(on:​)

``` swift
func register(on request: Request) -> EventLoopFuture<AccessKeychainConfig.JWTPayload.User>
```
