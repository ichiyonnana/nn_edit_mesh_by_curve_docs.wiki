[English](https://github.com/ichiyonnana/nn_curve_b/wiki/nn_curve-for-Blender-(en))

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
通常通りアドオンの zip を Blender からインストールしてください。
インストール後、各機能は object.nntools_curve_menu() で表示されるメニューから実行します。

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
![nn_curve_b](https://user-images.githubusercontent.com/159296/128659611-6a4253c2-d143-40a8-95bb-3f0900e635b9.png)

メニューの表示は `object.nntools_curve_menu()` です。ホットキー登録して使用してください。

### Make curve
![fig_make](https://user-images.githubusercontent.com/159296/128698398-ba112edb-5658-48b0-8d9d-c699cccc4d56.png)

カーブを作成したいエッジを選択して実行します。

選択エッジ列からカーブを作成します。

複数の連続したエッジ列がある場合はつながりをひとつとして複数のカーブを作成します。

### Rebuild curve
![fig_rebuild](https://user-images.githubusercontent.com/159296/128698409-0a8b3f69-cd8a-456a-af8e-bf56f1cb072b.png)

選択中のカーブを指定の制御点数で再構築します。
制御点数を決めた後、パラメーターでハンドルの長さを調整し元の形に近くなるよう調整します。

### Fit to curve (keep ratio)
![fig_fit](https://user-images.githubusercontent.com/159296/128698419-326e138e-ac79-486b-b3bf-dac56731643a.png)

カーブの形にてエッジの形を一致させます。
元のエッジ同士の長さの比率を維持します。

### Fit to curve (even space)
カーブの形にてエッジの形を一致させます。
エッジ同士の長さの比率が均等になるようにします。

### Delete curves
![fig_delete](https://user-images.githubusercontent.com/159296/128698423-da3f42a2-92fd-4a47-b3d9-0af4c9d92cca.png)

カーブを生成するのに使用したオブジェクトを選択した状態で実行します。
そのオブジェクトから作成したカーブだけがすべて削除されます。

### Add bevel
![fig_bevel](https://user-images.githubusercontent.com/159296/128698426-047d51ab-ab3d-41c6-98bd-2beb8fddd002.png)

カーブを選択した状態で実行します。
選択しているカーブにベベルを追加します。

ベベルはカーブオブジェクトのオブジェクトデータプロパティ内のジオメトリグループにある Blender 標準の機能を使用しています。

### Share bevel
![fig_share](https://user-images.githubusercontent.com/159296/128698433-20c83157-d61f-421c-8e78-8f24e9ecd664.png)

選択オブジェクトのベベルをアクティブオブジェクトのベベルで統一します。
リンクにより同一のデータを共有します。

## 制限事項
- 選択エッジがループしている場合は [Make curve] を押下してもカーブは作成されません。
- [Fit to curve (keep ratio)] を繰り返し実行するとだんだんと比率が変わっていきます。通常、曲線は弦同士の比率と弧同士の比率は一致しないためです。

## その他
- バグレポートや不明点等は Blender Market 等の購入サイトから報告お願いします。
