## pathに関する問題 macosx
http://qiita.com/marumaru/items/ca801c957986302f6fe6

## オプションに関する問題 macosx
http://qiita.com/DQNEO/items/fa0783f4c8daf6398077

## ubuntu version
ソースからビルドする
参照　http://qiita.com/DQNEO/items/3613cc1d87c01121a9e2

そしてパスを通す

# ubuntuでのビルド方法　*超重要
* http://ttanimu.blogspot.jp/2013/06/gcc_25.html

1. `sudo apt-get install libssl-dev`
2. `gcc [ファイル名] -lcrypto -lssl`

このオプションつける順番が違うとコンパイルできない。なんでやねん！！！