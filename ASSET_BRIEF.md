# Dungeon アセット制作・納品指示書

この指示書の正本は `tochouseito/DungeonAssets` の `main` ブランチにある `ASSET_BRIEF.md`。アセット制作チャットでは、作業開始時と更新の連絡を受けたときにGitHub上の最新版を読み、配置先・命名・検収条件を確認してから作業する。更新によって納品済み素材の改名や移動が必要な場合は、ゲーム側が参照するAsset IDと採用済みの版を確認する。

## ゲームと制作の目的

CueEngineで、見下ろし視点の3Dダンジョン探索ゲームを作る。プレイヤーは拠点で装備と道具を買い、地下遺構を探索して、回収した部品を持ち帰る。現在はタイトルから青銅の保管庫へ進み、踏破後の記録を引き継いで下層保管庫を攻略する。Egobooの低いポリゴン密度や手作り感を雰囲気の参考にする。登場人物、形状、模様、アイコン、マップ、音はこのゲーム用に選定・制作する。

最初の制作目標は、主人公1体、敵1種、武器・盾各1点、組み替え可能な背景部品で構成する1部屋。CueEditorで部屋を組み、同じ敵や小物を何度も配置できる素材を優先する。 [画風の参考](https://egoboo.sourceforge.net/about.html)

## 最初に作るもの

1. 主人公と石造りの小部屋が一緒に見える参考画像を1枚作る。ゲームと同じ見下ろし視点で、輪郭、床と壁の色、人物との大きさの比率を確認する。確認済みの画像を `Authoring/Concepts/visual_target.png` に置く。
2. 最初の3D素材は `floor_stone_2m` とする。Blenderで2 m四方の床を作り、ベースカラーを `64×64` のPNGで用意する。編集用の `.blend` と、取り込み用の `.obj`・`.mtl`・`.png` を下記のパスに保存する。
3. ゲーム側でCueEditorから床を取り込み、マテリアルを適用する。同じ床を2×2に並べ、寸法、継ぎ目、ゲームカメラでの見え方を確認する。確認後に壁と入口を追加する。主人公のTripo試作は参考画像の承認後に始められる。リグとアニメーションは静的素材の取り込み確認後に進める。

## 画風

- 見下ろしでも形が読み取れる、面の少ないシルエット。主人公と敵は輪郭と主色の両方で見分けられるようにする。
- 石と木を中心に、背景は落ち着いた色にする。拾える道具、開閉できる扉、危険な攻撃には識別しやすい色を使う。
- 小物のテクスチャは `64×64`、キャラクターは `128×128` を基準にする。輪郭や模様に必要な場合は調整できる。壁、床、柱には同じテクスチャを使い回せる構成を優先する。
- アニメーションは短い動きでも開始・命中・終了の姿勢が読めるようにする。演出は松明の光、短い攻撃軌跡、命中時の粒子で画面内の変化を伝える。

## 納品する素材

| 優先 | 対象 | 内容と用途 |
|---|---|---|
| 最初 | 主人公 | 1体。武器と盾を別メッシュとして付けられる。待機、移動、近接攻撃、防御、被弾、倒れる動き。 |
| 最初 | 敵 | 1種。同じモデルを複数配置する。待機、移動、攻撃、被弾、倒れる動き。 |
| 最初 | 装備と拾得物 | 片手武器、盾、回復薬、回収部品、通貨を各1種。武器と盾は地面に置いた姿と装備時の姿の両方で使えるようにする。 |
| 最初 | ダンジョン部品 | 床、直線壁、入口の枠、開閉する扉、柱、木箱、松明。床と壁を組み替え、違う部屋を作れる寸法にする。 |
| 次 | 拠点の小物 | 店のカウンター、商品棚、修理対象の装置。最初の店主は主人公とは別の配色と輪郭で識別できる簡単なモデルでよい。 |
| 次 | UI用画像 | 武器、盾、回復薬、回収部品、通貨のアイコン。透過PNGでそろえ、日本語・英語の名前や説明はゲームのデータ側で載せる。 |
| 次 | エフェクト用画像 | 攻撃軌跡と命中用に、背景が透過した簡素な画像を各1点。形と発光色が暗い背景でも判別できるようにする。 |
| 次 | 音源 | アセット制作チャットでフリー素材を探す。探索BGMと拾得SEの候補を先に揃える。タイトル、下層保管庫、戦闘、探索・クリア用の候補は下記の順で探す。 |

## フリー音源の調達

現行のDungeonは両保管庫で探索BGMを再生し、拾得時にSEを鳴らす。この2点から差し替えられるよう、最初に用途ごとに候補を1〜2点挙げる。タイトル専用曲、下層専用曲、追加SEは候補を整理して、ゲーム側で接続するタイミングに合わせて採用する。

| 優先 | 用途と聞こえ方 | 採用時の相対パス |
|---|---|---|
| 先 | 探索BGM。青銅・下層で共用できる、落ち着いた石造遺跡の曲。早いリズムや強い打楽器を控え、SEが聞き取れるもの。 | `Audio/Music/dungeon_explore_loop.ogg` |
| 先 | 拾得SE。歯車と回復薬で共用できる、短く明瞭な音。 | `Audio/SFX/item_pickup_01.wav` |
| 次 | タイトルBGMと下層専用BGM。タイトルは静かな導入、下層は探索曲より緊張感があるもの。 | `Audio/Music/dungeon_title_loop.ogg`、`Audio/Music/lower_vault_loop.ogg` |
| 次 | 戦闘SE。空振り、命中、プレイヤー被弾が聞き分けられる短い音。 | `Audio/SFX/sword_swing_01.wav`、`Audio/SFX/sword_hit_01.wav`、`Audio/SFX/player_hurt_01.wav` |
| 次 | 探索・進行SE。石床の足音、木の扉の開閉、購入、保管庫踏破。 | `Audio/SFX/footstep_stone_01.wav`、`Audio/SFX/door_wood_open_01.wav`、`Audio/SFX/door_wood_close_01.wav`、`Audio/SFX/shop_purchase_01.wav`、`Audio/SFX/vault_clear_01.wav` |

- 素材ごとの配布元と利用条件を確認し、無償で取得でき、公開される `DungeonAssets` への音源ファイルの再配布、ゲームへの同梱、変換・音量調整・ループ編集が可能なものを選ぶ。再配布の条件が不明な素材や、ゲーム内の利用に限られる素材は採用候補から外す。
- CC0を優先し、CC BY 4.0は指定されたクレジット、ライセンスへのリンク、加工の記録を同梱できる場合に候補に含める。 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)
- 候補報告には用途、曲・音の名前、作者、個別素材ページのURL、ライセンスとその根拠、再配布・改変の可否、必要なクレジットを記載する。採用した素材は `ASSETS.md` に追加し、表記と加工内容を `Licenses/provenance.md` に追記する。
- BGMはOgg Vorbis（`.ogg`）、短いSEはPCM（`.wav`）で納品する。BGMはループのつなぎ目、SEは頭の無音、音割れ、同用途での音量差を確認する。

