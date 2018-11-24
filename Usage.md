#### Initialization

```swift
import SwiftyInsta
```

#### Use builder to create API Handler:

```swift
let handler = try! APIBuilder()
.createBuilder()
.setHttpHandler(config: .default)
.setRequestDelay(delay: .default)
.setUser(user: user)
.build()
```

#### Login
```swift
try? handler.login { (result) in
// result: Result<LoginResultModel>
}
```

#### Logout
```swift
try? handler.logout { (result) in
// result: Result<Bool>
}
```

#### Get User
```swift
try? handler.getUser(username: "username", completion: { (result) in
// result: (Result<UserModel>)
})
```

#### Get User Followers
```swift
// searchQuery: search for specific username
// paginationParameter: number of pages to read followers from.
try handler.getUserFollowers(username: "", paginationParameter: PaginationParameters.maxPagesToLoad(maxPages: 15), searchQuery: "", completion: { (result) in
// result: Result<[UserShortModel]>
})
```