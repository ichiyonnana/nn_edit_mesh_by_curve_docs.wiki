[English](https://github.com/ichiyonnana/NN_Edit_Mesh_By_Curve_Docs/wiki/NN_Edit_Mesh_By_Curve-for-Blender-(en))

## NN Edit Mesh By Curve とは?
このアドオンはカーブを使ってメッシュの一部を綺麗で正確に編集するためのツールです。

カーブで作成した理想的な曲線の上にポリゴンの頂点を整列させることが出来ます。

また、そのためのカーブは編集対象のエッジから簡単にベジェカーブとして作成できます。

選択したエッジが複数のパートに分かれていても自動的につながりごとに複数のカーブを作成します。

ポイント数の多いカーブを指定したポイント数で再構築することが出来ます。

複数のカーブに対して一括でベベルを設定することが出来ます。また複数のカーブでベベル形状を共有する操作を簡単に行えます。


## 概要
以下の機能があるアドオンです。
- 選択エッジからカーブを作成する。
- 変形させたカーブに対してエッジを一致させる。
- カーブを指定のスパン数で再構成する。
- 複数のカーブにまとめてベベルを設定する


## インストール
1. 通常通りアドオンの zip を Blender からインストールしてください。
1. インストール後はサイドバーの "NNTools" タブに "NN Edit Mesh By Curve" グループが追加されます。

![fig_sidebar_en](https://user-images.githubusercontent.com/159296/129099022-8ec10b38-9737-4d67-b179-9a1b17727006.png)

## 基本的な使い方
### カーブによるポリゴン変形
1. メッシュオブジェクトの連続した複数のエッジを選択します
1. [Make curve] を押下してカーブを作成します
1. カーブを変形します
1. [Fit to curve (keep ratio)] もしくは [Fit to curve (even space)] を押下します
1. エッジがカーブに合わせて変形されます

### カーブへのベベル追加
1. カーブを選択します (このツールで作ったカーブである必要はありません)
1. [Add bevel] を押下します。
1. カーブにベベルオブジェクトが設定されます。
1. オペレータプロパティから幅や高さと各方向の解像度を変更します。

## UI説明
### Make curve
![fig_make](https://user-images.githubusercontent.com/159296/129099040-f8ea98e4-3037-483d-8798-f240d0c84bbe.png)

カーブを作成したいエッジを選択して実行します。

選択エッジ列からカーブを作成します。

複数の連続したエッジ列がある場合はつながりをひとつとして複数のカーブを作成します。

### Rebuild curve
![fig_rebuild](https://user-images.githubusercontent.com/159296/129099057-ae62ed1e-6d0e-4179-9d27-7482f6f2d86c.png)

選択中のカーブを指定の制御点数で再構築します。
制御点数を決めた後、パラメーターでハンドルの長さを調整し元の形に近くなるよう調整します。

### Fit to curve (keep ratio)
![fig_fit](https://user-images.githubusercontent.com/159296/129099063-40aaff75-747d-46be-89f0-0344fb18301b.png)

カーブの形にてエッジの形を一致させます。
元のエッジ同士の長さの比率を維持します。

### Fit to curve (even space)
カーブの形にてエッジの形を一致させます。
エッジ同士の長さの比率が均等になるようにします。

### Delete curves
![fig_delete](https://user-images.githubusercontent.com/159296/129099070-89a66933-7cf6-4a5e-b914-a2522cb1fc6c.png)

カーブを生成するのに使用したオブジェクトを選択した状態で実行します。
そのオブジェクトから作成したカーブだけがすべて削除されます。

### Add bevel
![fig_bevel](https://user-images.githubusercontent.com/159296/129099073-a7b52958-8263-4e20-b9f2-d5387431e634.png)

カーブを選択した状態で実行します。
選択しているカーブにベベルを追加します。

ベベルはカーブオブジェクトのオブジェクトデータプロパティ内のジオメトリグループにある Blender 標準の機能を使用しています。

### Share bevel
![fig_share](https://user-images.githubusercontent.com/159296/129099086-03638c89-c69b-4bee-bc2e-8d2c20a82369.png)

選択オブジェクトのベベルをアクティブオブジェクトのベベルで統一します。
リンクにより同一のデータを共有します。

### Poupu Menu
![fig_pupupmenu](https://user-images.githubusercontent.com/159296/129099681-e96dd5a4-b7f1-4f48-9f62-9c1ac49df948.png)

サイドバーと同じ内容のポップアップメニューを表示します。
もしサイドバーよりもポップアップメニューを使用したい場合はこのボタンを右クリックからホットキーに登録してください。

## 制限事項
- 選択エッジがループしている場合は [Make curve] を押下してもカーブは作成されません。
- [Fit to curve (keep ratio)] を繰り返し実行するとだんだんと比率が変わっていきます。通常、曲線は弦同士の比率と弧同士の比率は一致しないためです。

## その他
- バグレポートや不明点等は Blender Market 等の購入サイトから報告お願いします。
