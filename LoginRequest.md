# LoginRequest

``` swift
public protocol LoginRequest:​ AuthenticationRequest, ValidatableRequest
```

## Inheritance

[`AuthenticationRequest`](./AuthenticationRequest), `ValidatableRequest`

## Requirements

## hashedPasswordKey

``` swift
var hashedPasswordKey:​ KeyPath<Model, String>
```

## password

``` swift
var password:​ String
```

## logIn(on:​)

``` swift
func logIn(on request:​ Request) -> EventLoopFuture<Model>
```
