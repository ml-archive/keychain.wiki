# ForgotPasswordRequest

``` swift
public protocol ForgotPasswordRequest:​ ValidatableRequest
```

## Inheritance

`ValidatableRequest`

## Requirements

## sendToken(\_:​user:​config:​request:​)

``` swift
static func sendToken(_ token:​ String, user:​ Config.JWTPayload.User, config:​ Config, request:​ Request) -> EventLoopFuture<Void>
```

## findUser(request:​)

``` swift
func findUser(request:​ Request) -> EventLoopFuture<Config.JWTPayload.User?>
```
