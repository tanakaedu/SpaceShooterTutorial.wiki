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

## スクリプトを入力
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
    - 今回はy方向へは移動しないので、y方向の移動は0とする
    - x方向はmoveHorizontalの値
    - z方向はmoveVerticalの値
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
プレイヤーが動くようになったが速度が遅い。GetAxis()関数は-1～1の値を返すのでこれでは速度が足りない。速度を調整できるようにする。

- VisualStudioに切り替える
- 5行目付近、変数rigの下に以下のコードを入力する。これに速度を設定する。速度は秒速を指定することになる。
```cs
    public float speed;
```
- 17行目付近から「rig.velocity = movement;」という行を探して、以下の通り書き加える
```cs
        rig.velocity = movement * speed;
```
- 保存をしたらUnityに切り替える
- speedはpublicというキーワードを付加したのでUnityのInspectorに表示されるようになる。Playerを選択して、[Inspector]ビューから[Speed]欄を探して「10」を入力する
- 実行して、カーソルキーで操作。速度を確認する

気持ちよく動くようになったが、プレイヤーが画面外に出て行ってしまう。これを修正する。

## 外に出ていかないようにする
Rigidbodyのpositionを使って移動範囲を限定する。範囲の限定にはMathf.Clamp()という関数を利用する。これは、ある値が、指定の最小値から最大値の間に収まるように数値を調整してくれる関数である。

- using定義の下に以下のように移動範囲の値を保持するためのクラスを作成する
    - [System.Serializable]は、Unityにその下のクラスを認識できるようにするためのキーワード。これを書いておくと、自分で作成したクラスを、Inspectorに表示することができるようになる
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
    - xMin=-6
    - xMax=6
    - zMin=-4
    - zMax=8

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


# 6. [ショットの作成:Creating shots](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/creating-shots?playlist=17147)
アートワークの組み立てとPhysics、C#スクリプトでショットを作成する。

まずは作業を簡単にするためにプレイヤーを非表示にする。
- [Hierarhcy]ビューから[Player]を選択
- [Inspector]ビューの一番上のコンポーネント名の左のチェックを外す
    - プレイヤーが消える

## ゲームオブジェクトの作成
- [Hierarchy]ビューの[Create]から[Create Empty]を選択
- 作成したゲームオブジェクトの名前を「Bolt」に変更する
- [Inspector]ビューの[Transform]の右の歯車から[Reset]を押して位置を初期位置にする
- ビジュアルエフェクトを張り付けるためにもう一つゲームオブジェクトを作成する。[Hierarchy]ビューの[Create]から[3D Object]>[Quad]を選択
- オブジェクト名を[VFX]に変更する
- [VFX]を選択して、[Inspector]ビューの[Transform]の右の歯車から[Reset]を選択
- [VFX]をドラッグして、[Bolt]にドロップする
    - これで、VFXはBoldの子供になる

## 見た目の調整
この段階ではVFXはカメラに対して直角のため、[Game]ビューで見えない。VFXをX軸に対して90°回転させて表示されるようにする。
- [VFX]を選択
- [Inspector]ビューの[Transform]の[Rotation]の[X]を「90」にする
    - これでVFXが画面に表示される

次にアートワークを設定する。
- [Project]ビューの[Textures]フォルダーの左をクリックして開く

[fx_lazer_orange]がショット用のテクスチャ。直接ゲームオブジェクトにドラッグ＆ドロップすると、マテリアルが自動的に作成されるが、今回は自分でマテリアルを作成して適用する。
- [Project]ビューから[Materials]フォルダーを選択
- [fx_bolt_orange]を選択して、[Delete]キーで削除
- [Project]ビューの[Create]から[Material]を選択
- 作成したマテリアルの名前を[fx_bolt_orange]に変更
- [Project]ビューの[Textures]フォルダーから[fx_lazer_orange_dff]をドラッグして、[Inspector]ビューの[Albedo]欄の左の四角の枠にドロップする
    - これでテクスチャーをマテリアルに設定できた
- [Project]ビューの[Materials]フォルダーから[fx_bolt_orange]をドラッグして、[Hierarchy]ビューの[VFX]にドロップ
    - これでテクスチャがVFXに適用される

この段階ではまだ周りの黒い部分が見えてしまう。最初のシェーダーは今回は適当ではない。光っている部分が画面に重ねられて、黒いところは透けていて欲しい。このような場合は加算シェーダーを利用する。

