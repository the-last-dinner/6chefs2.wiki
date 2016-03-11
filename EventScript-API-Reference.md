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

    "item":[itemID1(string), itemID2(string), ...]

######アイテム装備

    "equip":[itemID1(string), itemID2(string), ...]

######イベント

    "event":[
      [mapID1(string), eventID1(string)],
      [mapID2(string), eventID2(string)],
      ...
    ]

######フラグ
######友好度
######トロフィ

##callEvent