# 5. [プレイヤー移動:Moving the player](http://unity3d.com/jp/earn/tutorials/projects/space-shooter/moving-the-player?playlist=17147)
## 注意事項
- Unity5から、Rigidbodyなどのコンポーネントのインスタンスが、ゲームオブジェクトに自動的にキャッシュされなくなった。ソースコード内でrigidbodyなどへ直接アクセスできなくなったので、Start()内でインスタンスを自分で取得すること
- 既存のrigidbodyにGetComponent<Rigidbody>()でインスタンスを設定することも可能だが非効率なので、自分でRigidbodyのインスタンスを受け取る変数を定義して利用した方がよい
- その他、詳しくはビデオ中の字幕や[公式FAQ](http://forum.unity3d.com/threads/space-shooter-tutorial-q-a.313899/)を参照のこと。

## スクリプトを作成
スクリプトを一箇所にまとめるためのフォルダーを作ってから、スクリプトを作成する。

- [Project]ビューの[Create]から[Folder]を選択して新しいフォルダーを作成
- 名前を[Scripts]に変更して[Enter]キーを押す
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューから[Add Component]を押して、[New Script]を選択
- [Name]欄に[PlayerController]と入力して[Enter]。PとCは大文字にする。このような書き方をキャメルケースという
- [Language]は[C Sharp]のまま、[Create And Add]を押す。これで、スクリプトの作成とPlayerへの追加が行われる
- [Project]ビューに作成された[PlayerController]をドラッグして、[Scripts]フォルダーにドロップ
- [Scripts]フォルダーを選択
- [PlayerController]をダブルクリックしてエディターを開く

## スクリプトを作成
- {}内を削除
- ビデオにはないが、Rigidbodyを利用するために以下のコードを{}内に記載する
```cs
    Rigidbody rig = null;
    void Start()
    {
        rig = GetComponent<Rigidbody>();
    }
```
- 物理挙動で制御するので、UpdateではなくFixedUpdate()に更新処理を記載する。上記で入力したコードに以下を続ける
```cs
    void FixedUpdate()
    {
    }
```
- Input.GetAxis()で、上下左右操作のアナログ入力を得ることができる。
- Horizontalが水平を表して左右方向
- Verticalが垂直を表して上下方向
- 以上から、入力を変数moveHorizontalとmoveVerticalに得るコードを、上のFixedUpdate()関数の最初に書く
```cs
        float moveHorizontal = Input.GetAxis("Horizontal");
        float moveVertical = Input.GetAxis("Vertical");
```
- 移動はRigidbodyの速度を表すvelocityを利用。これはx,y,zの3つの方向の値を持つ3次元ベクトルで、Unityでは Vector3 型という
-- 今回はy方向へは移動しないので、y方向の移動は0とする
-- x方向はmoveHorizontalの値
-- z方向はmoveVerticalの値
- 以上をVector3型の変数movementを定義して代入するのが以下のコード。上記のコードに続けて入力
```cs
        Vector3 movement = new Vector3(moveHorizontal, 0f, moveVertical);
```
- 移動方向を求めたmovementをRigidobdyの速度であるvelocityに代入することで、プレイヤーを移動させることができる。上記に続けて
以下を入力
```cs
        rig.velocity = movement;
```
- 以上が入力できたら、[すべてを保存]を押してUnityに戻る
- Consoleウィンドウにエラーが表示されていないことを確認したら実行。実行に成功したら、カーソルキーを押してプレイヤーが移動することを確認する。

## 速度を調整
プレイヤーが動くようになったが、速度が遅いので調整する。GetAxis()関数は-1～1の値を返すのでこれでは速度が足りない。速度を調整できるようにする。

- VisualStudioに切り替える
- 5行目付近、変数rigの下に以下のコードを入力する。これに速度を設定する。速度は秒速を指定することになる。
```cs
    public float speed;
```
- 17行目付近から「rig.velocity = movement;」という行を探して、以下の通り書き加える
```cs
        rig.velocity = movement*speed;
```
- 保存をしたらUnityに切り替える
- speedはpublicというキーワードを付加したのでUnityのInspectorに表示されるようになる。Playerを選択して、[Inspector]ビューから[Speed]欄を探して「10」を入力する
- 実行して、カーソルキーで操作。速度を確認する

気持ちよく動くようになったが、プレイヤーが画面外に出て行ってしまう。これを修正する。

## 外に出ていかないようにする
Rigidbodyのpositionを使って移動範囲を限定する。範囲の限定にはMathf.Clamp()という関数を利用する。これは、ある値が、指定の最小値から最大値の間に収まるように数値を調整してくれる関数である。

- using定義の下に以下のように移動範囲の値を保持するためのクラスを作成する
-- [System.Serializable]は、Unityにその下のクラスを認識できるようにするためのキーワード。これを書いておくと、自分で作成したクラスを、Inspectorに表示することができるようになる
```cs
[System.Serializable]
public class Boundary
{
    public float xMin, xMax, zMin, zMax;
}
```
- 12行目付の変数speedの下に以下の変数定義を追加
```cs
    public Boundary boundary;
```
- 24行目付近の[rig.velocity = movement * speed;]という行の下に、以下を追加
```cs
        rig.position = new Vector3(
            Mathf.Clamp(rig.position.x, boundary.xMin, boundary.xMax),
            0f,
            Mathf.Clamp(rig.position.z, boundary.zMin, boundary.zMax)
        );
```
- 以上、入力したらすべて保存して、Unityに切り替える
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューから[PlayerController]コンポーネントの[Boundary]欄を見つけて、左の三角マークを押して開く
- 以下の値を設定
-- xMin=-6
-- xMax=6
-- zMin=-4
-- zMax=8

以上できたら実行して動かしてみよう。画面外へ出なくなった。

スクリプトでやる以外にも、画面を取り囲むようにBoxColliderを配置する方法もある。

## プレイヤーを傾かせる
移動する時にプレイヤーが傾くようにする。回転はtransformのrotationで行える。Unityで回転を扱うのはQuaternionというクラスの役割である。Unityエディターのようにx軸、y軸、z軸中心に回転させたい場合は、Quaternion.Euler()を使ってQuaternionの値を算出する。

- 今回は左右に傾かせたいので、z軸を中心とした回転をさせる。xとyは0のままでよい。
- 回転パラメータは速度を利用。そのままでは角度に対応できないので、速度を角度に対応させる係数tiltを用意して、掛け算で利用する
- VisualStudioに切り替える
- 12行目付近のspeedの定義の下に以下のtiltの定義を入力する
```cs
    public float tilt;
```
- 27行目付近から6行ほど続くrig.positionの次に、以下のコードを入力する
```cs
        rig.rotation = Quaternion.Euler(0f, 0f, rig.velocity.x * -tilt);
```
- すべてを保存
- Unityに切り替える
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューから[Tilt]を探して、3や4などを入力して、実行して、傾き方を調整する

以上で完了。保存をしておく。



