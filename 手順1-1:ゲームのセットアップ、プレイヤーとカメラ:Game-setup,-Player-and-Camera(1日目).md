# [1.プロジェクトを設定する:Setting up the project](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/setting-up-the-project?playlist=17147)
## プロジェクトの作成
- Unity起動
- New Project
- プロジェクトフォルダーを、[ドキュメント]>[Unity Projects]フォルダーにする
- プロジェクト名を[SpaceShooter]にする
- 左下の[Asset Packages(?)]を押して、[Visual Studio 2013 Tools]にチェックを入れて[Done]
- [Create Project]でユニティの起動を待つ
- アップデートのウィンドウなどが出たら閉じてよい

## アセット読み込み
- [Window]>[Asset Store]を開く
- [SpaceShooter]を検索して、Unity Technology提供のアセットを選択
- [Download]>[Sign In]で[Import]や[Accept]や[I made a backup. Go ahead]などで読み込む

## シーンの保存
- [File]>[Save Scene]
- [新しいフォルダー]を作って、[Scenes]の名前に変更
- [Scenes]フォルダーを開く
- [Main]の名前でシーンを保存

## 画面のサイズを設定
- [Edit]>[Project Settings]>[Player]
- [Resolution and Presentation]欄を開いて、[Default Is Full Screen]のチェックを外す
- 表示される[Default Screen Width(最初の画面幅)]に600、[Default Screen Height(最初の画面高さ)]に[900]を設定

# [2. プレイヤーゲームオブジェクトの作成:The player gameobject](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/the-player-gameobject?playlist=17147)
## オブジェクトの作成
- [Project]ビューから[Models]フォルダーを開いて、[vehicle_playerShip]をドラッグして、[Hierarchy]ビューにドロップ
- ドロップしたオブジェクトの名前を[Player]に変更
- [Transform]欄の横の歯車マークをクリックして[Reset]を選択すると座標が0,0,0になる

## 動かすための設定
- [Add Component]>[Physics]>[Rigidbody]で剛体シミュレーション機能を組み込む
- [Use Gravity]のチェックを外す
Unityでは、当たり判定を利用する移動するゲームオブジェクトには、物理シミュレーションを使わなくてもRigidbodyを設定する。

## 当たり判定の作成
- [Add Component]>[Physics]>[Mesh Collider]でメッシュの形状による当たり判定を設定
- [Convex]にチェックを入れて、[Is Trigger]にもチェックを入れる
    - ぶつかった時に、跳ね返らせる必要がない場合は、処理を高速化するために[Is Trigger]を入れるとよい
- [Project]ビューの[Models]フォルダー内の[vehicle_playerShip_collider]の左の三角形をクリックして開く
- [player_ship_collider]をドラッグして、[Inspector]ビューの[Mesh Collider]コンポーネントの[Mesh]欄にドロップする
    - player_ship_colliderは当たり判定用のポリゴン数を減らしたモデル。これをMesh Colliderに利用することで、当たり判定を高速化する

## ジェットの噴射
- [Project]ビューから[Prefabs]>[VFX]>[Engines]フォルダーを開く
- [engines_player]プレハブをドラッグして、[Hierarchy]ビューの[Player]にドロップする

# [3. カメラとライティング:Camera and lighting](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/camera-and-lighting?playlist=17147)
## カメラの設定
- [Main Camera]を選択して、[Transform]を[Reset]
- [Rotation]の[X]を[90]、[Position]の[Y]を10
## 投影方法の変更
- Projection=投影方法
- 奥行の変化で大きさが変化する遠近法を透視投影(Perspective View)という
- 奥行の距離に関係なく元のサイズ通りに描画する遠近法を正投影(Orthographic View)という
- 今回は2D的に処理するので、[Inspector]ビューの[Projection]欄を[Orthographic]に変更して、[Size]を[10]にする

## 座標の設定
- Main CameraのZ座標を5
    - ゲームで画面の位置を調整する場合は、プレイヤーなどのゲームオブジェクトを移動させるのではなく、カメラの位置を調整する仕組みを取り入れる

## 背景の設定
空は不要なので、空の設定を解除して、背景を真っ黒にする。
- [Hierarcchy]ビューから[Main Camera]を選択
- [Inspector]ビューの[Clear Flags]欄を[Solid Color]に変更して、空の描画を塗りつぶしに変更
- [Background]をクリックして黒くする

