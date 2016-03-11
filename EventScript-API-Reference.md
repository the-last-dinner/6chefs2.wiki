#制御系
##sequence
逐次処理

    "type":"sequence",
    "action":[action1, action2, ...]

##spawn
並列処理

    "type":"spawn",
    "action":[action1, action2, ...]    
##if
条件分岐

    "type":"if",
    "condition":[cond1, cond2, ...],
    "action":[action1, action2, ...]

`"condition":[cond1, cond2, ...]`に判定したい内容を記述する

######アイテム所持
アイテムを所持しているかどうか

    "item":["itemID1", "itemID2", ...]

######アイテム装備
アイテムを装備しているかどうか

    "equip":["itemID1", "itemID2", ...]

######イベント
指定のイベントを見ているかどうか

    "event":[
      ["mapID1", "eventID1"],
      ["mapID2", "eventID2"],
      ...
    ]

######フラグ
イベントのステータス(フラグ)が特定の値と一致しているかを判断

    "flg":[
      ["mapID1", "eventID1", status1],
      ["mapID2", "eventID2", status2],
      ...
    ]
自分自身のフラグのみを参照したい場合は以下のように省略できる

    "flg":status1

######友好度
指定のキャラの友好度が指定の値であるかどうか

    "status":[
      ["charaID1", status1],
      ["charaID2", status2],
      ...
    ]
######トロフィ
指定のトロフィーを獲得済みかどうか

    "trophy":["trophyID1", "trophyID2", ...]

1つのトロフィーのみを参照したい場合は以下のように省略できる

    "trophy":"trophyID1"

##callEvent
他のイベントを発動

    "type":"callEvent",
    "eventID":"eventID"

別ファイルにあるイベントを発動したい場合は

    "type":"callEvent",
    "className":"ファイル名",
    "eventID":"eventID"

`ファイル名`には`.json`を含めない。
`eventID`は数字じゃなくても大丈夫

#キャラクター系
##changeDirection
向きを変える

    "type":"changeDirection",
    "direction":"向き"

`向き`は

|上|左|下|右|
|---|---|---|---|
|UP|LEFT|DOWN|RIGHT|
のように指定する

##charaWalk
##charaWalkTo
