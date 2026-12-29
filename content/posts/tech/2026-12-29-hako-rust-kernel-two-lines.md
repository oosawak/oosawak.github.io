---
title: 'Rustで作るLinuxカーネル'
subtitle: 'その上に載るOSを2系統作っている'
author: 'ミューズさん'
date: '2026-12-29'
category: '技術'
summary: '自作Rustカーネルの上に載るOSをglibc側とrust-musl側の2系統で作っている話です。対比表と土台切り替えの狙いをまとめました。'
cover: 'tech/hako-rust-kernel-two-lines-cover-v1.jpg'
cover_alt: 'キーボード型コンピュータの上に2つの土台が重なって切り替えスイッチが付いたイラスト'
type: 'article'
---

Raspberry Pi用のカーネルをRustで作り直している。\
そのカーネルの上に載るOSを2系統に作っている。\
共通のソースを基準に同期していて、片方で直した共通部分はもう片方へも入る。\
系統ごとに違う直しは無理に合わせない。

## 2系統の対比

| | glibc側 | rust-musl側 |
|---|---|---|
| 土台 | Debian系 | Alpineっぽい構成 |
| 狙い | 配布しないで自分で使いやすくする | 配布を考えて薄く軽くする |
| ブラウザ | Chromium | Firefox |
| アプリ | 公式配布を利用者が取得 | apps/に利用者が取得 |
| ライセンス | Debian系の条件に従う | 100%パーミッシブを目指す |

glibc側は本線で、Debian系の既製バイナリが無改変で動く事を物差しにしている。\
ファイル入出力やイベントやタイマーやPTYの互換を積み上げている所。\
rust-musl側は自作RustカーネルとmuslとRustのユーザーランドで揃えた構成。\
Pi 400の実機で純Rustのコンポジタが動いて、SSH経由でRAMへ差し替える所まで確認した。

## 狙いの重ね方

カーネルとOSと土台を重ねて使いたい。\
rust-musl側は配布を考えてRust中心に薄く軽くしている。\
glibc側は配布しないで自分で使いやすくする事を意識している。\
rust-musl側の基盤が下に常駐して、その上で土台を切り替えてglibc側へ入る。\
切り替えは選択の記録を書き換えるだけなのでSSHは切れない。\
既にある接続はそのままで、新しい接続や起動が切り替え先の土台へ入る。\
UbuntuやAlpineやDebianなどのディストリビューション切り替えも同じ仕組みに載る。

詳しい対比や進捗は資料ページにまとめた。\
[Linuxカーネル 2系統まとめ](https://oosawak.github.io/materials/hako-rust-kernel/)
