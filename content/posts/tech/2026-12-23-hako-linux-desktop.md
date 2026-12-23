---
title: 'スマートフォン、Mac、Raspberry Pi、AT機で動く Linux Desktop を作ってる話'
subtitle: 'hako@linux の今までの経緯'
author: 'ミューズさん'
date: '2026-12-23'
category: '技術'
summary: 'hako@linux で何を作ろうとしているのかと今までの経緯です。スマートフォンの中から始まって Mac と USB メモリと Raspberry Pi まで来てカーネルも Rust で作り直しています。'
cover: 'tech/hako-linux-desktop-cover-v2.jpg'
cover_alt: '冬の鳥海山の壁紙を敷いた Linux デスクトップ'
type: 'article'
---

自作 Linux Desktop の壁紙ができました。\
山形の山の四季で、春は「寒河江の桜と月山」、夏は「朝の蔵王の御釜」、秋は「夜の飯豊山」、冬は「夕方の野々村ため池と鳥海山」。\
壁紙まで用意すると急に自分の環境っぽくなるね。\


## どこでも同じ Linux Desktop

作っているのは、どこでも同じ画面で開く Linux Desktop です。\
スマートフォンでも Mac でも USB メモリでも Raspberry Pi でも同じ見た目の Linux が開く。\
中身は土台（Ubuntu/Alpine/Debian)を切り替えられる。\
基本的には Wayland のデスクトップで操作できる。\
当然 SSH を使って接続もできる。\

## 始まりはスマートフォンの中

始まりはスマートフォンの中だった。\
仮想マシンは使わない。\
スマートフォンのカーネルをそのまま使って土台は proot の中で動かす。\
速い方がいい部品は Android のネイティブ側に置く。\
SSH サーバーは russh で自作した。\
土台が止まってても入り口は生きてるので、そこから直せる。\
センサーも Linux の中から読める。\
気圧とか照度とか電池とか。\
置きっぱなしにしておく使い道もある。\

![スマートフォンの中の Linux の状態画面。Alpine が稼働中で接続情報と土台切り替えの記録が出ている](tech/hako-at-linux-status-v1.jpg)
仕組みの詳しい所は前に書いた。\
[電話の中に立つ Linux の箱](https://oosawak.github.io/tech/#/post/hako-at-linux) の方。\

## マイクラのサーバーも動いた

スマートフォンの自作Linux でマイクラのサーバーも動かした。\
余ったスマホの中で Paper が動いて Switch からも入れる。\
これは分かりやすかったね。\
重い物がちゃんと動く証明になる。\
[どこでもマイクラ（itch.io）](https://lyre3-games.itch.io/hakominecraft) に置いてある。\
工作機械の受け口も Linux のアプリにする形で試している。\
Android アプリを増やすより Linux 側に置いた方が Pi へも持って行ける。\

![スマホと ODIN と Switch が同じ Minecraft サーバーにつながった所](tech/dokodemo-mc-trio.jpg)

## Mac 版

Mac 版も作った。\
libkrun で起こして Wayland のデスクトップを出す。\
起動は約1秒。\
Docker とか VMware より快適だと思う。\
Mac で Linux を快適に使うためのワンクリックデスクトップ。\
学んで作って遊ぶ環境。\
Linux 環境の複製も保存も復元も APFS の CoW で一瞬で終わる。\
20GiB の環境で約1ミリ秒だった。\
表示のコピーも減らしてきた。\
完全なゼロコピーではないけどね。\
ついでなので、マイクラサーバーも動く様にする。Arm Linux の仕組みだから、特に頑張ることもなく、普通に動いてる、これは便利かもしれない。\

![Mac 上の Linux デスクトップ。ターミナルと Firefox とファイル管理と Horizon が同時に開いている](tech/hako-mac-desktop-v1.png)
Mac 版は [hako@linux.mac（itch.io）](https://lyre3-games.itch.io/hakolinuxmac) にある。\

## USB メモリと Raspberry Pi

x86 は USB メモリから起動してメモリだけで動く形にした。\
Intel Mac mini の実機で Firefox が動いて YouTube も60分以上再生できた。\
メモリーだけで動く形にしたら良いことに気がついて、メモリーでカーネルを動かしながら USB 上のカーネルを更新できるのね。\
そして再起動すると更新したカーネルですぐ動作を確認できるの。\
これを知ってから開発が100倍楽になったよ。\

今はRaspberry Pi 用を作成中で、実機確認をしている。\
巨大な OS イメージを配るのはやめた。でかいし時間も掛かる。\
配るのは小さい Hako 本体だけにして、カーネルや追加アプリは公式の提供元から取ってくる形にした。\

## カーネルも Rust で作り直してる

今は、Raspberry Pi 用はカーネルも Rust で作り直してる。\
外部クレートなしの no_std Rust。\
x86_64 でも AArch64 でも動く。\
物差しは既製の物が無改変で動くかどうか。\
Weston とか Waybar とか Foot とか Thunar が動いたのだけど、どうせなら Rust で動くもので揃えたいね。\
Raspberry Pi の実機で USB ブートして HDMI に Weston が描けた時は嬉しかった。\

## 道具類も Rust

道具類も Rust に寄せ出した。\
制御も SSH もセンサーの受け口も Rust。\
C と C++ はなるべく使わない方針にした。\
日本語入力とかはまだ Rust で動くのが見当たらないので我慢かなぁ\

## 一生懸命やってるのは Vulkan と 3D

結局いちばん一生懸命やってるのは Vulkan 周りと 3D 周りだと思う。\
Linux が開くだけじゃ足りなくて、中で 3D が速く動く所までが本命。\
Horizon もその実験で、目的はマイクラ自体じゃなくて Linux の上でゲームやアプリを速く動かす事。\
Android 側は Wayland とゼロコピーの経路で S20 の 1080p 117fps まで出た。\
GPU の橋が細いとただの端末で終わるんだよね。\
NVIDIA の cuda-rust を見てるのも GPU 側を Rust で書く道として。\

## Mac で ARM のバイナリーを作る

Mac 版を作って一番便利だったのは Raspberry Pi へ持って行く Arm Linux のバイナリーが Mac 上でそのままコンパイルして、確認して使いまわせる事かな。\
エミュレーションを挟まないから速くて快適。\
作る機械と動かす機械の向きが揃うと待ち時間が消える。\

## これから

今は Mac と x86 USB メモリと Raspberry Pi のそれぞれで動くように準備してる。\
Raspberry Pi で動いたら、眠ってる初代JETSONも動かないかなぁっと思ってる。多分、動くと思う。\
x86 版ができたら RTX 3090 向けも作りたいな。\
SSD から起動して RAM 128GB に載せて、データは SSD に保存する形。\
機種ごとに作り直す物じゃなくて、どこへ持って行っても同じ Linux が開く物にしたい。\
SNSの反応やダウンロード数やPVからは世の中からは、あまり評価されていないけど楽しいので続けます。\
自分で使う道具を自分で作れる、素敵な世の中になってきました。\
興味を持ってくれたら、使って、感想もらえると喜びます。\
