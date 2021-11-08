# KeychainPayload

``` swift
public protocol KeychainPayload: JWTPayload 
```

## Inheritance

`JWTPayload`

## Requirements

### User

``` swift
associatedtype User
```

### init(expirationDate:​user:​)

``` swift
init(expirationDate: Date, user: User) throws
```

### findUser(request:​)

``` swift
func findUser(request: Request) -> EventLoopFuture<User>
```
