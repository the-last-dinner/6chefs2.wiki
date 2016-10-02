EventScriptValidator.jsonの書き方

`Resouces/config/EventScriptValidator.json`

# 概要
ファイルの中身はenumsセクションとeventsセクションに分かれる。
```
{
  "enums": {
    // 独自バリデーション定義
  },
  "events": {
    // イベントごとのバリデーション設定
  }
}
```

# バリデーションルール
| 指定方法 | バリデーション内容 |
|:-----------|:------------|
|string|文字列|
|stoi|数字の文字列|
|int|整数|
|double|小数|
|object|jsonのオブジェクト|
|array|配列|
|{...}|jsonのオプジェクト、再帰チェック用|
|[...]|配列、再帰チェック用|
|その他|enumsで指定したルールを適用できる|

# イベントバリデーション指定
## jsonオブジェクトバリデーション
### require
createEnemyというイベントにobjIDとcharaIDが必須の場合
```
{
 "events": {
    "createEnemy": {
      "require": ["objID", "charaID"]
    }
  }
}
```
createEnemyというイベントにobjIDとcharaIDもしくは、enemyIDとcharaIDのどちらかの組み合わせが必要な場合
```
{
 "events": {
    "createEnemy": {
      "require": [
        ["objID", "charaID"],
        ["enemyID", "charaID"]
      ]
    }
  }
}
```
### member
createEnemyというイベントに設定値として、objID, charaID, enemyID, x, yが使える場合
```
{
 "events": {
    "createEnemy": {
      "require": [
        // 以下のどちらかの組み合わせが必要
        ["objID", "charaID"], // objID and charaID
        ["enemyID", "charaID"] // enemyID and charaID
      ],
      "member": {
        "objID": ["string"], // objIDは、文字列が許可される
        "charaID": ["stoi"], // charaIDは、数字の文字列が許可される
        "enemyID": ["stoi"], // enemyIDは、数字の文字列が許可される
        "x": ["int", "double"], // xは整数か小数が許可される
        "y": ["int", "double"], // yは整数か小数が許可される
      }
    }
  }
}
```
## 再帰バリデーション
### オブジェクト
再帰的にrequireとmemberを指定できる

testEventはhogeとpogeのメンバーを持てて、hogeは必須である。

pogeは文字列か整数でなけれなならなく

hogeは文字列のメンバーhageを必須とするオブジェクトでなければならない例
```
{
  "events": {
    "testEvent": {
      "require": ["hoge"],
      "member": {
        "poge": ["string", "int"],
        "hoge": [{
          "require": ["hage"],
          "member": {
            "hage": ["string"]
          }
        }]
      }
    }
  }
}
```
### 配列
"memberName": [rule1, rule2, ....]

["string"] -> 要素の全てが文字列の要素数任意の配列(要素が1つの場合は要素数任意の配列)

["string", "int"] -> 要素数が2で順番に文字列、整数の配列 (要素が2つ以上だとそれに応じた要素の型の並びとなる)

```
"memberName": [["string"], "string"] // 文字列の配列か文字列のどちらかであればいい
```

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
    }
  }
}
```