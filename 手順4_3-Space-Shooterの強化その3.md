[手順4_2までのプロジェクト](http://edu.amdv.net/dat15/proj1/SpaceShooter4_2.zip)

# 敵のAI開発についてのヒント
チュートリアル内で触れられている改良ポイント
- 敵を画面の下から出現させる
  - Game Controllerを改造して、敵の出現位置と、速度を差し替える
- プレイヤーに横方向を合わせる
  - 実装方法を以下に用意
- 爆発したらメインカメラを揺らす
- 面を増やす
  - GameControllerスクリプトのリスタート時にApplication.LoadLevel()でシーンを再読み込みしているが、この関数を利用して、別御シーンを読み込む構造を作る
- WeaponControllerスクリプトを利用すれば、様々なショットを撃つことができる。発射するゲームオブジェクトはプレハブで指定し、発射音として使いたいAudioClipをアタッチしておけばそれを鳴らしてくれる
- WeaponControllerにAudioClipを配列で持たせて、ショット音がランダムで変化するようにできる
- プレイヤーのShotSpawnを増やして、ショットを複数発射する例(1:56'50から)
  - ShotSpawnを配列化する
  - for文かforeach文でShotSpawnの数だけループして、Instantiateする
  - UnityでShotSpawnを複製して配置
  - 角度をつければ、斜め撃ちも可能


# プレイヤーに反応させる手順
現在は画面の中心を基準に動作しているが、プレイヤーがいる方向に移動させる機能も付けたい。どちらか一方の行動だけではなく、パラメータで行動を変更できるようにする。

- AIスクリプトを開く(EvasiveManeuverなど)
- 行動を変更するための変数を用意する。変数の意味が分かり易いようにenumで定義した値を設定する
```
    public enum TYPE {
        CENTER, // 画面中心へ
        PLAYER  // プレイヤーを狙う
    };
    public TYPE type = TYPE.PLAYER;
```
- プレイヤーの位置を確認できるようにする
-- プレイヤーのTransformを取っておくための変数transPlayerを追加する
```
    private Transform transPlayer;
```
-- スクリプトのStart()時にPlayerタグを使ってプレイヤーを見つけて、Transformを代入しておく
```
        transPlayer = GameObject.FindGameObjectWithTag("Player").transform;
```
- 関数Evade()内のtargetManeuverに値を設定する個所を以下のように修正する
```
            if (type == TYPE.CENTER)
            {
                targetManeuver = Random.Range(1, dodge) * -Mathf.Sign(transform.position.x);
            }
            else if (type == TYPE.PLAYER)
            {
                targetManeuver = transPlayer.position.x;
            }
```
- transManeuverは、目指すX座標として利用している。そこにプレイヤーのX座標を代入しておくと、プレイヤーとX座標を一致させるように移動するようになる
- プレイヤーがやられると、プレイヤーのTransformが見つからなくなるのでエラーが発生する。それを修正するには、targetManeuverへの代入前に、transPlayerがnullじゃないことを確認するコードを追加する
```
            if (transPlayer != null)
            {
                targetManeuver = transPlayer.position.x;
            }
```
以上で完了。同様にTYPEを増やして、行動を追加することが可能。


# プレイヤーをマルチショットにする
ShotSpawnを増やすことで、ツインショットや3ウェイショットなどを作ることができる。

- [Project]ビューの[Scripts]フォルダーから[PlayerController]をダブルクリックして開く
- shotSpawnの定義[public Transform shotSpawn;]を以下のように修正する
```
    public Transform [] shotSpawns;
```
- Update()関数内で、ショットを発射している[Instantiate(shot, shotSpawn.position, shotSpawn.rotation);]を以下のように変更する
```
            foreach(Transform shotSpawn in shotSpawns)
            {
                Instantiate(shot, shotSpawn.position, shotSpawn.rotation);
            }
```
- 以上でスクリプトの修正は完了。すべて保存してUnityに切り替える

## ツインショットの作成
- [Hierarchy]ビューから[Player]を開く
- [Shot Spawn]を右クリックして[Duplicate]
- [Scene]ビューを見ながら、モデルにある2つの発射口にShot SpawnとShot Spawn(1)を移動させる
- [Hierarchy]ビューから[Player]を選択
- [Hierarchy]ビューから[Shot Spawn]をドラッグして、[Inspector]ビューの[Player Controller]コンポーネントの[Shot Spawns]にドロップ
- [Hierarchy]ビューから[Shot Spawn(1)]をドラッグして、[Inspector]ビューの[Player Controller]コンポーネントの[Shot Spawns]にドロップ

## 3ウェイショットの作成
- ツインショットの続き
- もう一つ、ショットをDuplicateする
- [Hierarchy]ビューから[Player]を選択
- [Hierarchy]ビューから[Shot Spawn(2)]をドラッグして、[Inspector]ビューの[Player Controller]コンポーネントの[Shot Spawns]にドロップ
- 増やした[Shot Spawn(2)]をプレイヤーの前面に配置する
- [Shot Spawn]と[Shot Spawn(1)]について、[Inspector]の[Transform]の[Rotation]の[Y]を調整して、外向きに回転させる。15ぐらい
- 撃っていると、弾が消えることがある。弾同士が衝突していると思われるので、TagやLayerを使ってショットの当たり判定を無効にする