## サイズと組み立て

- 寸法はメートル単位を基準にする。主人公の身長は約1.7 m、床は2 m四方を初回の目安にする。床・壁・入口は同じ基準で接続し、通れる幅をモデルの一覧に記載する。
- 立つものの原点は接地面の中央に置く。開閉する扉の原点は蝶番に合わせ、枠と扉を分ける。武器と盾には握り位置を示す。
- 柱・木箱・敵のように繰り返し配置するものは、元のメッシュとマテリアルを共有できる一つの素材として提供する。広い背景を一体化したモデルは、組み替えと再利用が必要な箇所ごとに分ける。
- キャラクターは移動量をゲーム処理で制御できるよう、移動アニメーションをその場でループさせる。攻撃クリップには命中判定の起点として使えるフレームを記載する。

## 納品形式

| 用途 | 形式 |
|---|---|
| 編集用の原本 | Blenderの `.blend`、元テクスチャ、音源の編集元がある場合はその原本。モデルの寸法、上方向と正面、原点を記録する。 |
| 現行CueEngineで使う静的素材 | `.obj`、使用する場合は対応する `.mtl`、ベースカラー用の `.png`。画像とモデル間の相対参照を保つ。 |
| リグとアニメーションの交換用 | リグ付きの `.blend` と `.glb`。テストで使うクリップ名、ループ有無、装備の取り付け位置を一覧に記録する。CueEngine側のアニメーション取り込み実装に備える。 |
| UI・エフェクト | 透過PNG。アイコンは `64×64` を初回の目安にする。 |
| 音声 | BGMはOgg Vorbisの `.ogg`、短い効果音はPCMの `.wav`。BGMはループの位置を記録し、足音や命中など位置から鳴らす効果音はモノラルを基本にする。 |

## 配置先とファイル名

