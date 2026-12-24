---
name: illustrious-prompt
description: Illustrious XL（イラストリアス、IL_、WAI-ILLUSTRIOUS / illustrij / Raehoshi illust XL）の Danbooru タグ主体のプロンプト生成。/illustrious-prompt
---

$ARGUMENTS

## 確認

引数・会話で足りないことだけを1問ずつ聞く。

1. 人数・構成。4人以上ならプロンプトだけでの描き分けは難しいとここで伝え、Regional Prompter / Forge Couple や生成後の inpaint を案内する。
2. **1人ずつ**、キャラ名・作品名、髪型・髪色・目、服装と小物（任意）、動作・表情。既存名は先に下記の検索で確認する。複数人で髪色や服装が似ていたら、混線しやすいことを伝えて判断を仰ぐ。
3. 場所・行為、引き/寄り・カメラ角度。
4. 好みの絵師や年代（任意）。
5. **レーティングは必ず本人に確認。既定なし。** ポジティブ側だけに置き、対のタグはネガティブに入れない。
6. 背景・光源（任意）。
7. 比率（省略時は1:1）。

確認後、`prompt.yaml` と `sdctl` コマンドを両方出す。

| タグ | 用途 |
|---|---|
| `safe` | 全年齢向け |
| `sensitive` | 軽い色気・肌見せ・水着 |
| `nsfw` | 成人向け方向 |
| `explicit` | 強い成人向け方向 |
| （指定なし） | レーティングタグを入れない。モデルの既定挙動に任せる |

`general` / `questionable` より表の4語が通りやすい。幼く見えるのを避けるには `mature female` / `adult` と下の状況別ネガティブを併用する（完全ではない）。

## 検索と既存キャラ

既存キャラ名と確信のないタグだけ、組み立て前にこのスキルのディレクトリで検索する（英語・日本語）。

```bash
python scripts/tag_search.py "初音ミク" --limit 3
```

JSON 配列の `tag` はスペース区切り（`--underscore` でアンダースコア）、括弧はエスケープ済み。
共有の tags.json がなければ `anima-prompt` のディレクトリで `python scripts/build_data.py` を実行する。

- 学習量の目安は `post_count`。一般に数百件未満は弱いが、キャラは100以上なら名前だけで出やすい。100未満なら外見で補強すると伝える。数件なら LoRA が必要。
- 名前タグを優先し、本来の髪色・目の色は重ねない。意図的に変える特徴や衣装は明記する。
- キャラ・作品・タグ・絵師の知識は v0.1 で2023年末、v1.0 以降で2024年6月まで。

## prompt.yaml

| Illustrious XL v0.1 / v1.0 / v1.1 / v2.0 と派生 | 書き方 |
|---|---|
| 主体 | Danbooru タグ。`score_*` は使わない |
| 重み | 強調は1.05〜1.3。1.5超は色が焼けて崩れる |
| アーティスト | `@` を付けない |

強く効かせたいキャラ名や決め手は前方へ。次の順にカンマでつなぎ、空行や空の項目・余分なカンマは残さない。改行は YAML の `|` で保つ。

```yaml
prompt: |
  masterpiece, best quality, amazing quality, <aesthetic>, <year>, <rating>,
  <artist>,
  <人数>, <character name \(series\)>,
  <外見・服装>, <表情>, <ポーズ・動作>,
  <構図・カメラ>, <背景・環境>, <光・効果>, <解像度タグ>
negative_prompt: "<negative>"
```

- 小文字で、単語間はスペース推奨。アンダースコアでもよいが混在させない。人物は woman / man でなく人数タグを使う。
- タグ内の括弧は重みと解釈されないよう必ず `\(` `\)` にする。自然文は v1.1 以降でも半分ほどしか効かない。タグにない内容を短い句（`glowing eyes under hair` など）で補うだけにする。
- 強調はまず前へ移し、足りなければ `(blue eyes:1.2)`、弱めるなら `(background:0.8)`。`(bad)` は1.1倍、`[abstract]` は0.9倍。

