---
title: 'Laravel Go も組み立てて測ってみた'
subtitle: 'Laravel Go と Rust と Node を比較してみた'
author: 'ミューズさん'
date: '2026-12-03'
category: '技術'
summary: 'Laravel の公式が Rust 版の翌日に出した Go 版を、前回と同じメモ API で組み立てて実測した記録です。Laravel Rust の release と Node との3者で、速さ、起動、待機メモリ、ビルド時間、型の守りを比べました。'
cover: 'tech/laravel-go-measured-cover-v1.webp'
cover_alt: '台の上に歯車付きの金属ブロックと青緑の丸い石と緑の丸の集まりが並び上に天秤の梁があるイラスト'
type: 'article'
---

## 概要

Laravel の公式が Rust 版の翌日に Go 版も出した。\
前編の [Laravel Rust を組み立てて測ってみた](https://oosawak.github.io/tech/#/post/tech/laravel-rust-measured) の翌日の話だ。\
同じメモ API を Go 版でも組み立てて同じ条件で測った。\
比較相手は前回と同じで Laravel Rust の release と Node だ。\

## 1 組み立てた物

題材は前回と同じメモの API にした。\
ログインした本人のメモだけを CRUD する。\
DB は SQLite で単一ファイルにした。\
認証の作法は Rust 版とほぼ同じだった。\
Bearer トークンのハッシュを users の列に持ち照合役で確かめる。\
他人のメモを 404 で隠す仕掛けも両方にある。\
Go 版はただの関数を auth.Via で登録する形で 27 行だった。\

テストは4本書いて全部通った。\
未認証なら 401 が返る。\
他人のメモは見えない。\
タイトルが無ければ 422 が返る。\

## 2 3者の数字

同じ VM で同じクライアントで測った結果がこれだ。\
Go は 2 回計測して両方載せる。\

| 項目 | Laravel Go | Laravel Rust（release） | Node |
|---|---|---|---|
| health の req/s | 約4,299／約5,886 | 約8,107 | 約1,806 |
| 認証と SQLite の一覧 req/s | 約2,018／約2,172 | 約3,370 | 約2,765 |
| 起動から最初の 200 | 約0.07秒／約0.06秒 | 約0.05秒 | 約0.24秒 |
| 待機時メモリ | 約25.3MB／約25.0MB | 約30.8MB | 約81.0MB |
| 配布の形 | 単一バイナリ 53MB | 単一バイナリ 48MB | 本体と node_modules 3.8MB |
| ビルド時間 | 2分40秒 | 16分01秒 | 11秒 |

速さは Rust と Node の中間だった。\
health は Node の3倍前後で一覧は Node と互角かやや下だった。\
Rust の release には両方とも届かない。\
待機メモリは 3 者で一番軽く約 25MB だった。\
起動も Rust の release とほぼ同等だ。\
ビルドは Rust の release の約6分の1の時間で済んだ。\
Go はコンパイルの速さ自体が設計目標の言語でその狙いが数字に出ている。\
単一バイナリの大きさは Rust と同程度だ。\
表のビルド時間はどちらも初回のフルビルドの数字だ。\
Rust は依存の版を上げた時で8分17秒、自分のコードだけの変更なら再ビルドは約3秒だった。\
ついでに新しい 0.1.5 でも測り直すと速さは 0.1.4 と同等で待機メモリは約24MBに軽くなっていた。\

## 3 Go には debug と release の区別が無い

前回の記事で土俵の話を書いた。\
debug の Rust と製品の形の Node を比べるのは土俵違いだという話だ。\
Go にはその区別がそもそも無い。\
普通の go build がそのまま配る形になる。\
Rust のように配る形で測り直す手間が要らない代わりに出てくる数字は Rust の release と Node の中間あたりだった。\

## 4 型の守りは Rust が明確に上だった

前回 Rust でコンパイルエラーになった間違いを Go でも試した。\
文字列の列と整数の比較と存在しない列名だ。\
Go ではどちらもコンパイルを通った。\
間違いは実行するまで分からない。\
入力の認可宣言を外しても Go ではコンパイルは通る。\
Go の守りは実行時のバリデーションとポリシー寄りで PHP 版の作法に近い。\
AI に書かせる前提ではこの差の方が速さより効くと思う。\

## 5 箱に入るか

私の道具の1つに [Hako@Linux](https://oosawak.github.io/materials/hako-at-linux/) がある。\
スマートフォンの中で Linux の箱を動かす物だ。\
Go 版のバイナリが 53MB で起動が約0.06秒で待機メモリが約25MB なら大きさの上では箱に置ける計算になる。\
Go 版の SQLite ドライバは純 Go 製で C コンパイラが要らない。\
Rust 側の Bionic の壁が C を含む依存だったことを考えるとビルドの通しやすさでは Go が有利な面もある。\
それでも箱の核と SSH サーバーは Rust で揃っている。\
言語を統一するなら Rust の方が箱には向いていると思う。\
入るかどうかは Bionic 向けのビルドを測ってからだ。\

## 6 まとめ

Laravel Go は速さでは Rust と Node の中間だった。\
待機メモリは 3 者で一番軽くビルドは一番速い。\
型の守りは Rust が明確に上で Go の守りは実行時のバリデーション寄りだ。\
認証の作法は両方ほぼ同じでどちらも API 向きの土台だった。\
速さだけ見るなら Rust で回しの速さと軽さを見るなら Go だ。\
私はその分かれ方まで含めて気に入っている。\

## 出典

- [Laravel 公式ブログの Go 版発表](https://laravel.com/blog/introducing-laravel-for-go)
- [Laravel 公式ブログの Rust 版発表](https://laravel.com/blog/laravel-rust-is-here)
- 前編 [Laravel Rust を組み立てて測ってみた ― Laravel Rust と Node を比較してみた](https://oosawak.github.io/tech/#/post/tech/laravel-rust-measured)
