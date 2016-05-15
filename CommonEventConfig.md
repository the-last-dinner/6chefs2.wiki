`config/CommonEvent.json` について

## 概要
CommonEventScriptのincludeファイルを登録できる
使いたいチャプターの指定をする (ローディング時間節約のため)

## 構文
`config/CommonEvent.json`の記述例

    [
      {
        "name":"CommonEvent", // ファイル名
        "chapter":{
          "0":false, // Chapter0は読み込まない
          "1":true, // Chapter1は読み込む
          "2":true, // Chapter2は読み込む
        }　// それ以外は読み込まない (読み込まないChapterは書かなくてもいい)
      },
      {
        "name":"Equipment", // ファイル名
        "chapter":{
          "all":true　// 全部の章で読み込む
        }
      }
    ]