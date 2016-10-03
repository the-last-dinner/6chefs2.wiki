# 目次
- [制御系](#制御系)
 - [sequence](#sequence)
 - [spawn](#spawn)
 - [if](#if)
   - [アイテム所持](#アイテム所持)
    - [アイテム装備](#アイテム装備)
    - [イベント](#イベント)
    - [フラグ](#フラグ)
    - [友好度](#友好度)
    - [トロフィ](#トロフィ)
 - [callEvent](#callEvent)
- [キャラクター系](#キャラクター系)
 - [changeDirection](#changeDirection)
 - [charaWalk](#charaWalk)
 - [charaWalkTo](#charaWalkTo)
- [マップオブジェクト系](#マップオブジェクト系)
 - [setMovable](#setMovable)
- [フラグ系](#フラグ系)
 - [giveItem](#giveItem)
- [敵系](#敵系)
 - [createEnemy](#createEnemy)
- [Scene系](#Scene系)
 - [infoAssert](#infoAssert)
- [Camera系](#Camera系)
 - [setCamera](#setCamera)

# 制御系
## sequence
逐次処理
```
{
  "type":"sequence",
  "action":[action1, action2, ...]
}
```


## spawn
並列処理
```
{
    "type":"spawn",
    "action":[action1, action2, ...]
}
```


## if
条件分岐
```
{
    "type":"if",
    "condition":[cond1, cond2, ...],
    "action":[action1, action2, ...]
}
```
`"condition":[cond1, cond2, ...]`に判定したい内容を記述する

#### アイテム所持
アイテムを所持しているかどうか
```
  "item":["itemID1", "itemID2", ...]
```

#### アイテム装備
アイテムを装備しているかどうか
```
  "equip":["itemID1", "itemID2", ...]
```

#### イベント
指定のイベントを見ているかどうか
```
  "event":[
    ["mapID1", "eventID1"],
    ["mapID2", "eventID2"],
      ...
  ]
```

#### フラグ
イベントのステータス(フラグ)が特定の値と一致しているかを判断
```
  "flg":[
    ["mapID1", "eventID1", status1],
    ["mapID2", "eventID2", status2],
    ...
  ]
```
自分自身のフラグのみを参照したい場合は以下のように省略できる
```
  "flg":status1
```

#### 友好度
指定のキャラの友好度が指定の値であるかどうか
```
  "status":[
    ["charaID1", status1],
    ["charaID2", status2],
    ...
  ]
```

#### トロフィ
指定のトロフィーを獲得済みかどうか
```
  "trophy":["trophyID1", "trophyID2", ...]
```

1つのトロフィーのみを参照したい場合は以下のように省略できる
```
  "trophy":"trophyID1"
```


## callEvent
他のイベントを発動
```json
{
  "type":"callEvent",
  "eventID":"eventID"
}
```

別ファイルにあるイベントを発動したい場合は
```json
{
  "type":"callEvent",
  "className":"ファイル名",
  "eventID":"eventID"
}
```
ファイル名には`.json`を含めない。
`eventID`は数字じゃなくても大丈夫


## repeat
繰り返し処理
```
{
  "type":"repeat",
  "times":"(int)回数",
  "action":[action1, action2, ...]
}
```

---

# キャラクター系
## changeDirection
向きを変える
```json
{
  "type":"changeDirection",
  "direction":"向き"
}
```
向きは
|上|左|下|右|
|---|---|---|---|
|UP|LEFT|DOWN|RIGHT|
のように指定する

## charaWalk
向き、歩数を指定して歩行
```json
{
  "type":"charaWalk",
  "direction":"向き",
  "steps":"(int)歩数"
}
```

速度を変えたい場合
```
  "speed":倍率
```

後ろ向きに歩かせる場合
```
  "option":"back"
```
を追加で指定

## charaWalkTo
指定座標へ歩行
```
{
  "type":"charaWalkTo",
  "x":x座標,
  "y":y座標,
  "speed":倍率
}
```

---

# マップオブジェクト系
## setMovable
指定されたオブジェクトを押せるようにしたり押せないようにしたりする
```json
{
    "type":"setMovable",
    "objID":"102",
    "movable":true
}
```
`"movable":false`で押せなくなる

---

# フラグ系
## giveItem
ex) ダイゴローからシュカへアイテム渡し
```json
{
    "type":"giveItem",
    "fromCharaID": "5",
    "toCharaID": "7"
}
```
現在の主人公からアイテムを渡す場合は、`fromCharaID`を省略してもいい
ex) 現在の主人公のアイテムをシュカに渡す
```json
{
    "type":"giveItem",
    "toCharaID": "7"
}
```

---

# 敵系
## createEnemy
```json
{
    "type":"createEnemy",
    "objID": "オブジェクトID",
    "charaID": "キャラクターID",
    "direction": "向き",
    "movePattern": "追跡アルゴリズムの種類ID",
    "times": "(int) 消えるまでに必要なマップ移動回数",
    "speed": "(float?) スピード倍率",
    "pathID": "最初に目指す移動経路オブジェクトID"
}
```
#### 向き
|上|左|下|右|
|---|---|---|---|
|UP|LEFT|DOWN|RIGHT|

#### 追跡アルゴリズム
|ID|名前|説明|
|---|---|---|
|0|Cheap Chaser|主人公がいる位置に直線的に向かう、当たり判定を躱せない|
|3|Perfect Random|完全にランダムに動く|
|4|Scouter|移動経路オブジェクトに沿って移動し、主人公を見つけ次第Chaserに切り替える|
|5|Chaser|主人公がいる位置に当たり判定を躱しながら最短距離向かう|

---

# Scene系
## infoAssert
デバッグログを出す
```json
{
  "type": "infoAssert",
  "text": "未来ずら〜"
}
```

---

# Camera系
## setCamera
カメラが追従するオブジェクトを設定する
```json
{
  "type": "setCamera",
  "objID": "100"
}
```

objIDに"hero"は設定できない。  
その代わり、objIDを指定しなかった場合は主人公が設定される