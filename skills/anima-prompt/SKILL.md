---
name: anima-prompt
description: Anima（circlestone-labs/Anima）のプロンプト生成。/anima-prompt
---

$ARGUMENTS

## 確認

引数と会話から足りないことだけを1問ずつ聞く。

1. 人数。上限はないが、2人は安定、3人は4人に増えやすく、4人以上はさらに崩れやすいと伝える。
2. **1人ずつ**、位置（複数人のみ）、名前・作品名（不明なら外見のみ）、髪型・髪色・目・体型、服装と小物（任意）、動作・表情。
3. 全員がどこで何をするか、構図。
4. 好みの画師・画風（任意）。
5. 背景・光源（任意）。
6. **安全タグは必ず本人に選んでもらう。既定なし。** ポジティブだけに入れ、対のタグをネガティブに足さない。
7. 比率（省略時は1:1）。

確認後、`prompt.yaml` と `sdctl` コマンドを両方出す。

| タグ | 用途 |
|---|---|
| `safe` | 全年齢向け |
| `sensitive` | 軽い色気・肌見せ |
| `nsfw` | 成人向け方向 |
| `explicit` | 強い成人向け方向 |
| （指定なし） | 安全タグを入れない。モデルの既定挙動に任せる |

## タグ

実在する Danbooru タグを使い、Gelbooru と違えば後者を優先。確信のないものだけ組み立て前に検索する。
このスキルのディレクトリで `python scripts/tag_search.py "青い目" --limit 5`（英語も可）。JSON 配列の `tag` を使う。

- 小文字・単語間はスペース、タグ間はカンマ。`score_*` だけアンダースコア。作品名は `hatsune miku (vocaloid)`。効かない `BREAK` は使わない。
- 強調は1.5〜2.0（`(chibi:2)`）。SDXL 並みの1.2では弱い。
- 画師は指定時だけ `@wlop` のように必ず `@` を付ける。2名以上は不安定なので1名を推奨。おすすめを聞かれたときだけ候補を挙げる（例外的に `@fkey, @jima` は比較的安定）。画師で画風が決まるなら style タグを重ねない。

先頭は次の順。

```
masterpiece, best quality, score_7, highres, newest, year 2025, <safety_tag>
```

ポジティブのスコアは Base なら `score_7` のみ。Aesthetic / Turbo なら省き、品質と指定された画師で調整する。
`score_9` / `score_8` は品質低下や NSFW 寄りになるため積まない。

人間評価系の品質タグ（強→弱）: `masterpiece`, `best quality`, `good quality`, `normal quality`, `low quality`, `worst quality`

| 人数 | タグ |
|---|---|
| 1人 | `1girl` / `1boy` |
| 2人 | `2girls` / `2boys` / `1girl, 1boy` |
| 3人以上 | `<N>people` に性別内訳を続ける（例: `3people, 2girls, 1boy`） |

性別内訳は同性のみなら1タグ（`3girls`）、混合なら多い方から並べる（`2girls, 1boy`）。

## prompt.yaml

改行を保つ `|` を使う。空行を入れず、指定のない任意項目はカンマごと省く。
全体シーン文は「誰が・どこで・何をするか」と空気感までを1文で書き、外見は入れない。
自然文では代名詞（he / she / it）を使わず、`the girl on the left`、`the plate` のように名詞で指す。

### 2人以上

```yaml
prompt: |
  <品質・年代・安全>, <人数>, <全員の名前>, <@artist>, <style>, <scene tags>, <camera, composition>, <environment, lighting>.
  <全体シーン文> <位置語>, <名前>, <外見>, <服装>, <動作>. <次の人物の文> <持ち物の再掲>
negative_prompt: "<negative>"
```

- 1行目はタグだけでピリオドで閉じる。人物は名前（作品名つき、LoRA トリガーなど）だけで外見を混ぜない。
- 2行目の全体シーン文に続け、人物ごとに上の順で1文。名前の直後に外見を書く。名前なしなら位置語に `a girl with ...` などを続ける。髪や服の色は対照的にし、小物も本人の文に書く。
- 1段落でも文ごとの改行でもよい。属性の混線やコマ割りを招くので、見出し・コロン・インデント・人物別タグ列で区切らない。

| 構図 | 位置語 |
|---|---|
| 2人 | `On the left,` / `On the right,` |
| 3人 | `On the left,` / `In the center,` / `On the right,` |
| 4人以上 | `On the far left,` / `Second from the left,` / `Second from the right,` / `On the far right,` |
| 上下 | `On top,` / `At the bottom,` |
| 奥行き | `In the foreground,` / `In the background,` |

動作やカメラを優先しても各文の先頭に位置語を付ける。特に3人や持ち物を再掲するときは残す。
相手は位置で指す。関係は全体シーン文と各人の動作に書き、別の文で繰り返さない。
外見で呼び直すと（`the girl with glasses` など）別人が増えやすい。

別々の持ち物があれば、最後に所有を1文で再掲してもよい。入れ替わりを防ぐため名前でなく同じ位置で指す。
例（Base、安全は「指定なし」）:

