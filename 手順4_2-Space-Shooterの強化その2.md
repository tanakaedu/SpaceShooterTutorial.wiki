- [公式ページ SpaceShooterチュートリアル](http://unity3d.com/jp/learn/tutorials/modules/beginner/live-training-archive/extending-space-shooter?playlist=17147)

# 前回までのデータ
敵の作成と、当たり判定の実装ができていなかった場合は、以下からここまでのプロジェクトをダウンロードして続きを作成しよう。
- [ダウンロード](http://edu.amdv.net/dat15/proj1/SpaceShooter4_1.zip)

# 敵の攻撃
## 攻撃用スクリプトファイルの作成
1. [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Add Component]から[New Script]を選択
- [WeaponController]の名前にして、[Create and Add]
- [Project]ビューのルートに作成された[WeaponController]をドラッグして、[Project]ビューの[Scripts]フォルダーにドロップ

## スクリプトの作成
1. 作成した[WeaponController]をダブルクリックしてエディターで開く
- 5行目付近のクラスの中に以下の変数定義を追加する
```
    public GameObject shot;
    public Transform shotSpawn;
    public float fireRate;
    public float delay;

    private AudioSource audioSource;
```
3. 書く変数の役目は以下の通り
  - shot=敵の弾のプレハブ
  - shotSpawn=弾を撃つ場所
  - fireRate=弾を撃つ間隔の秒数
  - delay=最初に弾を撃つまでの待ち秒数
  - audioSource=ショット音のインスタンスを保持するための変数
- Start()関数内に以下のコードを追加
```
        audioSource = GetComponent<AudioSource>();
        InvokeRepeating("Fire", delay, fireRate);
```
1. 上記の意味は以下の通り
  - 1行目はコンポーネントに追加されているオーディオソースのインスタンスを取得
  - 2行目はFire関数をゲーム起動からdelay秒後に呼び出したのち、fireRate秒ごとに繰り返し呼び出す
- Update()をFire()に書き換えて、以下のコードを追加。弾をshotSpawnの位置と向きに撃つ
```
    void Fire () {
        Instantiate(shot, shotSpawn.position, shotSpawn.rotation);
    }
```
1. 上書き保存してUnityに切り替える

## 弾を撃つ場所の設定
1. [Hierarchy]ビューから[Enemy Ship]を右クリックして、[Create Empty]で空のゲームオブジェクトを子供として追加
- 追加したゲームオブジェクトの名前を[Shot Spawn]に変更
- [Scene]ビューを上から見るように切り替えて、敵にフォーカスする
- 弾の発射位置を調整するために弾を見えるようにする。[Project]ビューの[Prefabs]フォルダーから[Bold]をドラッグして、[Hierarchy]ビューの[Shot Spawn]にドロップ
- [Hierarchy]ビューから[Shot Spawn]を選択して、[Inspector]ビューの[Transform]の[Position]の[Z]を操作して、適切な発射場所を設定する。例では-0.5程度
- 弾の方向を下向きにするために、[Inspector]ビューの[Transform]の[Rotation]の[Y]に[180]を設定して反転させる

## 敵の弾を設定
1. [Hierarchy]ビューから[Bolt]を開いて、[VFX]を選択
- [Inspector]ビューの[Mesh Renderer]コンポーネントの[Materials]を開くと、弾のマテリアルが確認できる。クリックして[Project]ビューの場所を確認
- [Project]ビューの[Materials]フォルダー内の[fx_bolt_orange]を選択
- [Edit]メニュー>[Duplicate]で複製する
- 複製した[fx_bolt_orange 1]を選択
- [Inspector]ビューの[Particle Texture]の右下の[Select]を押す
- 表示される中から[fx_lazer_cyan_dff]をダブルクリックして選ぶ
- [fx_bolt_orange 1]の名前を[fx_bolt_cran]に変更
- [Hierarchy]ビューから[VFX]を選択
- [Project]ビューの[Materials]フォルダーから[fx_bolt_cran]をドラッグして、[Inspector]ビューの[Mesh Renderer]コンポーネントの[Materials]の[Element 0]欄にドロップ
- [Hierarchy]ビューの[Bolt]を、[Bolt Enemy]に名前を変更する

## 敵の弾がプレイヤーを破壊するスクリプトの作成
DestroyByContactを利用するが、現在のスクリプトは、敵を破壊してしまうことと、プレイヤーに当たった時に障害物用の爆発が表示されることが問題である。これらを修正する。

1. [Project]ビューの[Scripts]フォルダーから[DestroyByContact]スクリプトをドラッグして、[Bolt Enemy]にドロップ
- [DestroyByContact]をダブルクリックして、エディターで開く
- [OnTriggerEnter()]関数の最初のif文を以下のように書き換えて、Boundaryの他に敵も無視する対象にする
```
        if (other.CompareTag("Boundary") || other.CompareTag("Enemy"))
```
4. 変数explosionがnullの時は、爆発を生成しないようにするために、[Instantiate(explosion, transform.position, transform.rotation);]を以下のようにif文で囲う
```
        if (explosion != null)
        {
            Instantiate(explosion, transform.position, transform.rotation);
        }
```
5. 以上を書き換えたらすべてを保存してUnityに切り替える
- [Hierarhcy]ビューから[Bolt Enemy]を選択
- [Project]ビューの[Prefabs]>[VFX]>[Explosions]フォルダーから[explosion_player]をドラッグして、[Inspector]ビューの[Destroy By Contact]コンポーネントの[Player Explosion]欄にドロップ
- Explosionはnullにしておくので設定不要。スコアも自機が爆発する時は入る必要がないので0のままでよい

## タグの設定
1. [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Tag]欄をクリックして[Add Tag...]を選択
- [Tags]の下の[+]を押して欄を増やして、[Tag 1]の欄に[Enemy]と入力
- [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Tag]欄をクリックして[Enemy]を選択
- [Hierarchy]ビューから[Bolt Enemy]を選択
- [Inspector]ビューの[Tag]欄をクリックして[Enemy]を選択

障害物も敵にする。
1. [Project]ビューの[Prefabs]から全ての[Asteroid]を選択(1つしかない場合は１つでよい)
- [Inspector]ビューの[Tag]欄をクリックして[Enemy]を選択

## 敵の仕上げ
1. [Hierarchy]ビューから[Bolt Enemy]をドラッグして、[Project]ビューの[Prefabs]フォルダーにドロップしてプレハブ化
- [Bolt Enemy]が完成したので、[Hierarchy]ビューから[Bolt Enemy]を削除
- [Hierarchy]ビューから[Enemy Ship]を選択
- [Project]ビューの[Prefabs]フォルダーから[Bolt Enemy]をドラッグして、[Inspector]ビューの[Shot]欄にドロップ
- [Hierarchy]ビューから[Shot Spawn]をドラッグして、[Inspector]ビューの[Shot Spawn]欄にドロップ
- [Inspector]ビューの[Fire Rate]欄を[1.5]、[Delay]欄を[0.5]
- [Project]ビューの[Audio]フォルダーから[weapon_enemy]をドラッグして、[Hierarchy]ビューの[Enemy Ship]にドロップ
- [Inspector]ビューの[Audio Source]コンポーネントから[Play On Awake]欄のチェックを外す
  - このチェックが入っていると、敵が登場した時にショット音がなってしまう。ショット音は、弾を撃つ時にスクリプトで再生するのでこのチェックは不要

以上で実行する。敵の弾が上向きに発射される場合は、以下の修正を行う。
1. [Project]ビューの[Scripts]フォルダーから[Mover]をダブルクリックしてエディターで開く
- 11行目付近から[rig.velocity = Vector3.forward * speed;]という行を探して、以下のように修正する
```
        rig.velocity = rig.transform.forward * speed;
```
1. すべてを保存して、Unityに切り替える

以上で、正しく動作する。


# 敵の移動(動画の1:08'36から)
## 初速度の設定
1. [Project]ビューの[Scripts]フォルダーから[Mover]をドラッグして、[Hierarchy]ビューの[Enemy Ship]にドロップ
- とりあえずアステロイドと同じ速度を設定するために、[Inspector]ビューの[Mover]コンポーネントの[Speed]欄に[-5]を入力
- 実行して動作を確認する

## 左右移動の作成(1:11)
敵の左右方向の動きを考える。アステロイドは直進してくるが、敵は下方向に移動しながら、左右にも移動するようにする。

1. [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Add Component]から[New Script]を選択
- [EvasiveManeuver]という名前にして、[Create and Add]
  - Evasive=回避行動 Maneuver=戦略
- [Project]ビューのルートに作成された[EvasiveManeuver]をドラッグして、[Project]ビューの[Scripts]フォルダーにドロップ
- [EvesiveManeuver]をダブルクリックして、エディターで開く
- 5行目付近のクラス内に以下の変数定義を入力する
```
    public float dodge;
    public float smoothing;
    public float tilt;
    public Vector2 startWait;
    public Vector2 maneuverTime;
    public Vector2 maneuverWait;
    public Boundary boundary;

    private float currentSpeed;
    private float targetManeuver;
    private Rigidbody rb;
```
1. それぞれの役目は以下の通り
  - dodge=身をかわす、さっと避けるなどの意。左右移動の上限速度を表す
  - smoothing=左右移動時に、現在の速度から目的の速度に移行するなめらかさを指定
  - tilt=左右の移動速度を、機体の傾きに変換するための係数
  - startWait=行動を開始するまでのランダム値の範囲。xを最小値、yを最大値として利用
  - maneuverTime=左右移動を実行する時間のランダム値の範囲。xとyは上に同じ
  - maneuverWait=左右移動を停止する時間のランダム値の範囲。xとyは上に同じ
  - boundary=画面外に出ないようにするための範囲
  - currentSpeed=Z方向の移動速度
  - targetManeuver=左右移動する時に目指す目的速度
  - rb=リジッドボディのインスタンス
- [void Start()]関数を以下のように実装する
```
    void Start () {
        rb = GetComponent<Rigidbody>();
        currentSpeed = rb.velocity.z;
        StartCoroutine(Evade());
    }
```
1. 各行の意味は以下の通り
  1. 自分が持っているRigidbodyのインスタンスを変数rbに取得
  - 現在の速度を変数currentSpeedに取得
  - コルーチンEvade()を開始
- 左右の回避行動を管理するコルーチンEvade()を作成する。Start関数の下に以下を追加する
```
    IEnumerator Evade()
    {
        yield return new WaitForSeconds(Random.Range(startWait.x, startWait.y));

        while(true)
        {
            targetManeuver = Random.Range(1, dodge) * -Mathf.Sign(transform.position.x);
            yield return new WaitForSeconds(Random.Range(maneuverTime.x, maneuverTime.y));
            targetManeuver = 0f;
            yield return new WaitForSeconds(Random.Range(maneuverWait.x, maneuverWait.y));
        }
    }
```
1. 上記の意味は以下の通り
  1. IEnumeratorで、コルーチンとして動作するようになる
  - startWait.x～startWait.yの範囲の乱数を求めて、その秒数だけ待つ
  - 無限ループ
  - 変数targetManeuverに、1～dodgeの乱数を求めて、正負を現在のX座標の正負の反対にする。
Unityでは画面の中心が0なので、画面の左側にいる時は右方向に、右側にいる時は左方向に移動するようになる。
  - maneuverTime.x～maneuverTime.yの乱数を求めて、その秒数だけ待つ。この間、FixedUpdateで設定した方向に移動する
  - targetManeuverに0を入れる
  - maneuverWait.x～maneuverWait.yの乱数を求めて、その秒数だけ待つ。この間、敵は左右移動を停止する
- 移動処理を実装する。Rigidbodyで動作させるので、Update()関数をFixedUpdate()に書き換えて、以下の通り実装する
```
    void FixedUpdate () {
        float newManeuver = Mathf.MoveTowards(rb.velocity.x, targetManeuver, Time.fixedDeltaTime * smoothing);
        rb.velocity = new Vector3(newManeuver, 0f, currentSpeed);
        rb.position = new Vector3(
            Mathf.Clamp(rb.position.x, boundary.xMin, boundary.xMax),
            0f,
            Mathf.Clamp(rb.position.z, boundary.zMin, boundary.zMax)
        );

        rb.rotation = Quaternion.Euler(0f, 0f, rb.velocity.x * -tilt);
    }
```
1. 意味は以下の通り
  1. 変数newManeuverに、現在のX速度を、目的の速度であるtargetManeuverに、3番目の引数だけ近づけた値を求める
  - X速度をnewManeuver、Y速度0、Z速度をcurrentSpeedとして新しい速度として設定する
  - 座標rb.positionが、boundaryの範囲に収まるように調整
  - 回転rb.rotationを、オイラー関数で求める。x,y軸は回転させず、z軸を現在の速度に-tiltを掛けた値とする
- 以上で完了。上書き保存して、Unityに切り替える

## EvasiveManeuverのUnityの設定
1. [Hierarchy]ビューから[Enemy Ship]を選択
- [Inspector]ビューの[Evasive Maneuver]コンポーネントの以下のパラメータを入力
  - Dodge= 5
  - Smoothing= 7.5
  - Tilt= 10
  - Start Wait: X= 0.5 / y= 1.5
  - Maneuver Time: X= 1 / Y= 2
  - Maneuver Wait: X= 1 / Y= 2
- [Inspector]ビューの[Evasive Maneuver]コンポーネントの[Boundary]を開いて、以下の通り入力
  - X Min = -6
  - X Max = 6
  - Z Min = -20
  - Z Max = 20
以上、設定できたら実行してみよう。敵が左右に動き始める。しかし、前進しない場合がある。これはスクリプト[Mover]と[Evasive Maneuver]の処理順番が不定だからである。Moverが先に実行されれば問題ないが、逆の順番だと初期速度が0のままなのでZ方向に動作しなくなる。処理順番を調整する。

## スクリプトの処理順番の調整
1. [Edit]メニューから[Project Settings]>[Script Execution Order]を選択
- [Inspector]ビューから[+]を押す
- [Mover]を選択
- [Inspector]ビューから[+]を押す
- [EvasiveManeuver]を選択
- [Apply]を押す
以上で[Mover]が先に実行されるようになるので、前進しなくなる症状がなくなる。


# プレハブ化と出現
敵を障害物と同様に出現させよう。

1. [Hierarchy]ビューから[Enemy Ship]をドラッグして、[Project]ビューの[Prefabs]フォルダーにドロップしてプレハブ化
- [Hierarchy]ビューから[Enemy Ship]を削除
- [Hierarchy]ビューから[Game Controller]を選択
- [Project]ビューの[Prefabs]フォルダーから[Enemy Ship]をドラッグして、[Inspector]ビューの[Game Controller]スクリプトの[Hazards]欄にドロップ
以上で敵がランダムで出現するようになるので実行して試してみよう。