### Skyboxの削除と環境光の設定
- メインメニューから[Window]>[Lighting]
- SkyBoxがいらないので、[Skybox]欄を選択して[Delete]キーでNoneにする
- [Ambient Color(環境光)]を選択して、黒を選択

### 平行光(Directional Light)の設定
- [Hierarhcy]ビューの[Directional Light]の名前を[Main Light]に変更
- [Inspector]ビューの[Transform]の右の歯車から[Reset]を選択
- [Rotation]欄の[X]を[20]、[Y]を[-115]に設定
- [Intensity]を[1.5]に設定(ムービーでは0.75だが、Unity5で値が変更になった模様)

### 影の部分の光を設定(Fill Light)
- [Hierarchy]ビューから[Main Light]を右クリックして[Duplicate]を選択して複製
- [Main Light (1)]を[Fill Light]に名前を変更する
- [Fill Light]を選択
- [Inspector]ビューで[Transform]の右の歯車から[Reset Rotation]を選択
- [Transform]の[Rotation]の[X]を[5]、[Y]を[125]に設定
- これは主要なライトではないので、明るさを調整するために[Intensity]を[1]にする
- [Color]を選択して、[R]を[128]、[G]と[B]を[192]にする

### フチの光を設定(Rim Light)
- [Hierarchy]ビューから[Fill Light]を右クリックして、[Duplicate]を選択して複製
- [Fill Light(1)]の名前を、[Rim Light]に変更
- [Hierarchy]ビューから[Rim Light]を選択
- [Inspector]ビューで[Color]を選択して白にする
- [Transform]の[Rotation]の[X]を[-15]、[Y]を[65]に設定して、プレイヤーの左側のフチが光るようにする
- 光を弱めるために[Intensity]を[0.5]に設定

### 光をまとめる
[Hierarhcy]を見やすく整理するために、3つのライトを1つにまとめる
- [Hierarchy]ビューの[Create]>[Create Empty]を選択(或いは[Shift]+[Ctrl]+[N]キー)
- 作成した[GameObject]の名前を[Lighting]に変更
- [Inspector]ビューの[Transform]の右の歯車から[Reset]を選択して原点に移動
- 作成した3つのLightを[Lighting]にドラッグ＆ドロップしてまとめる
- [Lighting]を選択して、[Transform]の[Position]の[Y]を100にして、シーンビューから見えないようにする

# [4. 背景の追加:Adding a background](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/adding-a-background?playlist=17147)
## 背景イメージを張り付けるための板ポリゴンを作成
- [Hierarhcy]ビューの[Create]から[3D Object]>[Quad]を選択
- 作成した[Quad]の名前を[Background]に変更
- [Transform]の右の歯車から[Reset]を選択して原点に移動
- こちらを向いていないので、[Transform]の[Rotation]の[X]を[90]にする
- 当たり判定は不要なので、[Inspector]ビューの[Mesh Collider]の右の歯車をクリックして[Remove Component]で削除

## 背景のテクスチャを設定する
- [Project]ビューから[Textrues]を開く
- [tile_nebula_green_dff]が背景用のイメージ。選択すると、[Inspector]ビューにインポーターの設定や、画像サイズなどが表示される
- [tile_nebula_green_dff]をドラッグして、[Hierarchy]ビューの[Background]にドロップ。これでイメージが設定される
- [Hierarhcy]ビューの[Background]を選択
- [Inspector]ビューの[Transform]の[Scale]の[X]を[15]、[Y]を[30]にする

テクスチャはMaterial(マテリアル)とセットで利用する。テクスチャを張り付けるとUnityは自動的にMaterialを追加する。
背景は暗いが、背景用に新しく光を追加するとプレイヤーのために調整した光と干渉してしまうのでよい方法ではない。
背景は反射や影を付ける必要はないので、光とは無関係にテクスチャの色をそのまま塗るように設定する。

- [Inspector]ビューの[Shader]を、[Unlit]>[Texture]に変更

## 背景の位置を調整
プレイヤーと奥行が重なってしまっているので背景を奥に移動
- [Hierarhcy]ビューから[Background]を選択
- [Inspector]ビューから[Transform]の[Position]の[Y]を[-10]にする

