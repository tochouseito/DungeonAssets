# Dungeon 素材一覧

2026-12-10 更新。制作仕様は [ASSET_BRIEF.md](ASSET_BRIEF.md)、出典と利用条件は [制作記録](Licenses/provenance.md) を参照。

[採用した見本](Authoring/Concepts/visual_target.png) · [納品したモデルと画像のプレビュー](Authoring/Concepts/asset_preview.png) · [石床の2×2配置](Authoring/Concepts/floor_stone_2m_2x2.png)

## 静的モデル

すべて Blender 5.3 で新規制作。寸法は幅 × 奥行 × 高さ（m）。編集原本は Z-up、OBJ は Y-up、正面のある素材は Blender の −Y 側が OBJ の +Z 側に対応する。1素材につき1メッシュ・1マテリアル。各 OBJ と同じディレクトリに同名の MTL、CueEngine のモデルとマテリアルがある。

| 素材と用途 | 取り込み用 | 編集原本 | 寸法（m） | 三角形 |
| --- | --- | --- | --- | ---: |
| 2 mグリッドの歩行面 | [floor_stone_2m.obj](Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m.obj) | [.blend](Authoring/Environment/Dungeon/floor_stone_2m/floor_stone_2m.blend) | 2 × 2 × 0 | 2 |
| 床置きの松明。炎は静的メッシュ | [standing_torch.obj](Models/Environment/Dungeon/standing_torch/standing_torch.obj) | [.blend](Authoring/Environment/Dungeon/standing_torch/standing_torch.blend) | 0.444 × 0.444 × 1.185 | 384 |
| 繰り返し配置する八角柱 | [stone_pillar.obj](Models/Environment/Dungeon/stone_pillar/stone_pillar.obj) | [.blend](Authoring/Environment/Dungeon/stone_pillar/stone_pillar.blend) | 0.804 × 0.804 × 2.22 | 420 |
| 斜めの補強板を付けた木箱 | [wooden_crate.obj](Models/Environment/Dungeon/wooden_crate/wooden_crate.obj) | [.blend](Authoring/Environment/Dungeon/wooden_crate/wooden_crate.blend) | 0.76 × 0.826 × 0.735 | 364 |
| 拠点の商品棚 | [goods_shelf.obj](Models/Environment/Hub/goods_shelf/goods_shelf.obj) | [.blend](Authoring/Environment/Hub/goods_shelf/goods_shelf.blend) | 1.3 × 0.538 × 1.654 | 420 |
| 歯車と折れた配管を持つ修理対象 | [repair_device.obj](Models/Environment/Hub/repair_device/repair_device.obj) | [.blend](Authoring/Environment/Hub/repair_device/repair_device.blend) | 1.09 × 0.88 × 1.18 | 852 |
| 拠点の店頭カウンター | [shop_counter.obj](Models/Environment/Hub/shop_counter/shop_counter.obj) | [.blend](Authoring/Environment/Hub/shop_counter/shop_counter.blend) | 2 × 0.851 × 0.992 | 252 |
| 着脱・拾得用の片手剣 | [short_sword.obj](Models/Equipment/short_sword/short_sword.obj) | [.blend](Authoring/Equipment/short_sword/short_sword.blend) | 0.254 × 0.076 × 0.879 | 342 |
| 着脱・拾得用の木製丸盾 | [wooden_shield.obj](Models/Equipment/wooden_shield/wooden_shield.obj) | [.blend](Authoring/Equipment/wooden_shield/wooden_shield.blend) | 0.52 × 0.191 × 0.516 | 584 |
| 赤い回復薬 | [health_potion.obj](Models/Pickups/health_potion/health_potion.obj) | [.blend](Authoring/Pickups/health_potion/health_potion.blend) | 0.17 × 0.17 × 0.244 | 240 |
| 回収する真鍮色の歯車 | [salvage_gear.obj](Models/Pickups/salvage_gear/salvage_gear.obj) | [.blend](Authoring/Pickups/salvage_gear/salvage_gear.blend) | 0.265 × 0.056 × 0.265 | 432 |
| 四方の刻印が入った通貨 | [vault_coin.obj](Models/Pickups/vault_coin/vault_coin.obj) | [.blend](Authoring/Pickups/vault_coin/vault_coin.blend) | 0.145 × 0.145 × 0.019 | 100 |

床の専用画像は [floor_stone_2m_base_color.png](Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m_base_color.png)、初回納品の小物・装備など11モデルと木扉は [共用の色見本テクスチャ](Textures/Shared/dungeon_items_base_color.png) を使用。どちらも64×64のRGB画像。元テクスチャは各 .blend にも同梱している。

