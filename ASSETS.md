# Dungeon 素材一覧

2026-12-09 制作。制作仕様は [ASSET_BRIEF.md](ASSET_BRIEF.md)、出典と利用条件は [制作記録](Licenses/provenance.md) を参照。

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

床の専用画像は [floor_stone_2m_base_color.png](Models/Environment/Dungeon/floor_stone_2m/floor_stone_2m_base_color.png)、その他11モデルは [共用の色見本テクスチャ](Textures/Shared/dungeon_items_base_color.png) を使用。どちらも64×64のRGB画像。元テクスチャは各 .blend にも同梱している。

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

## 取り込み結果と残る確認

- CueEditor と同じ現行ソースの `import_obj_model` をローカルでビルドし、一時プロジェクトの `Assets/Content/Shared` 配下から全12モデルを取り込んだ。AssetCatalog からメッシュ・マテリアル・テクスチャを解決し、再取り込みで12組の .cuemodel／.cuemat と2個の .cuemeta がバイト単位で一致した。納品物にはこの出力を含む。
- Blender で全OBJを再読み込みし、メッシュ・UV・テクスチャ・三角形数と寸法を確認。全 .blend は再オープンし、同梱した画像を確認した。
- ゲーム側で、床を2×2に並べて実際のカメラ距離・照明・フィルタで目地を確認する。直線壁・入口枠・蝶番原点の扉は指示書の床検収後に追加する。
- 人物3体は画像資料まで。主人公のデザインは採用済み。Tripo出力、Blenderでの人物調整、装備の手合わせ、リグ・クリップ・命中フレームは未納。音源は指示書に従いユーザー支給。
