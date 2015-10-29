# プロジェクトの作成
あらかじめ DX ライブラリの C# 版をダウンロードして解凍しておく必要があります。
[ＤＸライブラリ置き場　ダウンロードページ](http://homepage2.nifty.com/natupaji/DxLib/dxdload.html)

## 空のプロジェクトから作る場合
1. 空のプロジェクトを作成
  * Visual C# -> Windows Desktop -> Empty Project
2. プロジェクトに "DxDLL.cs" を追加
  * Solution Explorer 内の作成したプロジェクトを右クリック -> Add -> Existing Item
  * 解凍したフォルダ内の "DxDLL.cs" を選択する
3. 実行ファイルと同じ場所に "DxLib.dll" を追加
  * <プロジェクトのフォルダ>/bin/Debug に、解答したフォルダ内の "DxLib.dll" をコピーする
4. プロジェクトのプロパティの "Output type" を "Windows Application" に変更
  * Solution Explorer 内のプロジェクトを右クリック -> Properties で設定画面が出る
5. 適当なクラスを作って public static void Main(string[] args) { } を追加
  * ただしクラス名は Main 以外 (Main にすると Main メソッドがコンストラクタと思われてエラーが出るはず)

## フォームアプリケーションから作る場合
* こちらを参考にしてください (丸投げ) -> [C#でDxLibを使う - Qiita](http://qiita.com/hart_edsf/items/0301f17e2d9acd890c5e)
