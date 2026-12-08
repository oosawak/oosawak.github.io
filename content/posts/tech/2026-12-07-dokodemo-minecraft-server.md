---
title: '余ったスマホで Minecraft サーバーを立てた'
subtitle: 'Paper と Geyser で Switch からも入れるまで'
author: 'ミューズさん'
date: '2026-12-07'
category: '技術'
summary: '余ったスマホの中の箱（hako@linux）で Minecraft の Java 版サーバー（Paper）を動かし、統合版や Nintendo Switch からも同じワールドに入れるようにした記録です。'
cover: 'tech/dokodemo-minecraft-cover-v1.jpg'
cover_alt: '開いた箱の中のスマホからブロックの世界が立ち上がるイラスト'
type: 'article'
---

## 概要

余ったスマホを Minecraft のサーバーにした。\
サーバー本体は Java 版の Paper で、スマホの中の箱の中で動く。\
箱は私が作っている hako@linux で、Android の上に Linux の土台を切り替えて載せる仕組みだ。\
統合版の機械からは Geyser と Floodgate の橋渡しで入れる。\
Nintendo Switch から箱のサーバーが見えて入れることを実機で確認した。\
この記事は動いた所までの記録だ。\

## 1 組み立てた物

土台は Ubuntu 24.04（arm64）の箱にした。\
その中に Java 25 と Paper 26.3 を入れた。\
橋渡しは Geyser 2.12.1 と Floodgate 2.2.5 だ。\
スマホ側には専用のランチャーを置いた。\
ランチャーの画面は状態の表示とボタンだけだ。\
サーバーの起動と停止とプレイヤーの許可の確認がボタンでできる。\
接続先は Java 版がポート 25565（TCP）で統合版がポート 19132（UDP）だ。\
同じ Wi-Fi の中ではスマホの IP アドレスを指定すれば入れる。\

![Minecraft 箱ランチャーの画面。Paper 26.3 の状態と接続ポートとプレイヤーの許可が出ている](tech/dokodemo-mc-launcher.png)

## 2 Switch から見えるまで

統合版の接続で詰まったのは Switch からサーバーが見えない所だった。\
原因は LAN の探索の経路で、Geyser の探索用の通信（UDP 7551）が届いていなかった。\
そこを通すと Switch の画面に箱のサーバーが現れた。\
スマホと ODIN と Switch の3台が同じサーバーに入った状態を実機で確認した。\
Java 版と統合版が同じワールドで一緒に遊べる。\

![スマホと ODIN と Switch が同じサーバーにつながった所](tech/dokodemo-mc-trio.jpg)

## 3 ワールドの持ち込み

ワールドはフォルダごとサーバーに置く形で持ち込める。\
統合版の配布ワールド（.mcworld）は Chunker 1.21.0 で Java 形式に変換した。\
こども家庭庁の配布ワールドで試して Paper 26.3 で読み込めることを確認した。\
地形と建物は変換されるが統合版の NPC や仕掛けは落ちる。\
変換の向き不向きはワールドごとに違うので、配布ワールドを使う時は先に小さく試す方がよい。\

## 4 PC からワールドを送る

PC 側には HAKO World Share という小さなアプリを作った。\
フォルダを選ぶと統合版のワールドは Java 形式に変換してから送る。\
Java 版の ZIP はそのまま検査して送る。\
送り先の指定は QR コードで、期限は15分にした。\
スマホのランチャーは QR コードからワールドを受け取れる。\
同じ Wi-Fi の中だけで使う前提の作りだ。\

![HAKO World Share の画面。ワールドのフォルダを選んで送る所](tech/dokodemo-mc-worldshare.png)