制作データの配置先は [tochouseito/DungeonAssets](https://github.com/tochouseito/DungeonAssets)。下のパスはアセットリポジトリのルートからの相対パス。ゲーム側では、このリポジトリを `Dungeon/Assets/Content/Shared` にGit submoduleとして展開する。例えば最初のモデルをCueEditorから開くときは `Assets/Content/Shared/Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m.obj` を使う。シーン、スクリプト、ゲーム固有のPrefabは [tochouseito/Dungeon](https://github.com/tochouseito/Dungeon) で管理する。

| 内容 | `DungeonAssets` 内の相対パス |
|---|---|
| 最初の参考画像 | `Authoring/Concepts/visual_target.png` |
| 床の編集用原本 | `Authoring/Environment/Dungeon/floor_stone_2m/floor_stone_2m.blend` |
| 床のモデル | `Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m.obj` |
| 床のOBJ用マテリアル | `Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m.mtl` |
| 床のベースカラー | `Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m_base_color.png` |
| 次に作る壁 | `Models/Environment/Dungeon/wall_stone_2m/wall_stone_2m.obj` |
| 入口の枠と扉 | `Models/Environment/Dungeon/door_frame_stone/door_frame_stone.obj` と `Models/Environment/Dungeon/door_wood/door_wood.obj` |
| 主人公と敵の試作用モデル | `Models/Characters/player/player.obj` と `Models/Characters/cave_guard/cave_guard.obj` |
| 主人公のTripo出力と編集用原本 | `Authoring/Characters/player/player_tripo.glb` と `Authoring/Characters/player/player.blend` |
| 武器と盾 | `Models/Equipment/short_sword/short_sword.obj` と `Models/Equipment/wooden_shield/wooden_shield.obj` |
| UIとエフェクト | `UI/Icons/item_health_potion.png` と `Effects/hit_spark.png` |
| 採用したフリー音源 | `Audio/Music/` と `Audio/SFX/`。各ファイル名は「フリー音源の調達」を参照。 |
| 素材一覧とライセンス表記 | `ASSETS.md` と `Licenses/` |

- アセット名は小文字の半角英数字と `_` で付ける。用途と種類が分かる名前を選び、同じアセットのフォルダ名とモデル名を揃える。画像の用途は `_base_color` のように末尾で表す。通常の更新は同じパスで行い、版はGitで管理する。
- OBJ、MTL、専用テクスチャは同じフォルダに置く。OBJの `mtllib` とMTLの画像パスは相対参照にする。複数素材で共用するテクスチャは `Textures/Shared/` に置き、参照先を重複登録せずに使う。
- `Authoring/` は原本と制作資料の置き場とする。Tripoの出力、編集用の `.blend`、リグ付きの `.glb`、参考画像はここに置き、CueEditorでの取り込み対象は `Models/`、`Textures/` などの納品データから選ぶ。
- CueEditorで取り込んだときに生成される `.cuemeta`、`.cuemodel`、共有用の `.cuemat` は、対応する素材と同じリポジトリに入れる。例えば `floor_stone_2m_base_color.png.cuemeta` はPNGと一緒に管理する。既存素材の更新時はメタデータのAsset IDを維持する。
- `ASSETS.md` には素材名、取り込み用パス、原本のパス、用途、作者または生成ツール、出典と利用条件、必要な修正を記録する。公開リポジトリに配置するのは公開・再配布できるファイルに限る。生成や制作の一時ファイル、CueEngineのビルド出力やキャッシュは納品対象から外す。

制作チャットでは `DungeonAssets` にファイルを配置し、追加したパス、そのまま取り込める素材、取り込みや確認が残っている素材を報告する。アセット側のコミットをゲーム側で採用するときは、`Dungeon` でsubmoduleの参照先を更新する。

## 納品時に確認すること

1. 見下ろしカメラの距離で、主人公・敵・拾得物を見分けられることを、部屋の見本画像で確認する。
2. 床・壁・扉をそれぞれ組み合わせられ、扉が意図した位置を軸に回ることを確認する。柱や木箱は一つの素材を複数配置できる状態にする。
3. 素材一覧にファイル名、使用目的、作者、出典URL、ライセンス、加工の有無を記録する。外部素材は改変とチーム内共有の条件を確認し、必要な著作権表記やライセンス文を同梱する。
4. 編集用の原本とCueEngine用の書き出しをフォルダで分ける。同じ素材を更新する場合は、継続して使うファイル名と役割を維持する。
