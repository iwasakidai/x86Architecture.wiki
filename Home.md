Welcome to the x86Architecture wiki!

# 開発環境構築
## 背景
テキストが想定している環境は32bitで実行する環境はGitHub Spaces(Ubuntu 64bit)。
なので書かれているコマンドはそのままだと64bit環境ではエラーになる。

## 実際例
テキストに載っていたコマンド：
```
gcc -Wl,--entry=func,--oformat=binary \
    -nostdlib -fno-asynchronous-unwind-tables \
    -o casm-c-sample.bin casm-c-sample.c
```
### 各オプションの説明
* `-o casm-c-sample.bin`
* `-Wl,--entry=func,--oformat=binary`
  + `--entry=func`
  + `--oformat=binary`
* `-nostdlib`
* `-fno-asynchronous-unwind-tables`

これをそのまま実行すると
...
32bit機械語を出力するためのパッケージをインストール
```
sudo apt install gcc-multilib libc6-dev-i386
```
この後に実行すると
```
@iwasakidai ➜ /workspaces/x86Architecture/Chapter1 (main) $ gcc -m32 -Wl,--entry=func,--oformat=binary -nostdlib -fno-asynchronous-unwind-tables -o casm-c-sample.bin casm-c-sample.c
/usr/bin/ld: /tmp/ccOXFtW4.o: in function `func':
casm-c-sample.c:(.text+0xc): undefined reference to `_GLOBAL_OFFSET_TABLE_'
collect2: error: ld returned 1 exit status
```
### `undefined reference to ``_GLOBAL_OFFSET_TABLE_'` の解消

