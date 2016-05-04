**DebugConfig.jsonの設定について**

基本はfalseで何も起きないが、trueにすることで特定の動作をする。

## stats

true >> フレームレート等の情報を表示

## debug_mask

true >> マップのオブジェクト枠の可視化

## invincible_mode

true >> 敵に触れてもゲームオーバーにならない無敵モード

## plain_data

true >> 暗号化データを使わずに平文データでゲームを実行

false >> 暗号化されたデータでゲームを実行

## crypt_trigger

true >> ゲーム起動時(StartUpScene)にて、イベントスクリプト, CSV, セーブデータの暗号化を行う。

 - **plain_dataがtrueでないと暗号化は発動しない。**

 - **暗号化完了後、crypt_triggerとplain_dataはfalseに自動変更される。**

## DebugConfigの開発デフォルト状態

    {
        "stats":false,
        "debug_mask":false,
        "invincible_mode":false,
        "plain_data":true,
        "crypt_trigger":false
    }

## DebugConfigのリリース前暗号化起動状態

    {
        "stats":false,
        "debug_mask":false,
        "invincible_mode":false,
        "plain_data":true,
        "crypt_trigger":true
    }

## DebugConfigのリリース状態

    {
        "stats":false,
        "debug_mask":false,
        "invincible_mode":false,
        "plain_data":false,
        "crypt_trigger":false
    }