# LoginRequest

``` swift
public protocol LoginRequest: AuthenticationRequest, ValidatableRequest 
```

## Inheritance

[`AuthenticationRequest`](./AuthenticationRequest), `ValidatableRequest`

## Default Implementations

### `logIn(on:errorOnWrongPassword:currentDate:)`

``` swift
static func logIn(
        on request: Request,
        errorOnWrongPassword: @escaping @autoclosure () -> Error,
        currentDate: Date = Date()
    ) -> EventLoopFuture<AuthenticationResponse<Model>> 
```

## Requirements

### Model

``` swift
typealias Model = User
```

### hashedPasswordKey

``` swift
static var hashedPasswordKey: KeyPath<Model, String> 
```

### password

``` swift
var password: String 
```

### logIn(on:​)

``` swift
func logIn(on request: Request) -> EventLoopFuture<Model>
```
