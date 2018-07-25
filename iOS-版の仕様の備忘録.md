## 挙動について
挙動については、iOS用のMusicアプリを参考にして作成しています。

## 再生リスト
* 再生リストの名前の文字数に制限はない。例えば _アルファベットのa～zとA～Zを全部打ち込んだ52文字でも入力可能_ である。
### 再生モード
* ランダム再生時、再生済みの曲は除外されていく。
### Dropbox にある曲を再生する
* Dropbox にある曲を再生する時は、再生する時に毎回Dropboxにアクセスしてダウンロードしてから再生している。[参照先](https://github.com/ryotayama/Hayaemon/issues/294#issuecomment-402308176)


## 広告非表示
* Apple IDアカウントに紐付いている為、一度非表示にすればアカウントを変えない限り非表示にする事ができる。
* 機種変更などで再度表示されてしまった場合は、「メニュー」→「広告を非表示にする」→「購入済み」を選択する事で非表示にする事ができる。

## iOS のUIデザインのヒント
Ver. 2.50時点でUIデザインに準拠していない箇所がいくつかあるのでメモ。
* [ユーザインターフェイスのデザインのヒント](https://developer.apple.com/design/tips/jp/) - Apple Developer：日本語
* [Themes - iOS - iOS - Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/ios/overview/themes/) - Apple Developer：英語

## Ver 2.60 時点でオリジナルで作ってる画面リスト
* 再生リスト画面 
* コントロール画面 
* ループ画面 
* イコライザ画面 
* エフェクト画面 
* エフェクト詳細画面 
* 更新履歴画面 
* Dropboxのファイル選択画面 
* 歌詞表示画面