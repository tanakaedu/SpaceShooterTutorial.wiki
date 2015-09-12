3. [ゲーム終了:Ending the game](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/ending-the-game?playlist=17147)
ゲームを終了させて、ゲームオーバーとリスタートのための情報をラベルで表示する。

プレイヤーが破壊されたら障害物の出現を停止して、ゲームの終了と、リスタートのための情報を表示する。

## 情報表示用のゲームオブジェクトの作成
先に作成したScore Textを含め、新しく作成する2つのラベルをまとめるために新しくDisplay Textというゲームオブジェクトを作成する。
- [Shift]と[Ctrl]キーを押しながら[N]キーを押す
- 名前を[Display Text]に変更する
- [Inspector]ビューの[Transform]を[Reset]する
- [Hierarchy]ビューの[Score Text]をドラッグして、[Display Text]にドロップ。Score TextをDisplay Textの子供にする

## ゲームのリスタート用のラベルの作成
- [Shift]と[Ctrl]キーを押しながら[N]キーを押す
- 名前を[Restart Text]に変更する
- [Inspector]ビューの[Transform]を[Reset]する
- [Inspector]ビューから[Add Component]>[Rendering]>[GUI Text]を追加
- [Inspector]ビューの[Text]欄に[Restart Text]を入力
- [Inspector]ビューの[Transform]の[Position]の[X]を「1」、[Y]を「1」にする

画面外に表示されてしまうので、スコアと同じように右上に表示されるように調整する。

文字の基準位置を左上から右上に変更する。
- [Inspector]ビューの[GUI Text]コンポーネントの[Anchor]を[Upper Right]に変更

ラベルの幅の中で文字を右に揃えるための変更をする。
- [Inspector]ビューの[GUI Text]コンポーネントの[Alignment]を[Right]に変更

スコアに揃えるための微調整を行う。
- [Inspector]ビューの[GUI Text]コンポーネントの[Pixel Offset]を以下の値にする
    - [X] = -10
    - [Y] = -10

Display Textの子にする。
- [Hierarchy]ビューの[Restart Text]をドラッグして、[Display Text]にドロップ

## ゲームオーバー用のテキストを作成
先ほどと同様にゲームオーバー用のテキストを作成。
- [Shift]と[Ctrl]キーを押しながら[N]キーを押す
- 名前を[Game Over Text]に変更する
- [Inspector]ビューの[Transform]を[Reset]する
- [Inspector]ビューから[Add Component]>[Rendering]>[GUI Text]を追加
- [Inspector]ビューの[Text]欄に[Game Over Text]を入力

配置を調整する。
- [Inspector]ビューの[Transform]の[Position]の[X]を「0.5」、[Y]を「0.6」にする
- [Inspector]ビューの[GUI Text]コンポーネントの[Anchor]を[Middle Center]に変更
- [Inspector]ビューの[GUI Text]コンポーネントの[Alignment]を[Center]に変更

Display Textの子にする。
- [Hierarchy]ビューの[Game Over Text]をドラッグして、[Display Text]にドロップ

## ゲームオーバーの表示
bool型のゲームオーバー状態を表すフラグgameOverと、リスタート状態を表す変数restart。GUITextを受け取るgameOverTextとrestartTextを定義する。
- [Project]ビューの[Scripts]フォルダーから[GameController]をダブルクリックしてエディターで開く
- 13行目付近の[score]の定義の下に以下を追加する
```cs
    public GUIText gameOverText;
    public GUIText restartText;
    private bool gameOver;
    private bool restart;
```

ゲームが起動した時にフラグや文字の初期値を設定する。
- 36行目付近の[void Start()]関数の最初にある[score = 0;]の前あたりに以下のコードを追加
```cs
        gameOver = false;
        restart = false;
        gameOverText.text = "";
        restartText.text = "";
```

外部からゲームオーバー状態に切り替えるための関数GameOverを作成する。
- 52行目付近の[public void AddScore()]関数の下に以下の関数を追加
```cs
    public void GameOver()
    {
        gameOverText.text = "Game Over!";
        gameOver = true;
    }
```
- すべてを保存してUnityに切り替える

ゲームオーバー時に作成したGameOver()関数を呼び出す。
- Visual Studioのタブから[DestroyByContact]を選択。見つからない時は、Unityに切り替えて、[Project]ビューの[Scripts]フォルダーから[DestroyByContact]をダブルクリック
- 23行目付近のプレイヤーの爆発を発生させている[Instantiate(playerExplosion,・・・)]の行の下に以下を追加
```cs
            gameController.GameOver();
```
- すべてを保存してUnityに切り替える

パラメータの設定。
- [Hierarchy]ビューから[Game Controller]を選択
- [Hierarchy]ビューの[Display Text]の[Game Over Text]をドラッグして、[Inspector]ビューの[Game Controller]コンポーネントの[Game Over Text]欄にドロップ
- 同様に[Hierarchy]ビューの[Restart Text]をドラッグして、[Inspector]ビューの[Restart Text]欄にドロップ
実行して動作を確認。ゲームオーバーになった時に画面にゲームオーバーが表示されることを確認する。

## リスタートの実装
ゲームオーバーになって、Asteroidの出現が途切れたらRestartメッセージを表示して、Asteroidの出現を停止する。

- [Project]ビューの[Scripts]フォルダーから[Game Controller]をダブルクリックしてエディターで開く
- 32行目付近に[yield return new WaitForSeconds(waveWait);]があるので、その下に以下のコードを追加
```cs
            if (gameOver)
            {
                restartText.text = "Press 'R' for Restart";
                restart = true;
                break;
            }
```
- すべて保存してUnityに切り替える
実行してゲームオーバーにする。Asteroidが途切れたところでリスタートメッセージが表示されて、Asteroidの出現が停止することを確認する。

Rキーでリスタートするようにする。Rキーのチェックはフレームごとに行いたいので、Update()関数を定義してそこに実装する。
- 20行目付近の[IEnumerator SpawnWaves()]関数の上に以下のコードを追加
```cs
    void Update()
    {
        if (restart && Input.GetKeyDown(KeyCode.R))
        {
            Application.LoadLevel(Application.loadedLevel);
        }
    }
```
- すべてを保存してUnityに切り替える
実行して動作を確認。ゲームオーバーになって、メッセージが表示されたらRを押す。ゲームがリスタートすればOK。

## 文字サイズの調整
文字サイズを微調整する。

- [Hierarchy]ビューから[Score Text]を選択してから、[Shift]キーを押しながら[Restart Text]を選択
- [Inspector]ビューの[GUI Text]コンポーネントの[Font Size]を「20」にして少し大きくする
- [Hierarchy]ビューから[Game Over Text]を選択
- [Inspector]ビューの[GUI Text]コンポーネントの[Font Size]を「25」にして少し大きくする
実行して動作を確認する。

以上でゲームパートは完成。最後にWeb Player用にビルドして配信設定を行う。



# 演習
- ゲームオーバーになった時にAsteroidが出現しなくなるのはどうしてか。プログラムの流れを簡潔に解説せよ
- GameControllerスクリプト内の「IEnumerator SpawnWaves()」関数を抜き出して、1行1行について何をしているかを解説せよ
- Input.GetKeyDown()とInput.GetKey()とInput.GetKeyUp()の3つの関数の違いを簡潔に解説せよ


