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

    "item":["itemID1", "itemID2", ...]

######アイテム装備

    "equip":["itemID1", "itemID2", ...]

######イベント

    "event":[
      ["mapID1", "eventID1"],
      ["mapID2", "eventID2"],
      ...
    ]

######フラグ
######友好度
######トロフィ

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
