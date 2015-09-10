# 1. [境界線:Boundary](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/boundary?playlist=17147)
ゲームエリアの境界線を表すボックスを作成して、そこから外に出たオブジェクトを削除する。

これまでの手順でショットを撃てるようになったが、Z方向に永遠に飛んで行って消えることがない。ゲームエリアから出たオブジェクトを削除するようにする。方法は多数あるが、ここではゲームエリアを表すボックスを作成して、そのボックスから離れたショットを消すことにする。このボックスは他にも、障害物などの配置や削除に利用できる。

## ボックスの作成
- [Hierarchy]ビューの[Create]から[3D Object]>[Cube]でボックスを作成
- 名前を[Boundary]に変更
- [Inspector]ビューの[Transform]の歯車から[Reset]を選択して、原点に配置

Boundaryは外に出たことを検出するのが目的で、衝突されては困る。オブジェクトの衝突を避けるためにBox ColliderのIs TriggerをONにする。
- [Inspector]ビューの[Box Collider]コンポーネントの[Is Trigger]にチェックをいれる

[Game]ビューを見ながらBoundaryのサイズを調整して、ゲームエリア全体に広げる。画面の中央はMain Cameraの座標なので、確認してBoundaryの座標を設定する。設定するのはX,Z座標だけでよい。
- [Hierarchy]ビューから[Main Camera]を選択
- [Inspector]ビューの[Transform]コンポーネントの[Position]の[X]が[0]、[Z]が[5]なのを確認
- [Hierarchy]ビューから[Boundary]を選択
- [Inspector]ビューの[Transform]コンポーネントの[Position]を[X]が[0]、[Z]が[5]に設定

ゲームエリアの大きさにする。Backgroundを見るとXが15。画面の高さはMain CameraのSizeの2倍なので20。
- [Game]ビューを見ながら、[Inspector]ビューの[Transform]コンポーネントの[Scale]を調整
    - [X]=15
    - [Z]=20
- 設定ができたら、[Inspector]ビューの[Mesh Renderer]のチェックを外して非表示にする

## スクリプトの作成
外に出るオブジェクトを監視するスクリプトを作成する。

- [Hierarchy]ビューから[Boundary]を選択
- [Inspector]ビューの[Add Component]>[New Script]を選択
- 名前を[DestroyByBoundary]として、[Create And Add]で作成と追加を行う
- [Project]ビューのルートにスクリプトが生成されるので、[Scripts]フォルダーにドラッグ＆ドロップして移動
- [Project]ビューの[Scripts]フォルダーを開いて、[DestroyByBoundary]をダブルクリックしてエディターで開く
- {}の間のコードを削除
- {}内に以下のコードを追加する
```cs
    void OnTriggerExit(Collider other)
    {
        Destroy(other.gameObject);
    }
```
- すべて保存して、Unityに切り替える
実行する。ショットを撃って[Hierarchy]を観察すると、ショットが画面外に出た時にBoltが減っていくことが確認できる。

動作確認ができて、正常に動作していたら、メッシュ表示機能は不要になるので削除する。
- [Hierarchy]ビューから[Boundary]を選択
- [Inspector]ビューの[Mesh Renderer]の右の歯車をクリックして[Remove Component]で削除
- 同様の方法で[Cube (Mesh Filter)]も削除
- [Ctrl]+[S]キーで保存

# 2. [障害物の作成:Creating hazards](http://unity3d.com/jp/learn/tutorials/projects/space-shooter/creating-hazards?playlist=17147)
Asteroid(小惑星)を障害物として登場させて、プレイヤーを攻撃する。

## Asteroidオブジェクトの作成
ショットのBoltプレハブと同様の考え方で小惑星のプレハブを生成する。
- [Shift]と[Ctrl]を押しながら[N]キーで空のゲームオブジェクトを作成
- 名前を[Asteroid]に変更
- [Inspector]ビューの[Transform]を[Reset]する
- [Inspector]ビューの[Transform]の[Position]の[Z]に「8」を入力して、画面の上部に配置

作成済みのAsteroidモデルをAsteroidオブジェクトに組み込む。この時、ルートオブジェクトにモデルを読み込まずに子供にしておくと制御が簡単になる。
- [Project]ビューの[Models]フォルダーを開く
- Asteroid用のオブジェクトが3種類用意されている。このうちの一つを利用。[prop_asteroid_01]をドラッグして、[Hierarchy]ビューの[Asteroid]にドロップ
- [Hierarchy]ビューの[prop_asteroid_01]を選択
- [Inspector]ビューの[Transform]を[Reset]する

Asteroidは動いて当たり判定があるのでRigidbodyを設定しておく。
- [Hierarchy]ビューから[Asteroid]を選択
- [Inspector]ビューから[Add Component]>[Physics]>[Rigidbody]を選択
- 重力落下は不要なので[Inspector]ビューの[Use Gravity]のチェックを外す

