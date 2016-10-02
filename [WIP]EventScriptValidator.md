EventScriptValidatorの説明をここに書く予定です

# Resouces/config/EventScriptValidator.json
簡単な例->バリデーションルール->enumでバリデーションルール追加->応用例
の順で書いて行く

## enums
独自で列挙型のルールを作ることができる。

例えば、

directionと指定した場合に`"RIGHT", "LEFT", "UP", "DOWN"` のいずれかでないとならない、

messageOptionと指定した場合には、`"reaction"` 都指定されていなければならない

の場合は以下のように指定する。
```
{
  "enums": {
    "direction": ["RIGHT", "LEFT", "UP", "DOWN"],
    "messageOption": ["reaction"]
  }
}
```

## events
changeMapの例
```
{
  "enums": {
    "direction": ["RIGHT", "LEFT", "UP", "DOWN"],
  },
  "events": {
    "changeMap": {
      "require": ["mapID", "x", "y"],
      "member": {
        "mapID": ["stoi"],
        "x": ["int"],
        "y": ["int"],
        "direction": ["direction"],
        "eventID": ["stoi"]
      }
    },
    
  }
}
```