### 先頭のタグ

品質は上位3つが既定。強い順に `masterpiece, best quality, amazing quality, good quality, normal quality, bad quality, worst quality`。

| タグ | スコア帯 |
|---|---|
| `very aesthetic` | 0.71 超 |
| `aesthetic` | 0.45〜0.71 |
| `displeasing` | 0.27〜0.45 |
| `very displeasing` | 0.27 以下 |

aesthetic は既定で省き、荒れるときだけ `very aesthetic` を足す（構図は無難になりやすい）。

| タグ | 年代 |
|---|---|
| `newest` | 2021〜2024 |
| `recent` | 2018〜2020 |
| `mid` | 2015〜2017 |
| `early` | 2011〜2014 |
| `oldest` | 2005〜2010 |

年代は既定で `newest`。レトロを狙って `early` / `oldest` を入れたら、標準ネガティブから **`oldest, early` の両方を外す**。

絵師は指定時だけ Danbooru 名をそのまま使う（`by` も不要）。強く出すならヘッダ直後、弱くするなら末尾か `(artist name:0.8)`。
投稿約20件以下なら LoRA が必要。混ぜると不安定なので2名までにし、重みで比率を調整する。

| 人数 | タグ |
|---|---|
| 1人（solo 必須） | `1girl, solo` / `1boy, solo` |
| 2人 | `2girls` / `2boys` / `1girl, 1boy` |
| 3人以上 | `<N>girls` / `<N>boys`（混合なら多い方から並べる。例: `2girls, 1boy`） |

### 外見から末尾まで

外見は上から下へ。

```
skin/ears/horns/halo/wings,
hair color, hair length, hair style,
eyes, pupils, eyelashes, eyebrows,
expression,
neckwear,
upper clothes,
lower clothes,
legwear,
shoes,
accessories/tail/wings
```

カメラは `shot size, camera position, camera angle, focus, composition`。強い構図タグ（close-up / upside-down / cowboy shot など）は重ねない。
- 迷ったら `portrait` / `upper body` / `full body` のいずれか**1つだけ**使う
- 角度は `from above` / `from below` / `from side` から1つ
- ダイナミックにしたいとき: `dynamic angle, dutch angle, foreshortening, depth of field`

背景には場所・時間・天候・小物（`beach, ocean, palm tree, sunset, orange sky, cloud, wet sand`）、後半に光と効果（`backlighting, rim light, lens flare, depth of field, bokeh, volumetric lighting, cinematic lighting`）。末尾の `absurdres` / `highres` は任意。
写実は `photorealistic` を足しても効果が薄いので realistic 系マージモデルを勧める。文字は短い単語まで。

### 1人（例は safe を選択済み）

```yaml
prompt: |
  masterpiece, best quality, amazing quality, newest, safe,
  1girl, solo, hatsune miku \(vocaloid\),
  white shirt, black pleated skirt, cardigan,
  smile, looking at viewer, sitting, holding book,
  upper body, from side, depth of field,
  indoors, classroom, window, afternoon sunlight,
  absurdres
negative_prompt: "lowres, (bad), text, error, fewer, extra, missing, worst quality, jpeg artifacts, low quality, watermark, unfinished, displeasing, oldest, early, chromatic aberration, signature, extra digits, artistic error, username, scan, [abstract]"
```

### 複数人

髪・服の色を対照的にし、各人の記述量を揃える。下の「複数キャラの色移り」のネガティブを足す。
**出力には必ず混線・二重生成の注意と対処を添える。** 各ブロックを `1girl, solo,` で始める、背景の重みを下げる、領域指定や inpaint を使うなど。

**2〜3人の既定: BREAK**（A1111 / Forge）

```
masterpiece, best quality, amazing quality, newest, safe,
2girls, sitting on a bench, park, daytime,
BREAK
1girl, blonde hair, twintails, blue eyes, white dress, smile, sitting,
BREAK
1girl, black hair, short hair, red eyes, black hoodie, expressionless, sitting,
absurdres
```