```yaml
prompt: |
  masterpiece, best quality, score_7, highres, newest, year 2025, 2girls, reading, upper body, indoors, library, warm lighting.
  Two girls are reading together in a quiet library.
  On the left, a girl with short black hair and glasses, wearing a red jacket, shows a notebook to the girl on the right.
  On the right, a girl with long blonde hair, wearing a white blouse, holds a book and looks at the notebook.
  The notebook belongs to the girl on the left, and the book to the girl on the right.
negative_prompt: "worst quality, low quality, score_1, score_2, score_3, artist name, blurry, jpeg artifacts, chromatic aberration, duplicate, twins, clone"
```

**位置語を外すのは、相互作用のない2人が左右の別コマになったときだけ。** 左に置きたい人から書く。
位置語なしでは左右はモデル任せで、相互作用があると逆になりやすい。相手を指すなら名前を使う。

### 1人

位置語は使わない。全体シーン文の直後に、人物の自然文1文と Danbooru タグ列をインデントして置く。

```yaml
prompt: |
  masterpiece, best quality, score_7, highres, newest, year 2025,
  1girl,
  A girl is standing in a sunlit classroom after school.
      a calm girl with long black hair in a sailor uniform looks out of the window.
      1girl, long hair, black hair, serafuku, looking to the side,
  upper body, from side,
  indoors, classroom, window, afternoon sunlight, depth of field
negative_prompt: "worst quality, low quality, score_1, score_2, score_3, artist name, blurry, jpeg artifacts, chromatic aberration"
```

## 描写

外見・服装は自然文でもタグでも上から下へ。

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

自然文にはタグにない色（ash blonde）や素材・構造も使える（white flowy maxi dress with layered chiffon skirt, delicate lace trim）。

- 左右の手の役割を分ける: `left hand holding a plate, right hand making a v sign beside the face, both hands clearly visible`。
- 手が崩れたらポジティブにも `fingers, fingernails, both hands clearly visible`。指の少ないキャラは本数を明示（例: `exactly four fingers on each hand, four digits on each hand, thumb and three fingers, no fifth finger`）。
- カメラは `shot size, camera position, camera angle, lens, focus, composition`。動きを出すには `dynamic diagonal composition, extreme dutch angle, dramatic perspective, strong foreshortening, foreground blur, layered depth`。
- 背景は場所・時間・天候・小物・奥行きまで（`beach, beach waves, orange sky, sparkling sea surface, wet sand, palm trees, sunset haze`）。光と効果は後半にまとめる（`backlighting, rim light, lens flare, depth of field, bokeh, volumetric lighting`）。

肩車・俯瞰・極端な煽り・ハイタッチなども自然文で試せる。ただし3人の縦積みは段数や順序・手が崩れ、前景と遠景の極端なサイズ差は遠くの人が大きくなったり増えたりする。
難しさを伝え、seed を多めに試すか、構図変更・領域指定・ポーズ参照（ControlNet など）を提案する。
写実は不可、文字は単語〜短い句まで。意図しない内容を防ぐため描写を十分に入れる。

## ネガティブ

基本は1人の例。複数人は最初から下表の複数キャラ用タグを足す。

**拡張**（崩れたときだけ追加）:

```
early, old, cartoon, graphic, painting, crayon, graphite, abstract, glitch, deformed, mutated, ugly, disfigured, long body, bad anatomy, bad hands, missing fingers, extra fingers, extra digits, fewer digits, cropped, very displeasing, lowres, censor
```

| 状況 | 追加するタグ |
|---|---|
| 複数キャラ | `duplicate, twins, clone`（3人の構図で 4 人に増える失敗は、これを入れても残る） |
| 手足が崩れる | 上記「拡張」の指・手系を全部 |
| 意図せず獣化する | `anthro, furry, animal ears` ※獣耳キャラを描く場合は除く |

## 解像度と sdctl

| アスペクト比 | width | height |
|---|---|---|
| 1:1 | 1024 | 1024 |
| 9:16 | 768 | 1344 |
| 16:9 | 1344 | 768 |
| 3:4 | 768 | 1024 |
| 4:3 | 1024 | 768 |
| 2:3 | 768 | 1152 |
| 3:2 | 1152 | 768 |

幅・高さは16の倍数。512²〜1536²相当の範囲で約1MPを狙い、顔や手が崩れないよう人物を十分大きく写す。21:9〜9:21の極端な比率は不安定。

```bash
sdctl txt2img --prompt prompt.yaml \
  --width <w> --height <h> \
  --steps 30 \
  --cfg-scale 4.5 \
  --sampler "ER SDE" \
  --scheduler "simple"
```

`params.yaml` がある場合は `--params params.yaml` を追加するよう案内する。

steps 30〜50、CFG 4〜5。`--sampler` は `sdctl samplers list` の表示名と完全一致させる。

| サンプラー | 特性 |
|---|---|
| `ER SDE` | 既定。ニュートラルな画風・フラットな塗り・シャープな線 |
| `Euler a` | 硬い・単調なときに。線が柔らかい。CFG を高めにしても破綻しにくい |
| DPM++ 2M SDE 系（`dpmpp_2m_sde_gpu` に対応する表示名を一覧で確認） | 変化に富むが不安定。バリエーション探索向け |
| `Euler` | Turbo 版 / Aesthetic 版に向く |