- [Project]ビューの[Materials]フォルダーから[fx_bolt_orange]を選択
- [Inspector]ビューの[Shader]欄をクリックして、[Particles]>[Additive]を選択
    - これで黒の部分は背景が表示されて、白の部分は画面に追加されるようになる
- [Shader]を、[Mobile]>[Particles]>[Additive]にしてみる
    - Mobile用のシェーダーはモバイル用のゲーム以外でも利用できる。通常、Mobile用のシェーダーの方がリソースが軽くなる代わりに、機能やクオリティが下がる。見た目に影響が出ないようであればMobile用のシェーダーを利用することでパフォーマンスの向上が期待できる。今回はMobile用のシェーダーを利用する

## 当たり判定の設定
- [Hierarchy]ビューから[Bolt]を選択
- 動くものに当たり判定を持たせる場合はRigidbodyが必要
- [Add Component]から[Physics]>[Rigidbody]を選択
- 重力は不要なので[Use Gravity]のチェックは外す

当たり判定はBoltが担当するので、VFXからコライダーを外す。
- [Hierarchy]ビューから[VFX]を選択
- [Inspector]ビューの[Mesh Collider]の右の歯車を押して、[Remove Component]を押して削除

Boltの当たり判定をカプセルコライダーで作成する。
- [Hierarchy]ビューから[Bolt]を選択
- [Inspector]ビューから[Add Component]>[Physics]>[Capsule Collider]を選択

球に見えるが、カプセルコライダーは2つの球とそれをつなぐ円筒でできている。これをショットの画像に合わせる。
- [Inspector]ビューの[Casule Collider]コンポーネントの[Radius]の値を小さくして細くする
- 向きが一致していないので、[Direction]欄をクリックして[Z-Axis]に変更
- 画像に合うように[Radius]と[Height]を調整
    - Radius:0.03
    - Height:0.5
- [Is Trigger]にチェックを入れて衝突処理をキャンセルする

## 処理
ショットの動作のスクリプトを作成する。

- [Hierarchy]ビューから[Bolt]を選択
- [Inspector]ビューから[Add Component]>[New Script]を選択
- [Name]を「Mover」にして、[Create And Add]を選択
- [Project]ビューから作成した[Mover]スクリプトをドラッグして、[Scripts]フォルダーにドロップ
- [Scripts]フォルダーを開いて、[Mover]をダブルクリックしてエディターで開く
- クラス内を削除

ゲームオブジェクトが生成されたらすぐにショット自身が自分の速度を設定するようにしたい。生成後にすぐに呼び出されるハンドラーStartを作成して、初速を設定する。
- 初速を表す変数speedと、Rigidbodyのインスタンスを保持する変数rigを定義する
- 以下のコードを{}内に入力する
```cs
    public float speed;
    Rigidbody rig;
```
- Start関数を定義
- Rigidbodyのインスタンスをrigに代入
- rig.velocityに、Z方向(Vector3.forwardで表現できる)にspeedを設定した値を代入する
- 以上を行うコードが以下なので、上記のコードに続けて入力する
```cs
    void Start()
    {
        rig = GetComponent<Rigidbody>();
        rig.velocity = Vector3.forward * speed;
    }
```
- すべてを保存して、Unityに切り替える
- [Hierarchy]ビューから[Bolt]を選択
- [Inspector]ビューの[Mover]コンポーネントの[Speed]欄に「20」を入力

## プレハブ化してテスト
動作は設定できたので、ショットをプレハブ化して動作を試してみる。

- [Hierarchy]ビューから[Bolt]をドラッグして、[Project]ビューの[Prefabs]フォルダーにドロップ
- Boltはスクリプトで生成するのでHierarchyには不要。[Hierarchy]ビューから[Bolt]を選択して、[Delete]キーで削除

以上ができたら実行する。[Project]ビューから[Bolt]プレハブを[Hierarchy]ビューにドロップすると、ショットが飛んでいくようになる。

次に、作成したショットをプレイヤーが撃つように実装する。

# 7. [ショットを発射:Shooting Shots](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/shooting-shots?playlist=17147)
コードの作成とシーンの設定をして、ショットを撃つ。

## プレイヤーを元に戻す
ショットの作成が完了したので、無効にしていたプレイヤーを有効にする。
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューの上方にある[Player]の左のチェックを入れる

