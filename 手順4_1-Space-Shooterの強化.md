- [公式ページ Space Shooterチュートリアル 4. Extending Space Shooter](http://unity3d.com/jp/learn/tutorials/modules/beginner/live-training-archive/extending-space-shooter?playlist=17147)

プロジェクトの最終章として、Space Shooterを強化するための実装をする。学生が自分でゴールを設定して独自の改造ができるように、基本的なマナーに従った敵の追加方法や、ショット、異なる種類の障害物、背景のスクロールの方法を提示する。

# 異なる種類の障害物を作る
## モデルの差し替え
1. [Project]ビューから[Prefabs]>[Asteroid]をドラッグして、[Hierarchy]ビューにドロップ
- ドロップした[Asteroid]のZ座標を8にする
- [Hierarchy]ビューの[Asteroid]を右クリックして[Duplicate]する。合計3つのAsteroidを作成
- [Hierarchy]ビューの[Asteroid(1)]を開く
- [prop_asteroid_01]を削除
- [Project]ビューの[Models]から[prop_asteroid_02]をドラッグして、[Hierarchy]ビューの[Asteroid(1)]の子供としてドロップ
- ドロップした[prop_asteroid_02]を選択して、[Inspector]ビューの[Transform]を[Reset]
- Asteroid(2)に対しても同様の操作をして、[prop_asteroid_03]にモデルを差し替える

## 当たり判定をフィットさせる
- [Scene]ビューでAsteroidを表示して、Capsule ColliderのDirectionやRadius、Heightを調整する

## プレハブ化
- 修正をした[Asteroid(1)]と[Asteroid(2)]を、[Project]ビューの[Prefabs]フォルダーにドラッグ＆ドロップ
- 名前をそれぞれ、[Asteroid01][Asteroid02][Asteroid03]に変更する


# Game Controllerに複数のプレハブを設定できるようにする

# 背景の作成(34'22)

# 敵の作成
## ゲームオブジェクトの作成
1. [Hierarchy]ビューの[Create]から[Create Empty]で空のゲームオブジェクトを作成
- 作成したGame Objectの名前を[Enemy Ship]に変更
- [Hierarhcy]ビューの[Enemy Ship]を選択
- [Inspector]ビューの[Transform]を[Reset]
- Z座標を8にする
- [Project]ビューの[Models]フォルダーから、[vehicle_enemyShip]をドラッグして、[Hierarchy]ビューの[Enemy Ship]にドロップして子供にする
- 子供にした[vehicle_enemyShip]を選択
- [Inspector]ビューの[Rotation]の[Y]を[180]にして、下を向かせる
  - 親のモデルを回転させると移動方向が逆になって制御が大変になるので、子供を回転させることで制御を簡単にするTips
- [Project]ビューの[Prefabs]>[VFX]>[Engines]フォルダーから[engines_enemy]をドラッグして、[Hierarchy]ビューの[Enemy Ship]にドロップして、エンジン噴射を追加する

## ロジックの実装
1. [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Add Component]から、[Physics]>[Rigidbody]を追加
- [Inspector]ビューの[Rigidbody]コンポーネントの[Use Gravity]のチェックをはずす
- [Inspector]ビューの[Add Compoennt]から、[Physics]>[Sphere Collider]を追加
- [Scene]ビューを見ながら、敵のモデルとSphere Colliderがおおよそ一致するように、CenterとSizeを調整する
- [Inspector]ビューの[Sphere Collider]コンポーネントの[Is Trigger]にチェック

## 当たり判定の実装
1. [Project]ビューの[Scripts]から[DestroyByContact]スクリプトをドラッグして、[Inspector]ビューの[Enemy Ship]にドロップ
- [Hierarchy]ビューから[Enemy Ship]を選択
- [Project]ビューの[Prefabs]>[VFX]>[Explosions]から[explosion_player]をドラッグして、[Inpsector]ビューの[Destroy By Contact]コンポーネントの[Player Explosion]欄にドロップ
- [Inspector]ビューの[Destroy By Contact]コンポーネントの[Score Value]を[20]にして、敵を20点にする
- [Project]ビューの[Audio]フォルダーから[explosion_enemy]をドラッグして、[Prefabs]>[VFX]>[Explosion]の[explosion_enemy]にドロップして爆発音を設定
- [Hierarchy]ビューから[Enemy Ship]を選択
- [Project]ビューの[Prefabs]>[VFX]>[Explosions]から[explosion_enemy]をドラッグして、[Inpsector]ビューの[Destroy By Contact]コンポーネントの[Explosion]欄にドロップ

以上ができたら、実行して敵を撃つと破壊できるようになる。

