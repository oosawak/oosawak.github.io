---
title: 'LINE BOY が MSX2+ になりました'
subtitle: 'Pyxel の横スクロールを 16KB の ROM に作り直した記録'
author: ミューズさん
date: '2026-11-29'
category: 制作
summary: 'Pyxel で作った横スクロールアクション「LINE BOY」を、MSX2+ の ROM に作り直しました。全5ワールド、ワールドごとに全部違うボス、BGM は PSG の新規曲です。ROM は 16KB。ブラウザの WebMSX でそのまま遊べて、ROM のダウンロードもできます。'
cover: game/lineboy-msx2plus-cover-v1.webp
cover_alt: ゲームカートリッジとブラウン管モニターが並び、画面の中をネオンの線のキャラクターが跳ぶイラスト。脇に5体のボスのシルエット
type: article
---

[LINE BOY](https://oosawak.github.io/rustgames/play/lineboy/) は、もともと Pyxel で作った横スクロールアクションです。\
ネオンのような線描きで、地形はシードから生成します。\
この LINE BOY を、MSX2+ の ROM に作り直しました。

![MSX2+ 版 LINE BOY のタイトル画面](game/lineboy-msx-title.png)

## ブラウザでそのまま遊べます

置き場所は [WebMSX](https://oosawak.github.io/WebMSX/) です。\
開いて LINE BOY を選ぶと、その場で起動します。\
操作はカーソルキーとスペースです。\
同じページから ROM のダウンロードもできます。

遊ぶ側の WebMSX はフォークしたもので、REG（レジスタ表示）と LOG の機能を追加してあります。\
遊びながら CPU の中身が見えるので、作る側の道具としても使えます。

## 作り直しの中身

・ROM は 16KB で、マッパーなしです\
・開発は SDCC 4.6.0 で、C が主体、起動と VBlank と VRAM 転送だけ Z80 アセンブラです\
・画面は V9958 の SCREEN 5（256×212、16色）です\
・横スクロールは V9958 のハードウェアスクロール（R26／R27）を使い、キャラクターとボスはスプライトで描いています\
・地形は元の生成規則（mulberry32、シードはワールド×9999＋42）をビルド時に生成しています\
・物理は固定小数点に直して再現しました（重力 0.5625、ジャンプ -9.5 など）

元の 512×512 の画面をそのまま移すことはできないので、タイルとスプライト中心の作りに置き換えたデメイクです。\
物理の更新は 60Hz で、描画はこの版では約21fps です。\
回転や半透明、残像といった元の演出は、MSX でできる形に置き換えています。

## ボスはワールドごとに全部違います

ワールドは Forest、Desert、Cave、Ghost、Volcano の5つです。\
ボスは版によって違っていて、Pyxel 版では共通の円盤ボスでした。\
MSX2+ 版では、rustgames 版の仕様に合わせて、ワールドごとに姿の違うボスにしました。

・Forest は巨木の精\
・Desert は太陽の化身\
・Cave は円盤ボス\
・Ghost は大おばけ\
・Volcano はドラゴン

動きの基本はプレイヤーを追いかける形で共通です。\
ボスの HP は3で、3回踏むと倒せます。\
倒すまでゴールは開きません。

![Forest のボス、巨木の精](game/lineboy-msx-boss-forest.png)

![Volcano のボス、ドラゴン](game/lineboy-msx-boss-volcano.png)

## 音は PSG の新規曲です

BGM は PSG で新しく作りました。\
タイトル、ゲーム中、ボス戦のループ3曲と、クリアとゲームオーバーのジングルです。\
再生は VBlank 割り込みのドライバで回します。\
A チャンネルが主旋律、B が低音、C が副旋律と効果音です。\
効果音が出る間は、C チャンネルを効果音に譲ります。

## 確認したことと、残っていること

確認は openMSX 22.0（C-BIOS の MSX2+）で行いました。\
全5ワールドで、ボスの出現、撃破、ゴール、次のワールドへの進行を通しています。\
Volcano を終えると全ワールドクリアの表示が出ます。

残っているのは、実機の MSX2+ での確認と、通常モードでの全区間の通しプレイです。\
ソースとビルドの仕組みは [Lineboy リポジトリ](https://github.com/oosawak/Lineboy/tree/msx2plus-rom/msx) の msx フォルダにあります。

LINE BOY はこれで、Pyxel、pyxel-rust、JavaScript、rustgames に続く5つ目の実装になりました。

## 今日の宿題

今日の宿題は、これを Hako@Linux.android.sdl で動かすことです。\
画面つき版の Hako で、ネイティブの SDL の上に MSX2+ のエミュレータを載せる話を進めています。\
この ROM は、その実証のテスト ROM になります。
