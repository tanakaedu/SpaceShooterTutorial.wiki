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
- 書く変数の役目は以下の通り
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
- 上記の意味は以下の通り
  - 1行目はコンポーネントに追加されているオーディオソースのインスタンスを取得
  - 2行目はFire関数をゲーム起動からdelay秒後に呼び出したのち、fireRate秒ごとに繰り返し呼び出す
- Update()をFire()に書き換えて、以下のコードを追加。弾をshotSpawnの位置と向きに撃つ
```
    void Fire () {
        Instantiate(shot, shotSpawn.position, shotSpawn.rotation);
    }
```
- 上書き保存してUnityに切り替える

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
- 変数explosionがnullの時は、爆発を生成しないようにするために、[Instantiate(explosion, transform.position, transform.rotation);]を以下のようにif文で囲う
```
        if (explosion != null)
        {
            Instantiate(explosion, transform.position, transform.rotation);
        }
```
- 以上を書き換えたらすべてを保存してUnityに切り替える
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

## 敵の弾のプレハブ化
1. [Hierarchy]ビューから[Bolt Enemy]をドラッグして、[Project]ビューの[Prefabs]フォルダーにドロップしてプレハブ化
- [Bolt Enemy]が完成したので、[Hierarchy]ビューから[Bolt Enemy]を削除

## 敵の仕上げ
1. [Hierarchy]ビューから[Enemy Ship]を選択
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
- すべてを保存して、Unityに切り替える

以上で、正しく動作する。

# 敵の移動(動画の1:08'36から)
## 移動スクリプトの設定
1. [Project]ビューの[Scripts]フォルダーから[Mover]をドラッグして、[Hierarchy]ビューの[Enemy Ship]にドロップ
- とりあえずアステロイドと同じ速度を設定するために、[Inspector]ビューの[Mover]コンポーネントの[Speed]欄に[-5]を入力
- 実行して動作を確認する

## 出現と動作設定(1:11)
敵の出現方法を考える。敵はアステロイドと同様に、画面上から左右はランダムの位置に出現する。また、左右に角度をつけたい。


