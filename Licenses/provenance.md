# 出典と利用条件

| 対象 | 制作元と加工 |
| --- | --- |
| 部屋と人物の参考画像4点 | OpenAI画像生成で新規作成。部屋の見本から主人公・敵の単体画像を制作し、主人公の画風をもとに店主を制作。 |
| 静的モデル・テクスチャ | DungeonAssets用に形状、配色、石目、色見本テクスチャを新規制作。Blender 5.3で整形・UV設定・OBJ書き出し。 |
| アイコン・石床の配置確認・納品プレビュー | 納品OBJをBlenderで再読み込みして描画。アイコンには透過を適用。プレビューは実モデルの描画結果を組版。 |
| エフェクト | 本作向けに円弧と多角形で描画した透過PNG。 |
| CueEngine取り込みデータ | 本作のOBJ・MTL・PNGからCueEngineのインポーターで作成。 |

上記の画像・モデルの制作元はこのプロジェクト。市販モデル・ストック画像・外部ゲームのデータを取り込んだ素材はない。画風の方向付けは制作指示書に基づく。[制作指示書](../ASSET_BRIEF.md)

画像生成の出力には、制作に使用したOpenAIサービスの契約条件が適用される。本作向けに制作した画像・モデルの第三者向け再配布ライセンスはリポジトリ所有者が未指定。[OpenAI 利用規約](https://openai.com/policies/terms-of-use/) ・ [法人向け利用条件](https://openai.com/policies/business-terms/)

主人公・番兵は参考画像の配色と衣装をもとにBlenderで個別に造形した。壁、枠、扉も本作用に制作した。保管庫のプレビューは納品OBJと既存の装備を配置してBlenderで描画した。

## 配布音源

以下は全て個別配布ページでCC0 1.0を確認した音源。無償取得、音源単体での再配布、ゲームへの同梱、変換・音量調整・ループ編集が可能。作者表記は任意。Cleyton Kauffman の任意表記は「Music by Cleyton Kauffman」。[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) · [Cleyton Kauffman](https://soundcloud.com/cleytonkauffman)

| 納品用途 | 作者・個別配布ページ | 配布ファイル・編集元 | 加工内容 |
| --- | --- | --- | --- |
| 探索・両保管庫共用（dungeon_explore_loop） | Ruhinre · [Whispers in the Fog](https://opengameart.org/content/whispers-in-the-fog) | `whispers_in_the_fog.ogg` · [原音](../Authoring/Audio/Music/dungeon_explore_loop_source.ogg) | 曲の両端8 msを減衰。Vorbis再エンコード |
| タイトル（dungeon_title_loop） | Cleyton Kauffman · [Exploration Theme](https://opengameart.org/content/exploration-theme) | `exploration_theme.zip 内 Exploration Theme.ogg / .flac` · [原音](../Authoring/Audio/Music/dungeon_title_loop_source.flac) | 配布OGGをそのまま改名。編集元は同梱FLAC |
| 下層保管庫（lower_vault_loop） | congusbongus · [Ancient caverns (horror ambient loop)](https://opengameart.org/content/ancient-caverns-horror-ambient-loop) | `caverns_0.ogg` · [原音](../Authoring/Audio/Music/lower_vault_loop_source.ogg) | 曲の両端8 msを減衰、−7 dB。Vorbis再エンコード |
| 歯車・回復薬の拾得（item_pickup_01） | Bobjt · [Gem collect SFX](https://opengameart.org/content/gem-collect-sfx) | `gem-gather-stereo.wav` · [原音](../Authoring/Audio/SFX/item_pickup_01_source.wav) | 残響なしのステレオ版をモノラル化、無音を整理、PCM16、ピーク−6 dBFS |
| 剣の空振り（sword_swing_01） | artisticdude · [RPG Sound Pack](https://opengameart.org/content/rpg-sound-pack) | `rpg_sound_pack.zip → RPG Sound Pack/battle/swing.wav` · [原音](../Authoring/Audio/SFX/sword_swing_01_source.wav) | 共通SE加工。ピーク -6 dBFS |
| 剣の命中（sword_hit_01） | Kenney · [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | `RPGsounds_Kenney.zip → OGG/chop.ogg` · [原音](../Authoring/Audio/SFX/sword_hit_01_source.ogg) | 共通SE加工。ピーク -4 dBFS |
| プレイヤー被弾（player_hurt_01） | EZduzziteh · [Hurt Sound Effects](https://opengameart.org/content/hurt-sound-effects) | `hurt_01.mp3（配信名 hurt_01_0.mp3）` · [原音](../Authoring/Audio/SFX/player_hurt_01_source.mp3) | 共通SE加工。ピーク -5 dBFS |
| 石床の足音（footstep_stone_01） | Fantozzi（録音）・qubodup（切り分け） · [Fantozzi’s Footsteps (Grass/Sand & Stone)](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone) | `Fantozzi-footsteps.7z → Fantozzi-footsteps/flac/Fantozzi-StoneL1.flac` · [原音](../Authoring/Audio/SFX/footstep_stone_01_source.flac) | 共通SE加工。ピーク -11 dBFS |
| 木扉を開く（door_wood_open_01） | qubodup · [Door Open, Door Close Set](https://opengameart.org/content/door-open-door-close-set) | `qubodup-DoorSet.7z → qubodup-DoorSet/flac/qubodup-DoorOpen01.flac` · [原音](../Authoring/Audio/SFX/door_wood_open_01_source.flac) | 共通SE加工。ピーク -8 dBFS |
| 木扉を閉じる（door_wood_close_01） | qubodup · [Door Open, Door Close Set](https://opengameart.org/content/door-open-door-close-set) | `qubodup-DoorSet.7z → qubodup-DoorSet/flac/qubodup-DoorClose01.flac` · [原音](../Authoring/Audio/SFX/door_wood_close_01_source.flac) | 共通SE加工。ピーク -8 dBFS |
| 購入（shop_purchase_01） | Kenney · [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects) | `RPGsounds_Kenney.zip → OGG/handleCoins.ogg` · [原音](../Authoring/Audio/SFX/shop_purchase_01_source.ogg) | 共通SE加工。ピーク -7 dBFS |
| 保管庫踏破（vault_clear_01） | Kenney · [85 Short music jingles](https://opengameart.org/content/85-short-music-jingles) | `jingleSounds_Kenney.zip → OGG/jingles_PIZZA/jingles_PIZZA00.ogg` · [原音](../Authoring/Audio/SFX/vault_clear_01_source.ogg) | 共通SE加工。ピーク -6 dBFS |

SEには立ち上がり・終端の余白調整、短いフェード、モノラル化、44.1 kHz・16-bit PCMへの書き出しを施した。扉音は素材集の開閉音を木扉に割り当てたもの。音源インポーターが生成した .cuesound は再生用のメタデータ。