### 配置と装備

- 床は上面中央が原点の片面メッシュ。上面が Y=0、X/Z が −1〜+1 m。2×2配置では X/Z にそれぞれ 0 m と 2 m を指定する。1枚の歩行面の幅は2 m。
- 設置物と拾得物の高さ原点は接地面。松明の点光源と回収判定はゲーム側で設定する。
- 片手剣は柄の中央、丸盾は裏の握りの中央が原点。OBJ の剣先は +Y、盾の表は +Z。どちらも同じメッシュで装備と地面置きに対応する。地面置きの例は、両方を X 軸 −90° 回転して、剣を Y=0.038 m、盾を Y=0.016 m に置く。

## 画像

| 内容 | PNG | 原本・制作方法 |
| --- | --- | --- |
| 採用した見下ろし画面の参考画像 | [visual_target](Authoring/Concepts/visual_target.png) | OpenAI画像生成。本作向けの制作原本 |
| 主人公の単体資料 | [player_reference](Authoring/Concepts/player_reference.png) | OpenAI画像生成。本作向けの制作原本 |
| 洞窟の番兵の単体資料 | [cave_guard_reference](Authoring/Concepts/cave_guard_reference.png) | OpenAI画像生成。本作向けの制作原本 |
| 拠点店主の単体資料 | [shopkeeper_reference](Authoring/Concepts/shopkeeper_reference.png) | OpenAI画像生成。本作向けの制作原本 |
| 赤い回復薬のアイコン | [item_health_potion](UI/Icons/item_health_potion.png) | 同名モデルをBlenderで描画。64×64・透過 |
| 回収する真鍮色の歯車のアイコン | [item_salvage_gear](UI/Icons/item_salvage_gear.png) | 同名モデルをBlenderで描画。64×64・透過 |
| 着脱・拾得用の片手剣のアイコン | [item_short_sword](UI/Icons/item_short_sword.png) | 同名モデルをBlenderで描画。64×64・透過 |
| 四方の刻印が入った通貨のアイコン | [item_vault_coin](UI/Icons/item_vault_coin.png) | 同名モデルをBlenderで描画。64×64・透過 |
| 着脱・拾得用の木製丸盾のアイコン | [item_wooden_shield](UI/Icons/item_wooden_shield.png) | 同名モデルをBlenderで描画。64×64・透過 |
| 剣の軌跡 | [attack_trail](Effects/attack_trail.png) | 本作用に図形から描画。64×64・透過、PNGが原本 |
| 命中の火花 | [hit_spark](Effects/hit_spark.png) | 本作用に図形から描画。64×64・透過、PNGが原本 |

## 初回納品の取り込み結果

- CueEditor と同じ現行ソースの `import_obj_model` をローカルでビルドし、一時プロジェクトの `Assets/Content/Shared` 配下から全12モデルを取り込んだ。AssetCatalog からメッシュ・マテリアル・テクスチャを解決し、再取り込みで12組の .cuemodel／.cuemat と2個の .cuemeta がバイト単位で一致した。納品物にはこの出力を含む。
- Blender で全OBJを再読み込みし、メッシュ・UV・テクスチャ・三角形数と寸法を確認。全 .blend は再オープンし、同梱した画像を確認した。

## 2つの保管庫に追加した静的モデル

[納品モデルを並べた見下ろしプレビュー](Authoring/Concepts/vault_static_preview.png)。人物は参考画像をもとにBlenderで造形した静的メッシュ。各OBJと同じ場所に MTL、.cuemodel、.cuemat がある。

| 用途 | 取り込み用 | 編集用 | 幅 × 奥行 × 高さ（m） | 三角形 |
| --- | --- | --- | --- | ---: |
| 主人公。フードと赤茶のケープ、別持ちの剣・盾 | [player.obj](Models/Characters/player/player.obj) | [.blend](Authoring/Characters/player/player.blend) | 0.876 × 0.419 × 1.699 | 4,338 |
| 両保管庫に複数配置する番兵 | [cave_guard.obj](Models/Characters/cave_guard/cave_guard.obj) | [.blend](Authoring/Characters/cave_guard/cave_guard.blend) | 1.687 × 0.584 × 1.712 | 3,696 |
| 2 mグリッドの直線壁 | [wall_stone_2m.obj](Models/Environment/Dungeon/wall_stone_2m/wall_stone_2m.obj) | [.blend](Authoring/Environment/Dungeon/wall_stone_2m/wall_stone_2m.blend) | 2.00 × 0.20 × 2.40 | 968 |
| 入口枠。開口は幅1.20 m、高さ2.00 m | [door_frame_stone.obj](Models/Environment/Dungeon/door_frame_stone/door_frame_stone.obj) | [.blend](Authoring/Environment/Dungeon/door_frame_stone/door_frame_stone.blend) | 2.00 × 0.20 × 2.40 | 880 |
| 右蝶番の木扉 | [door_wood.obj](Models/Environment/Dungeon/door_wood/door_wood.obj) | [.blend](Authoring/Environment/Dungeon/door_wood/door_wood.blend) | 1.16 × 0.12 × 1.96 | 1,136 |

