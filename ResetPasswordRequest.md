# ResetPasswordRequest

``` swift
public protocol ResetPasswordRequest: ValidatableRequest 
```

## Inheritance

`ValidatableRequest`

## Default Implementations

### `updatePassword(for:on:)`

``` swift
static func updatePassword(for user: Model, on request: Request) -> EventLoopFuture<Model> 
```

### `updatePassword(on:)`

``` swift
static func updatePassword(on request: Request) -> EventLoopFuture<Model> 
```

## Requirements

### Model

``` swift
associatedtype Model
```

### hashedPasswordKey

``` swift
static var hashedPasswordKey: ReferenceWritableKeyPath<Model, String> 
```

### password

``` swift
var password: String 
```
