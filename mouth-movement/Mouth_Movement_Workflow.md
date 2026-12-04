# AI人物の口の動き — 調査から生成・検品までの手順

2026-12-04 に Claude Code（デスクトップアプリ）で行った作業の記録。別の案件や別の人が同じことをできるように、**何を・どう行い・何と接続したか**をまとめている。

## 全体の流れ

```
① リサーチ（口の動きの資料を集める）
   └→ Mouth_Movement_References.md（資料一覧＋チェックリスト）
② プロンプトを作る（資料の知識を英語プロンプトに反映する）
③ 生成（Figma Weave のモデルを Claude から直接実行する）
④ 検品（ffmpeg でコマを切り出し、口の動きと音声のタイミングを確認する）
⑤ 直して再生成（安い Draft で確認してから高解像度にする）
```

## 接続したもの

| 接続先 | 何に使ったか | 必要なもの |
|---|---|---|
| **Claude Code の Workflow（複数エージェントの並列実行）** | ①のリサーチ。観点ごとに6体で並行して検索し、各リンクを別のエージェントがもう一度開いて照合し、最後に抜けを探した（計13体） | Claude Code。Ultracode または「use a workflow」と指示する |
| **WebSearch / WebFetch** | 各エージェントの検索とページ確認 | 標準で使える |
| **Claude 内蔵ブラウザ（Browser pane）** | help.weavy.ai は WebFetch や curl だと 403 になるため、Weave のヘルプページはブラウザで開いて読んだ | デスクトップアプリ |
| **Figma MCP（Figma プラグイン）の Weave ツール** | ③の生成。`weave_find_model` → `weave_upload_asset` → `weave_run_model` → `weave_get_model_run_output` の順に使う | Figma プラグインの接続、Weave ワークスペースのクレジット |
| **curl** | 画像を Weave にアップロード（`weave_upload_asset` が返す URL に POST する）、生成した動画のダウンロード | macOS 標準 |
| **ffmpeg / ffprobe** | ④の検品。コマの一覧画像、口元の切り出し、無音区間の検出 | `brew install ffmpeg` |

## ① リサーチ

Workflow に渡した観点は次の6つ。各観点で8〜15件の資料を集め、**実際に開いて確認したものだけ**を残した。

1. 解剖・音声学（口輪筋、FACS の口まわりの AU、口が音より先に動くタイミング、日本語と英語の違い）
2. アニメ／CG のリップシンク技法（口形の表：Meta 15種、Azure 22種、ARKit。日本の口パク）
3. AIリップシンクのモデル（Sync、OmniHuman、Kling Avatar、Pixverse、OSS 各種。商用利用できるか）
4. 動画生成モデルのプロンプト（Kling 3、Veo 3.1、Sora 2、Seedance のセリフの書き方、口を閉じたままにする書き方、破綻への対策）
5. 検品・評価（音ズレの許容値、評価指標、知覚の研究、ディープフェイク検出の手がかり）
6. 本物の口の動きを観察する素材（データセット、MRI、ストック素材。ライセンス）

パイプラインの構成：観点ごとに「調査 → 別エージェントが各リンクを開いて照合・修正」を流し、最後に「抜けを探すエージェント」が追加で資料を探す。結果は `Mouth_Movement_References.md` にまとめた。

## ② プロンプトの作り方（資料から反映したルール）

| ルール | 理由（出典は References に記載） |
|---|---|
| 人物には `[A: …]` のような固有のラベルを付け、代名詞は使わない | 誰の口と声かをモデルが割り当てやすくなる（Kling / fal のガイド） |
| セリフは `「」` で囲み、`in Japanese` と言語を書く。1文は20〜30文字以内 | 長いセリフほど口が崩れる（Veo / Seedance の検証記事） |
| 黙っている人には `mouths gently closed, lips stay still` と肯定形で書く | 無音のときに口が勝手に動くのを防ぐ |
| パ・バ・マ行は `lips press fully closed on "ppo"` のように唇を閉じる指示を書く | 唇が閉じないのは偽物に見える一番の原因 |
| 語尾の「ン」で口を閉じる指示を書く | 口が開いたまま止まる失敗を防ぐ |
| 話している間は `head stays still / heads steady` にする | Seedance では頭の動きとリップシンクがぶつかる |
| 話す人の手やスマホを口から離し、顔をカメラに向ける | 口が隠れると崩れやすい（Sync の公式ドキュメント） |
| 叫ぶ場面は言葉ではなく `wordless "Aaah!"` にする | 複雑な口の形を避ける |
| 音声は `Ambient noise:` / `Audio:` として別の段落に書く | Veo・Kling のガイドの書き方 |
| ネガティブ欄は使わず、避けたいことは本文に肯定形で書く | チームの運用方針 |
| ロゴを出したくないなら「football jersey」と書かず `plain solid blue cotton T-shirts` と書く | 「jersey」と書くと、実在の代表チームのユニフォームの意匠が出た（下の試行2） |

## ③ 生成（Claude から Weave のモデルを直接実行する）

