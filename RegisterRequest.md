# RegisterRequest

``` swift
public protocol RegisterRequest:​ AuthenticationRequest, ValidatableRequest
```

## Inheritance

[`AuthenticationRequest`](./AuthenticationRequest), `ValidatableRequest`

## Requirements

## register(on:​)

``` swift
func register(on request:​ Request) -> EventLoopFuture<AccessKeychainConfig.JWTPayload.User>
```
