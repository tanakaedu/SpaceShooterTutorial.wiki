参考URL
http://unity3d.com/jp/learn/tutorials/projects/space-shooter-tutorial

# 全体の手順
- プロジェクトの作成
- 必要なアセットの読み込み(Asset Storeなど)
- シーンの保存(File>Save Scene)
- プレイヤーの作成
    - モデルの読み込み
    - Rigidbodyの追加
    - Colliderの追加


# 手順詳細
- Unity起動
- New Project
- プロジェクトフォルダーを、[ドキュメント]>[Unity Projects]フォルダーにする
- プロジェクト名を[SpaceShooter]にする
- 左下の[Asset Packages(?)]を押して、[Visual Studio 2013 Tools]にチェックを入れて[Done]
- [Create Project]でユニティの起動を待つ
- アップデートのウィンドウなどが出たら閉じてよい

# Unityアカウントの作成
- Nameは、適当な名前。日本語はだめかも
- Usernameは、一意の文字列で、半角英数とアンダーバーのみ
- メールアドレス
- CountryはJapan
- Passwordは、8文字以上で、最低1文字は、大文字、小文字、数字を組み合わせる
- Confirm password に Passwordをもう一度入力
- Security questionは、適当な文字列でよいかと
- I agree to the ・・・にチェック
- Get Unity news・・・はチェック不要
- [Create account]を押す
- Email has already taken が表示されたら登録済みなので、パスワードを忘れましたでパスワード確認

# アセット読み込み
- [Window]>[Asset Store]を開く
- [SpaceShooter]を検索して、Unity Technology提供のアセットを選択
- [Download]>[Sign In]で[Import]や[Accept]や[I made a backup. Go ahead]などで読み込む

# シーンの保存
- [File]>[Save Scene]
- [新しいフォルダー]を作って、[Scenes]の名前に変更
- [Scenes]フォルダーを開く
- [Main]の名前でシーンを保存

# 画面のサイズを設定
- [Edit]>[Project Settings]>[Player]
- [Resolution and Presentation]欄を開いて、[Default Is Full Screen]のチェックを外す
- 表示される[Default Screen Width(最初の画面幅)]に600、[Default Screen Height(最初の画面高さ)]に[900]を設定

# プレイヤー作成
## オブジェクトの作成
- [Project]ビューから[Models]フォルダーを開いて、[vehicle_playerShip]をドラッグして、[Hierarchy]ビューにドロップ
- ドロップしたオブジェクトの名前を[Player]に変更
- [Transform]欄の横の歯車マークをクリックして[Reset]を選択すると座標が0,0,0になる

## 動くための設定
- [Add Component]>[Physics]>[Rigidbody]で剛体シミュレーション機能を組み込む
- [Use Gravity]のチェックを外す

## 当たり判定の作成
- [Add Component]>[Physics]>[Capsule Collider]でカプセル状の当たり判定を設定
- [Direction]を[Z-axis]に変更
- [Radius(半径)]と[Height(高さ)]を調整して、プレイヤーの当たり判定をカプセルで表す

あるいは、簡易な当たり判定用のモデルを用意して、Mesh Colliderで実装してもよい。Mesh Colliderでは[Convex]にチェックを入れるように。

# カメラの設定
- [Main Camera]を選択して、[Transform]を[Reset]
- [Rotation]の[X]を[90]、[Position]の[Y]を10
## 投影方法の変更
- Projection=投影方法
- 3D的な遠近法を表現するのを透視投影(Perspective View)という
- 2D的な距離が大きさに影響しない投影方法を正投影(Orthographic View)という
- 今回は2D的に処理するので、Orthographicに変更して、Sizeを10にする

## 座標の設定
- Main CameraのZ座標を5

## 背景の設定
- [Window]>[Lighting]
- 今回はSkyBoxがいらないので、[Skybox]欄を選択して[Delete]キーでNoneにする
- [Ambient Color(環境光)]