1. **モデルを探す**：`weave_find_model("seedance 2.5")` を実行すると、候補が4つ返る（通常 / Flash / Reference / Flash Reference）。最初の1枚の画像から動かす場合も、テキストだけから作る場合も「Seedance 2.5」（image-to-video）を選ぶ。
2. **画像をアップロードする**（画像から作る場合のみ）：
   ```bash
   # weave_upload_asset が返す submitUrl と token を使う（token の有効期限は約10分）
   curl -sf -F "file=@/path/to/image.webp" -H "X-Weave-Upload-Token: <token>" "<submitUrl>"
   ```
   返ってきたアセットのオブジェクトを**まるごと** `image_url` に渡す（url だけを渡すと期限切れになる）。
3. **見積もりを取って実行する**：`weave_run_model` を `acknowledgedCost` なしで呼ぶと、見積もりだけが返る。費用をユーザーに確認してから、`acknowledgedCost: <金額>` を付けてもう一度呼ぶ。**実行するたびに確認が要る。**
4. **結果を取る**：`weave_get_model_run_output` で状況を確認する（8秒の動画で4〜5分かかった）。完了したら返ってくる URL を curl でダウンロードする（URL の有効期限は7日）。

### 使ったパラメータと費用（Seedance 2.5、8秒・音声あり）

| 設定 | クレジット |
|---|---|
| 画像から・16:9・720p | 224 |
| テキストから・9:16・480p の Draft | 104 |
| 9:16・1080p（見積もりのみ） | 544 |
| 9:16・4K（見積もりのみ） | 856 |

Draft（`draft: true`、480p）で作った動画は、14日以内なら `enhance_draft_asset_id` に出力の id を渡して 1080p / 4K にできる（料金は Draft を作った後に見積もる）。**Draft で動きと口を確認してから高解像度にするのが安い。**

## ④ 検品（ffmpeg）

```bash
# 長さ・fps・音声トラックを確認する
ffprobe -v error -show_entries stream=codec_type,duration,r_frame_rate -of compact in.mp4

# 0.5秒ごとのコマを一覧画像にする（全体の流れを見る）
ffmpeg -v error -y -i in.mp4 -vf "fps=2,tile=8x2" -frames:v 1 sheet.png

# セリフの区間だけ口元を切り出す（1秒あたり8コマ。crop=幅:高さ:x:y は人物の位置に合わせる）
ffmpeg -v error -y -ss 1.2 -t 2.2 -i in.mp4 -vf "fps=8,crop=260:190:200:110,tile=6x3" -frames:v 1 mouth.png

# 無音区間を出す（声がいつ出ているか。口が動いている区間と比べる）
ffmpeg -i in.mp4 -af silencedetect=n=-35dB:d=0.3 -f null - 2>&1 | grep silence_
```

作った画像を Claude に読ませ、`Mouth_Movement_References.md` のチェックリストで確認する（パ・バ・マ行で唇が閉じるか、無音のとき口が止まっているか、歯の形が安定しているか、口が隠れていないか、語尾の「ン」で口を閉じているか）。
**音声がセリフどおりに発音されているかは自動では確認できない**（whisper を入れていないため）。耳で確認する。

## 試行の結果

### 試行1：座っている2人の会話（画像から・16:9・720p・224クレジット）
- 男性「これ、いけるかな…」→ 女性「大丈夫、絶対いける」
- ✅ 女性は振り向いて笑顔で答え、話し終えたら口を閉じて止まった。声の区間（男性1.4〜3.2秒、女性4.15〜5.86秒）と口の動きが合っていた。読点の位置で間もできた。
- ❌ 男性はほとんど振り向かず、スマホを持った手で口元が隠れた → 対策：「最初にスマホを下ろして顔を向ける」と書き、話している間は頭を動かさない。

### 試行2：渋谷のパブリックビューイング（テキストから・9:16・480p の Draft・104クレジット）
- ✅ 0〜3秒で息をのみ、3.5秒でゴールに叫び、抱き合ってから正面を向く、という展開どおりに動いた。「ニッポン」の「ッポ」で唇が閉じた。
- ❌ 実在の代表チームのユニフォームに似た意匠（3本線、胸の紋章、背番号、背中の文字）が出た。冒頭が胸から上ではなく引きの絵になった。抱き合う場面が背中向きになった。最後が叫び顔のまま終わった。
- 対策：「無地の青いTシャツ」と書く。冒頭から `tight medium close-up, chest up` と指定する。抱き合う場面でもカメラの方を向かせる。コールは1回だけにして、「ン」で口を閉じて終える。

## 別の環境でやる場合

- **Weave の画面で手作業でやる場合**：Import ノード（画像）→ Seedance 2.5 ノード（Prompt と First Frame をつなぐ）。Draft のオン／オフ、解像度、Aspect Ratio、Generate Audio はノードの設定で変える。プロンプトのルールは②と同じ。
- **リップシンク専用のノードを使う場合**：Weave の Lip Sync ノードは Omnihuman V1.5（画像＋音声）、Sync 2 Pro（動画＋音声）、Pixverse Lipsync、Kling AI Avatar Pro（画像＋音声）。Sync 2 Pro に渡す元の動画は「自然に話している」動きで作っておく。
- **Claude Code でやる場合**：Figma プラグインを接続し、Weave にログインした状態で「Seedance 2.5 で〇〇を作って」と指示する。費用の確認は毎回出る。
- **商用で使う場合**：Wav2Lip・CelebV-HQ・LRS3・Seeing Speech は非商用限定。OmniHuman の商用条件は未確認。実在の人物に似せる場合は、法務省の解釈指針（References §7）を確認する。
