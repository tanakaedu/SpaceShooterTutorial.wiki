[手順4_2までのプロジェクト](http://edu.amdv.net/dat15/proj1/SpaceShooter4_2.zip)

# 敵のAI開発についてのヒント

## 敵を画面の下から出現させる
Game Controllerを改造して、敵の出現位置と、速度を差し替える

## プレイヤーに反応させる
現在は画面の中心を基準に動作しているが、プレイヤーがいる方向に移動させる機能も付けたい。どちらか一方のみではなく、パラメータで行動を変更できるようにする。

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
- transManeuverは、目指すX座標として利用している。そこにプレイヤーのX座標を代入しておくと、プレイヤーとX座標を一致させるように移動するようになる。


# 敵を増やす
敵の種類をふやす

