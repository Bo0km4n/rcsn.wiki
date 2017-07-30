## Download
* http://sourceforge.net/projects/contiki/files/Instant%20Contiki/
上記アドレスの `Instant Contiki 3.0` をダウンロード

## VirtualBox setup
1. Virtualbox起動
2. 新規VMを作成を選択
3. メモリは１０２４で十分
4. 既存のHDを使用 を選択
5. 解凍したInstantContiki3.0 内の `Instant_Contiki_Ubuntu_12.04_32-bit.vmdk` を選択
6. 起動
7. 初期パスワードは `user`

## jisキーボードの導入
1. 右上の歯車ボタンをクリック
2. `System Settings` クリック
3. `Text Entry` を選択
4. 左下の + ボタンをクリック
5. japanese を選択して addをクリック

## クリップボードの共有
1. VirtualBoxの起動画面(Virtuabox起動して最初にでてきた画面)からcontikiを選択して、設定ボタンをクリック
2. 画面上部のタブの高度をクリック
3. クリップボードの共有について任意のものを選択、VMを再起動
4. ホストでコピーしたものを貼り付けるときは `Ctrl + P`