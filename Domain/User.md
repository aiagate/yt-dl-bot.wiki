# User Domain

## Entity

```mermaid
classDiagram
  User o-- EntityId
  User o-- UserName
  User o-- DiscordUserId

  class User{
    -EntityId _id
    -UserName _user_name
    -DiscordUserId _discord_user_id
    +validate()
  }
  subgraph
  class EntityId{
    +ULID Id
    +validate()
  }
  class UserName{
    +str user_name
    +validate()
  }
  class DiscordUserId{
    +str discord_user_id
    +validate()
  }
```

## Relation
