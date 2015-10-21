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

# 敵を増やす
現在は画面の中心を基準に動作しているが、プレイヤーがいる方向に移動させる機能も付けたい。どちらか一方のみではなく、パラメータで行動を変更できるようにする。

＊書きかけ


# プレイヤーに反応させる手順
- AIスクリプトを開く(EvasiveManeuverなど)
- プレイヤーの位置を確認できるようにする
-- プレイヤーのTransformを取っておくための変数transPlayerを追加する
```
    private Transform transPlayer;
```
-- スクリプトのStart()時にPlayerタグを使ってプレイヤーを見つけて、Transformを代入しておく
```
        transPlayer = GameObject.FindGameObjectWithTag("Player").transform;
```
- 関数Evade()のtargetManeuverの値を、プレイヤーのX座標に変更する
```
            targetManeuver = transPlayer.position.x;
```
- transManeuverは、目指すX座標として利用している。そこにプレイヤーのX座標を代入しておくと、プレイヤーとX座標を一致させるように移動するようになる
- プレイヤーがやられると、プレイヤーのTransformが見つからなくなるのでエラーが発生する。それを修正するには、targetManeuverへの代入前に、transPlayerがnullじゃないことを確認するコードを追加する
```
            if (transPlayer != null)
            {
                targetManeuver = transPlayer.position.x;
            }
```
以上。

