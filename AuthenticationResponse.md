# AuthenticationResponse

``` swift
public struct AuthenticationResponse<User> 
```

## Initializers

### `init(user:accessToken:refreshToken:)`

``` swift
public init(
        user: User,
        accessToken: String,
        refreshToken: String
    ) 
```

## Properties

### `user`

``` swift
public let user: User
```

### `accessToken`

``` swift
public let accessToken: String
```

### `refreshToken`

``` swift
public let refreshToken: String
```

## Methods

### `map(_:)`

``` swift
public func map<T>(_ transformUser: (User) throws -> T) rethrows -> AuthenticationResponse<T> 
```

### `flatMap(_:)`

``` swift
public func flatMap<T>(
        _ transformUser: (User) -> EventLoopFuture<T>
    ) -> EventLoopFuture<AuthenticationResponse<T>> 
```
