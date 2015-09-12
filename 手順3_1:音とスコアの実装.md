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


# 2. [点数のカウントとスコア表示:Counting points and displaying the score](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/counting-points?playlist=17147)
Asteroidを１つ破壊するごとに10点得点できるようにして、それを表示する。

Unity5からGUITextがCreateメニューから作成できなくなった。空のゲームオブジェクトを作成して、GUITextコンポーネントを追加して手動で作成する。

## スコア表示の作成
スコアのカウントと表示のどちらを先に作るべきだろう。プログラミングでは常に出力を最初に作るとよい。つまり、スコアの表示から作り始めるのが定石である。

- [Shift]と[Ctrl]キーを押しながら[N]を押して空のゲームオブジェクトを作成
- 名前を[Score Text]にする
- [Inspector]ビューから[Add Component]>[Rendering]>[GUIText]を追加
- [Inspector]ビューの[Text]欄に[Score Text]と入力
- [Inspector]ビューの[Transform]を[RESET]
- [Inspector]ビューの[Transform]の[Position]を以下の値にする
    - [X] = 0.5
    - [Y] = 0.5
    - [Z] = 0

## 表示位置の調整
GUI Textは3D空間ではなく、2Dのビューポート(Viewport)座標系になる。ビューポートはこれまで扱ったピクセル座標系とも異なり、画面内を(0,0)から(1,1)に収まるようにした特殊な座標系である。Unityでは(0.5 , 0.5)が画面中心を表し、(0,0)が左下、(1,1)が右上となる。

スコアを画面の左上にくっつける。
- [Hierarchy]ビューから[Score Text]を選択
- [Inspector]ビューの[Transform]の[Position]を以下のように修正
    - [X] = 0
    - [Y] = 1
    - [Z] = 0

表示位置を微調整する。ビューポートで調整を続けるのは値が小さくて難しいので、[Pixel Offset]欄を利用する。これはビューポート座標からピクセル座標分、座標をずらして位置を微調整できるパラメータである。
- [Inspector]ビューの[Pixel Offset]の[X]を「10」、[Y]を「-10」にする

## スコア表示をスクリプトで制御
Score Textのインスタンスを受け取る変数scoreTextと、スコアを記録する変数scoreを定義する。

- [Project]ビューの[Scripts]フォルダーから[GameController]をダブルクリックしてエディターで開く
- 10行目付近の[waveWait]の定義の下に以下を追加
```cs
    public GUIText scoreText;
    int score;
```

スコアを表示する関数UpdateScore()を作成する。
- 30行目付近に[void Start()]関数がある。その下に以下の関数を追加
```cs
    void UpdateScore()
    {
        scoreText.text = "Score: " + score;
    }
```
- ゲーム開始時の初期化とスコア表示を実装したいので[void Score]内の[StartCoroutine(・・・)]の前に以下を追加
```cs
        score = 0;
        UpdateScore();
```
- [void UpdateScore()]の関数の下に以下の関数を追加
```cs
    public void AddScore(int add)
    {
        score += add;
        UpdateScore();
    }
```
- すべてを保存してUnityに切り替える

パラメータを設定する。
- [Hierarchy]ビューから[Game Controller]を選択
- [Hierarhcy]ビューの[Score Text]をドラッグして、[Inspector]ビューの[Game Controller]コンポーネントの[Score Text]欄にドロップ
実行してスコアが表示されることを確認。

## スコア加算処理
このオブジェクトの点数を表す変数scoreValueと、Game Controllerのインスタンスを入れておく変数gameControllerを定義

- [Project]ビューの[Scripts]フォルダーから[DestroyByContact]をダブルクリックしてエディターで開く
- 6行目付近の[playerExplosion]の定義の下に以下を追加。gameControllerの大文字小文字に注意！
```cs
    public int scoreValue;
    GameController gameController;
```

スコアを加算する。
- 22行目付近の[Destroy(other.gameObject);]の上に以下のコードを追加
```cs
        gameController.AddScore(scoreValue);
```

ゲームの開始後にGameControllerのインスタンスを取得する。
- 9行目付近の[gameController]の定義の下に以下を追加
```cs
    void Start()
    {
        GameObject goObj = GameObject.FindWithTag("GameController");
        if (goObj != null)
        {
            gameController = goObj.GetComponent<GameController>();
        }
        if (gameController == null)
        {
            Debug.Log("'Game Controller'スクリプトが見つからなかった。");
        }
    }
```
- すべてを保存してUnityに切り替える

パラメータを設定する。
- [Project]ビューの[Prefabs]から[Asteroid]を選択
- [Inspector]ビューの[Destroy By Contact]コンポーネントの[Score Value]に「10」を入力
- [Hierarchy]ビューから[Game Controller]を選択
- [Inspector]ビューの[Tag]を[GameController]に変更。すでにGameControllerになっていればそのままにしておく
実行して動作を確認する。以上でスコアの実装が完了。GUI Textのパラメータを修正することで文字サイズや書体の変更が可能。

次はミスをした時に無限ループから抜けるなどの制御を実装する。



# 演習
- AudioClip、AudioSource、AudioListenerのそれぞれについて何をするものかを解説せよ
- 他のゲームオブジェクトに追加したスクリプトの関数を呼び出す方法について、Asteroidが爆発した時に得点が入る流れを用いて解説せよ
- 以下のコードが何をしているのか解説せよ
```cs
    void Start()
    {
        GameObject goObj = GameObject.FindWithTag("GameController");
        if (goObj != null)
        {
            gameController = goObj.GetComponent<GameController>();
        }
        if (gameController == null)
        {
            Debug.Log("'Game Controller'スクリプトが見つからなかった。");
        }
    }
```