- 主人公と番兵は足元中央が原点。個体ごとの128×128ベースカラーを使用する。主人公の右手・左手にある `grip_R` と `grip_L` は編集用の装備位置マーカー。OBJローカル座標（m）は右手 (−0.373, 0.747, +0.088)、左手 (+0.373, 0.747, +0.088)。既存の片手剣と丸盾を別メッシュで装備できる。
- 壁と枠は接地面中央が原点。壁のピッチは2 m、枠の開口は1.20 × 2.00 m。床の石テクスチャを共有する。扉は現行の共通色テクスチャを使い、原点を蝶番に置いた。枠中心を基準に扉の原点を CueEngine 座標 (+0.562, +0.020, +0.120) m に置く。Y軸回転0°で閉、+90°で開。全開時の通行幅は1.144 m以上。

## ゲーム用音源

各音源と同じディレクトリにある .cuesound に Asset ID と再生範囲を記録した。BGMは44.1 kHzステレオの Ogg Vorbis。表のフレーム範囲は開始を含み、終端を含まない。SEは44.1 kHz・16-bit・モノラルのPCM WAV。作者・個別配布ページ・編集元・加工は [出典と利用条件](Licenses/provenance.md) を参照。

| 用途 | 配置ファイル | ループ区間または長さ |
| --- | --- | ---: |
| 探索・両保管庫共用 | [dungeon_explore_loop.ogg](Audio/Music/dungeon_explore_loop.ogg) | 0〜677,376（全曲） |
| タイトル | [dungeon_title_loop.ogg](Audio/Music/dungeon_title_loop.ogg) | 0〜5,927,040（全曲） |
| 下層保管庫 | [lower_vault_loop.ogg](Audio/Music/lower_vault_loop.ogg) | 0〜6,010,565（全曲） |
| 歯車・回復薬の拾得 | [item_pickup_01.wav](Audio/SFX/item_pickup_01.wav) | 0.171秒 |
| 剣の空振り | [sword_swing_01.wav](Audio/SFX/sword_swing_01.wav) | 0.140秒 |
| 剣の命中 | [sword_hit_01.wav](Audio/SFX/sword_hit_01.wav) | 0.240秒 |
| プレイヤー被弾 | [player_hurt_01.wav](Audio/SFX/player_hurt_01.wav) | 0.264秒 |
| 石床の足音 | [footstep_stone_01.wav](Audio/SFX/footstep_stone_01.wav) | 0.369秒 |
| 木扉を開く | [door_wood_open_01.wav](Audio/SFX/door_wood_open_01.wav) | 0.670秒 |
| 木扉を閉じる | [door_wood_close_01.wav](Audio/SFX/door_wood_close_01.wav) | 0.863秒 |
| 購入 | [shop_purchase_01.wav](Audio/SFX/shop_purchase_01.wav) | 0.713秒 |
| 保管庫踏破 | [vault_clear_01.wav](Audio/SFX/vault_clear_01.wav) | 0.492秒 |

## 検証とゲームへの接続

- 今回の5モデルを含む17モデルを一時プロジェクトで取り込み、マテリアル・テクスチャまで解決した。2回の取り込み後に関連データ38ファイルが一致し、初回納品の26ファイルもバイト単位で一致した。Blenderで閉扉から全開まで1°刻みで枠との干渉がないことを確認した。
- CueEngineの音源インポーターとAssetCatalogで12音源を登録・再読込し、再取り込みでIDを維持した。WAVはデコード形式を確認し、Vorbisは各曲を最後までデコードしてループ折返し後のPCMを確認した。
- 現行ゲームの探索BGMと拾得SEは検証用のIDを参照している。ゲーム側の接続時は `dungeon_explore_loop.cuesound`（`b79adfcd-0bc2-4eea-803c-ccf27259f8a5`）と `item_pickup_01.cuesound`（`8c65bacb-481b-4774-858a-b61a757a0bdf`）を使用する。モデルのシーン配置、ゲーム内の音量・ループの試聴、床の目地の最終検収はゲーム側で行う。
- 人物のリグ・アニメーション、追加エフェクトは後工程。店主は参考画像まで。
