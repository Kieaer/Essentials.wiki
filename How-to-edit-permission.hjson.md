Default format
```
group name: {
    default: Set to the default group.
    prefix: Set to the group chat format. %1 is nickname, %2 is chat message.
    inheritance: Set to the inheritance group.
    permission: [
      Essential commands
    ]
  }
```

Example 1
```
myfriend: {
    inheritance: default
    admin: true
    prefix: "[purple][Friend] %1[orange] : [white]%2"
    permission: [
      spawn-core
      tp
      weather
    ]
  }
```

Example 2
```
guest: {
    default: true
    permission: [
      login
      register
    ]
  }
```

Example 3
```
noob: {
    prefix: "[NOOB] %1[orange] : [white]%2"
    permission: [
      login
      register
      status
      vote
    ]
  }
```