## ショットを発射する場所の用意
ショットを発射する場所をゲームオブジェクトで用意する。
- [Ctrl]と[Shift]キーを押しながら[N]キーを押すと、空のゲームオブジェクトが作成できる
- 名前を[Shot Spawn]に変更

ショットの発射場所はプレイヤーに伴って移動するので、Shot SpawnをPlayerの子供にする。
- [Shot Spawn]をドラッグして、[Player]にドロップ

ショットはプレイヤーの前方から発射させたい。Shot Spawnの位置を調整する。
- [Player]の左側の三角をクリックして開く
- [Shot Spawn]を選択して、[Scene]ビューを見ながら場所を調整する。[Transform]>[Position]>[Z]を「1.25]ぐらいに設定
- [Project]ビューから[Bolt]プレハブをドラッグして、[Shot Spawn]にドロップすると、発射場所が確認できる。確認が完了したら[Hierarchy]の[Bolt]は削除しておく

## ショットを撃つスクリプトをプレイヤーのスクリプトに追加
スクリプトを開く。
- [Hierarchy]ビューから[Player]を選択
- [Inspector]ビューから[PlayerController]コンポーネントを探して、[Script]の欄をダブルクリックしてエディターで開く

ショットのプレハブを保持するshotと、発射場所を保持するshotSpawnを定義する。
- 14行目付近の[boundary]の定義の下に以下を追加
```cs
    public GameObject shot;
    public Transform shotSpawn;
```

ショットボタン(左[Ctrl]キー)が押された時に、ショットのプレハブからゲームオブジェクトをシーンに生成する。今回ははPhysicsは利用しないのでUpdate()関数に実装する。
- 20行目付近から[void FixedUpdate()]関数を見つけて、その上に以下を追加して、フレームごとに処理する関数を作成
```cs
    void Update()
    {
        Instantiate(shot, shotSpawn.position, shotSpawn.rotation);
    }
```
Instantiateを使うとプレハブをシーンに生成できる。Instantiateの使い方などは、VisualStudio内にコードを書いて(を書くとポップアップに表示される。また、Webブラウザーで「unity3d instantiate」のキーワードで検索をして、「Object.Instantiate - Unity - Scripting API:」というページを選ぶと公式のリファレンスを参照できる。

- 上書き保存をしてUnityに切り替える
- [Hierarchy]ビューから[Player]を選択
- [Project]ビューの[Prefabs]フォルダー内の[Bolt]をドラッグして、[Inspector]ビューの[Player Controller]コンポーネントの[Shot]欄にドロップ
- [Hierarchy]ビューの[Shot Spawn]をドラッグして、[Inspector]ビューの[Shot Spawn]欄にドロップ
実行してみよう。フレームごとにショットを連射するようになる。

キーを押した時にショットを撃つようにする。さらにそのままだとボタンを押しっぱなしにすると次々に撃ってしまうので、一定時間が経たないと次のショットを撃てないようにする。

- 17行目付近の[shotSpawn]の定義の下に以下の時間を管理するための変数を定義する。
```cs
    public float fireRate;
    float nextFire;
```
- 先ほど入力した[void Update()]関数を以下のように修正する
```cs
    void Update()
    {
        if (Input.GetButton("Fire1") && (Time.time > nextFire)) {
            nextFire = Time.time + fireRate;
            Instantiate(shot, shotSpawn.position, shotSpawn.rotation);
        }
    }
```
- すべて保存して、Unityに切り替える

弾を撃つ間隔を設定する。
- [Hierarchy]ビューから[Player]を選択
- 1秒間に4発撃つようにしたいので、[Fire Rate]欄を「0.25」にする

実行して左[Ctrl]キーを押すと、秒速4発でショットを撃つようになる。現在はショットが画面外に出ても消えずに残ってしまう。今後のステップで、画面外に出たらショットを消すなどを行う。


# 演習
- プレイヤーを移動させるスクリプトを抜き出して、コードの解説をせよ
- 画面外に出ないようにするコードを抜き出して、コードの解説をせよ
- InstantiateについてWebで検索して、使い方を解説せよ
- ショット時に使われているInstantiateのコードの解説をせよ
- Input.GetAxisRaw()について調べよ。現在利用しているInput.GetAxis()を変更した時にどのように動作が変化するか観察せよ

