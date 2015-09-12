# 1. [音声:Audio](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/audio?playlist=17147)
攻撃や爆発の効果音とBGMを実装する。

Unityには音声に関してAudioClip、AudioSource、AudioListenerという３つのコンポーネントがある。

## 音源を確認
- [Project]ビューの[Audio]フォルダーを開く
- どれか選ぶ
- [Inspector]ビューの上は読み込み設定。下端にプレビューがある。隠れている時はクリックして開く
- 再生ボタンを押すと音声を確認できる

## AsteroidとPlayerの爆発に効果音を設定
- [Project]ビューの[Prefabs]>[VFX]>[Explosions]フォルダーを開く
- [Project]ビューの[Audio]フォルダーから[explosion_asteroid]をドラッグして、上で開いたフォルダー内の[explosion_asteroid]プレハブにドロップ
    - これで自動的にAudioSourceコンポーネントが追加されて、AudioSourceコンポーネントがexplosion_asteroidへの参照を持つ

[Inspector]ビューを見ると[Play On Awake]欄にチェックが入っている。これは、オブジェクトが生成された時に自動的に音声を再生する設定なので、特別に音声を再生するコマンドがなくても爆発がInstantiateされると爆発音が鳴る。

プレイヤーの爆発も同様に設定する。
- [Project]ビューの[Audio]フォルダーから[explosion_player]をドラッグして、プレハブフォルダー内の[explosion_player]プレハブにドロップ

実行してAsteroidを壊したり、プレイヤーをAsteroidに突っ込ませたりして、効果音がなることを確認する。

## ショット音を実装
爆発とは違う方法で効果音を鳴らす方法を紹介する。プレイヤーが効果音を持ち、ショットを撃つ時に再生コマンドで鳴らす方法である。

- [Project]ビューの[Audio]フォルダーの[weapon_player]をドラッグして、[Hierarhcy]ビューの[Player]にドロップ

プレイヤーが登場したと同時にショット音が鳴るのはよくないので、以下を設定
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューの[AudioSource]コンポーネントの[Play On Awake]欄のチェックを外す

ショット時に再生するスクリプトを追加する。
- [Inspector]ビューの[Player Controller]コンポーネントの[Script]欄の[PlayerController]をダブルクリックしてエディターで開く
- 20行目付近の[nextFire]の定義の下に以下の定義を追加する
```cs
    AudioSource myAudio;
```
- 24行目付近の[void Start()]関数内の[rig = GetComponent<・・・>]の行の下に以下を追加
```cs
        myAudio = GetComponent<AudioSource>();
```
- 28行目付近のショットのif文を見つけて、if文の[Instantiate(・・・)]文の下に以下のコードを追加(実際にはif文のブロック内ならどこでもよい)
```cs
            myAudio.Play();
```
- すべてを保存してUnityに切り替える
実行して弾を撃って音がなることを確認する。

## BGMを鳴らす
BGMの再生も流れは同じ。BGMはゲーム全体の演出なのでGame Controllerで行うのとすっきりする。

- [Project]ビューの[Audio]フォルダーから[music_background]をドラッグして、[Hierarchy]ビューの[Game Controller]にドロップ

BGMはループ再生したいのでその設定を行う。
- [Hierarchy]ビューから[Game Controller]を選択
- [Inspector]ビューの[Audio Source]コンポーネントの[Loop]欄にチェックを入れる
実行してBGMが鳴ることを確認する。

## 音声の調整
音声のボリュームが調和していないので調整する。プレイヤーのショット音の音量を下げる。

- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューの[Audio Source]コンポーネントの[Volume]を[0.5]にする
- [Hierarchy]ビューから[Game Controller]を選択
- [Inspector]ビューの[Audio Source]コンポーネントの[Volume]を[0.5]にする

以上で調整完了。再生して確認する。気に入らない部分があればさらに調整をする。

次はスコアを表示する。









# 演習
- AudioClip、AudioSource、AudioListenerのそれぞれについて何をするものかを解説せよ