当たり判定を追加する。
- [Inspector]ビューから[Add Component]>[Physics]>[Capsule Collider]を選択

[Scene]ビューを見ながら、[Capsule Collider]の大きさを調整する
- [Inspector]ビューの[Capsule Collider]コンポーネントにある[Edit Collider]を有効にすると、[Scene]ビューのコライダーに操作用のハンドルが表示されて、[Scene]ビュー上で大きさを調整できる
- おおよそ、[Radius]が「0.45」、[Height]が「1.5]でよい
できたら実行して、プレイヤーをAsteroidにぶつけて当たり判定が設定できていることを確認。

## 回転させる
- [Hierarchy]ビューから[Asteroid]を選択
- [Inspector]ビューから[Add Component]>[New Script]を選択
- 名前を[RandomRotator]にして、[Create And Add]で作成と追加
- [Project]ビューのルートにスクリプトが生成されるので、[Scripts]フォルダーにドラッグ＆ドロップして移動
- [RandomRotator]スクリプトをダブルクリックしてエディターで開く

tumbleというfloat型のパラメータと、Rigidbodyのインスタンスを記録しておく変数を追加して、生成された時に回転速度を設定する。
- {}内を削除して、以下のコードを入力する。
```cs
    public float tumble;
    Rigidbody rig;

	// Use this for initialization
	void Start () {
        rig = GetComponent<Rigidbody>();
        rig.angularVelocity = Random.insideUnitSphere * tumble;
	}
```
- すべて保存して、Unityに切り替える
- [Hierarchy]ビューから[Asteroid]を選択
- [Inspector]ビューの[Random Rotator]コンポーネントの[Tumble]欄に「5」を入力
実行して動作を確認する。Asteroidが回転すればOK。実行する度に回転の仕方が変更される。

実行してしばらく経つとAsteroidの回転が遅くなっていく。RigidbodyにはDragとAngular Dragという2つのパラメータがあり、前者は空気抵抗、後者は回転抵抗を表す。後者が0.05とわずかながら設定されているため、時間の経過とともに回転が遅くなってしまう。このパラメータを0にして回転速度が減らないようにする。
- [Inspector]ビューの[Rigidbody]コンポーネントの[Angular Drag]を「0」にする

## ショットに反応させる
ショットがAsteroidに当たっても何も起きない。これはショットにIs Triggerが設定されていて衝突しないからである。両者が作用するようにするにはスクリプトで制御する必要がある。

- [Hierarchy]ビューから[Asteroid]を選択
- [Inspector]ビューから[Add Component]>[New Script]を選択
- 名前を[DestroyByContact]にして、[Create And Add]で作成と追加
- スクリプトが[Project]ビューのルートにできるので、[Scripts]フォルダーにドラッグ＆ドロップして移動
- [Scripts]フォルダー内の[DestroyByContact]をダブルクリックしてエディターで開く

接触時に、接触した相手と自分を破棄するコードを作成する。
- {}内を全て削除
- {}に以下のコードを追加
```cs
    void OnTriggerEnter(Collider other)
    {
        Destroy(other.gameObject);
        Destroy(gameObject);
    }
```
- すべてを保存してUnityに切り替える
実行して何が起きるか観察しよう。消えた原因を検討してみよう。

- OnTriggerEnter()内に以下を追加。処理順番はどこでもよい
```cs
        Debug.Log(other.name);
```
- すべて保存してUnityに切り替える
実行してフッターに何が表示されるかを確認する。表示されたのがAsteroidに接触して消えたオブジェクトの名前である。

## Tagを設定
これを直すために当たり判定が無効な相手を特定するコードを追加する。
- [Hierarchy]ビューから[Boundary]を選択
- [Tag]欄をクリックして、[Add Tag...]を選択
- [Inspector]ビューの[Tags]欄の[+]を押す
- [Tag 0]を「Boundary」にする
- [Hierarchy]ビューから[Boundary]を選択
- [Inspector]ビューの[Tag]から[Boundary]を選択

スクリプトにTagがBoundaryだった時は処理をしないようにするコードを追加する。
- [Visual Studio]に切り替える
- [OnTriggerEnter()]関数内を以下の通り書き換える
```cs
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Boundary"))
        {
            return;
        }
        Destroy(other.gameObject);
        Destroy(gameObject);
    }
```
- すべて保存して、Unityに切り替える
実行して確認する。今度は期待通りの動作をする。

これで回転して、破壊できるAsteroidができあがった。次は爆発とAsteroidの移動を実装して、シーンを制御できるようにプレハブ化する。


# 演習
- OnTriggerExitがどういうもので、どのように使うかを解説せよ
- Destroyがどういうもので、どのように使うかを解説せよ
- Rigidbody.angularVelocityが何かを解説せよ
- Random.insideUnitSphereの使い方を解説せよ
- OnTriggerEnterがどういうもので、どのように使うかを解説せよ
- DestroyByContact()スクリプト内のOnTriggerEnter()が何をしているかを解説せよ