- 共通は総人数と場所・行為・構図だけ。外見は各人のブロックの先頭の `1girl` / `1boy` の直後に書く。
- `BREAK` は CLIP の75トークンのチャンクを埋めて次を始め、干渉を減らす。チャンクをまたぐと関連が弱まるので1人1チャンクに収める。位置は指定できない。左右を固定するなら領域指定拡張を使う。

**1チャンクに収める場合: エスケープ括弧**

```
2girls, 1girl \(blonde hair, blue eyes, white dress\), 1girl \(black hair, red eyes, black hoodie\), park, daytime
```

- 主体タグと `\(` の間に**カンマを入れない**
- 完全一致率は 2〜3割程度。**要素を増やすほど崩れる**ので各キャラ3〜4タグまで
- 同性2人のときはキャラ名を主体タグ代わりに使える（`hatsune miku \(...\), kagamine rin \(...\)`）

## ネガティブ

短すぎると品質が出ない。既定は1人の例。軽くしたいときは短縮版を使う。

```
lowres, bad quality, worst quality, jpeg artifacts, signature, watermark, username, text, bad hands, extra digits
```

| 状況 | 追加するタグ |
|---|---|
| 手足が崩れる | `bad hands, bad anatomy, extra digits, fewer digits, missing fingers, anatomical nonsense` |
| 複数キャラの色移り | `feature bleeding, mixed hair colors, swapped outfits, duplicate, clone, twins` |
| コマ割り・複数カットが出る | `multiple views, comic, 2koma, 4koma, panel layout` |
| 白黒・線画になる | `monochrome, greyscale, sketch, lineart` |
| 検閲・ロゴが乗る | `censored, mosaic censoring, bar censor, patreon logo, artist name` |
| 意図せず幼く見える | `loli, shota, child, aged down` |

出力前に、括弧のエスケープ・単語区切りの統一、score と @ の混入、重みが1.3以内か、総人数と各人のタグ、年代の打ち消しがないかを確認する。

## 解像度

| アスペクト比 | width × height |
|---|---|
| 1:1 | 1024 × 1024 |
| 3:4 | 896 × 1152 |
| 4:3 | 1152 × 896 |
| 2:3 | 832 × 1216 |
| 3:2 | 1216 × 832 |
| 9:16 | 768 × 1344 |
| 16:9 | 1344 × 768 |

幅・高さは64の倍数、既定は約1MP。派生は1536級で人物が二重になりやすい。1536級（1536×1536 / 1248×1824 / 1824×1248）は本家 v1.0 以降向け。
派生は1MPから Hires. fix で上げる（`--hires-fix --hr-scale 1.5 --hr-upscaler "Latent (nearest)" --hr-denoise 0.35`。詳細は `sd-generate`）。

## sdctl

| パラメータ | 推奨 |
|---|---|
| steps | 20〜28（複雑な構図は 40 まで） |
| CFG scale | 4.5〜7（**5〜5.5 が中心。7.5 超は色が焼ける**） |
| scheduler | `karras` |
| Clip skip | **2 必須** |

VAE / text encoder は付けない。Clip skip 2 は専用フラグがないので `params.yaml` で指定する。
Anima から切り替えるときは黒画像を防ぐため追加モジュールを必ず空にする。

```yaml
override_settings:
  sd_model_checkpoint: "IL_<model_name>"
  forge_additional_modules: []
  CLIP_stop_at_last_layers: 2
```

```bash
sdctl txt2img --params params.yaml --prompt prompt.yaml \
  --model IL_<model_name> \
  --width <w> --height <h> \
  --steps 28 \
  --cfg-scale 5.5 \
  --sampler "Euler a" \
  --scheduler "karras" \
  -o <output>.png
```

| サンプラー | 特性 |
|---|---|
| `Euler a` | 既定。Illustrious 系で最も安定。線が柔らかい |
| `DPM++ 2M` | 線がシャープ。ディテール寄り |
| `DPM++ 2M SDE` | 変化に富むがブレやすい。バリエーション探索向け |
