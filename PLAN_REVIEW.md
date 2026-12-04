# AutoFrame プラン レビュー（添削）

> 調査基準日: 2026-12-04。Figma Weave と各動画モデルの仕様は変更が多いため、着手前に再確認してください。
> 表記: 「確認済み」は一次情報源（公式ドキュメント・ベンダー公式ブログ・公式リポジトリ）で確認できた事実（原則として URL 付き）、「未確認」は確認できなかった事項、「推定」はレビュアーの推論です。「実績」はこのリポジトリの試行記録で確認できた事実です。
> 前提資料: このリポジトリの [figma-weave-features.md](figma-weave-features.md)（Weave のノード・モデル仕様、2026-10-30 調査）と [mouth-movement/Mouth_Movement_Workflow.md](mouth-movement/Mouth_Movement_Workflow.md)（2026-12-04 の生成試行）を前提に、内容を突き合わせています。

## 総評

構成の骨格は妥当です。コーディネーター、型Skill、英語プロンプトと日本語説明の分離、独立したチェッカーという組み合わせはそのまま使えます。ただし、このままでは動きません。

- **最終ステップ「Figmaプラグイン経由でWeaveにノードを作成する」は、文書化されたインターフェースでは実装できません。**
- **チェックは生成前のプロンプトしか見ていません。** NG 5項目はどれも、確定できるのは生成後の映像だけです。
- **クレジットを使う前の人の承認がありません。** 修正版で使う Figma MCP 経由の実行では、コスト確認の手順がもともと文書化されています。

動かすための必須修正は次の4点です。

1. 出力を「Claude Code から Figma MCP の `weave_run_model` でモデルを直接実行する」形に置き換え、Figma 用のプラグインは作らない（Seedance 2.5 で実績あり）。設定を固定したいときだけ、Weave の Tool 化（公開ツール＋`weave_run_tool`）を使う。
2. ワーカー A と B を1つのコンテキストにまとめる。
3. チェックを「生成前のリスク検査」と「生成後の映像レビュー」の2段に分ける。
4. 承認ゲートと「貼り付けパック」（API が使えなくても動く出力）を加える。

品質のための追加は、段階的に導入します。lint とチェッカー subagent、JSON Schema による入出力の検証、Tier 0〜2 の段階的な出力経路、ng-catalogue と runs.jsonl による記録、評価セットがこれに当たります。

なお、口まわりのルールと検品手順は [mouth-movement/](mouth-movement/) にすでにあります。AutoFrame ではこれを複製せず、型Skill と ng-catalogue から参照します。

## 元プラン

```
入力（画像 or テキスト指示）
   ↓
コーディネーター（Claude Code）
   ├─ ワーカーA：画像解析   … 人物・向き・遮るもの・持ち物・光を読み取る
   ├─ ワーカーB：プロンプト作成 … 型Skillに沿って英語プロンプト＋日本語説明を作る
   └─ ワーカーC：チェック   … NG例と照らして検査（正面を向く・口・手・物の固定・速度）
   ↓
Weave出力（Figmaプラグイン経由）… ノード作成・プロンプト設定・生成実行
```

## 良い点

- **型Skill にテンプレートを置く判断は正しい。** Skill は使うときだけ読み込まれる（progressive disclosure）ので、エージェントを変えずにテンプレートだけ更新できます。サブエージェントには `skills:` でプリロードもできます（確認済み: https://code.claude.com/docs/en/skills ）。
- **英語プロンプトと日本語説明を分けている。** Veo 3.1 は公式にはプロンプト言語を English としています（Veo 3.1 Lite は「English (Preview)」）（確認済み: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-1-generate ）。他のモデルでも、日本語の公式サポートは見つかりませんでした。Wan と Kling は中国語と英語を挙げており、それ以外のモデルは言語に言及していません（調査範囲では未確認）。
- **NG 5項目は、文献や実務記事で報告されている典型的な失敗と一致している。** チェックの対象が具体的に決まっています。
- **チェッカーが作成者と別になっている。** 「エージェントは自分の成果物を甘く採点する」という知見に沿った evaluator（検証役）の構成です（確認済み: https://www.anthropic.com/engineering/harness-design-long-running-apps ）。
- **コーディネーターに Claude Code を選んだのは現実的。** 公式の Figma MCP サーバーに Weave の実行・アップロード・出力取得のツールがそろっています。実際に `weave_find_model` → `weave_upload_asset` → `weave_run_model` → `weave_get_model_run_output` の順で、Seedance 2.5 の生成まで通っています（実績: mouth-movement ③）。

## 指摘事項

### Critical

#### C-1. 「Weave出力（Figmaプラグイン経由）… ノード作成」は実装できない

- **問題**: プラグイン経由で Weave にノードを作る手段は、公式リファレンスに文書化されていません。MCP 経由のグラフ編集は公式スキルに記述があります。ただし、そのツールは公式リファレンスに載っておらず、提供状況は未確認です（m-2 参照）。このステップは、実装段階で止まる可能性が高いと考えます。
- **根拠**
  - Plugin manifest の `editorType` に指定できるのは `figma` / `figjam` / `dev` / `slides` / `buzz` だけで、Weave はありません（確認済み: https://developers.figma.com/docs/plugins/manifest ）。このことから「プラグインは Weave 内では動かない」と判断しています（推定）。
  - MCP の `use_figma` が対象とするのは Design / FigJam / Slides で、Weave は含まれません（確認済み: https://developers.figma.com/docs/figma-mcp-server/write-to-canvas ）。
  - Weave REST API には、ワークフローやノードを作成・編集するエンドポイントがありません。プロンプトを変えるには、公開済みツールがすでに公開している入力に値を渡すしかありません（確認済み: https://developers.figma.com/docs/weave-api/endpoints/ 。概要は https://developers.figma.com/docs/weave-api/ ）。
  - Weave のヘルプセンターも、MCP でできるのはツールの実行とシステムモデルの直接実行までで、「ワークフローの作成・編集はまだできない」としています（figma-weave-features.md「連携（Figma・MCP・API）」）。
- **修正案**: このステップを「Figma MCP でモデルを直接実行する」に書き換えます。
  - **主経路は `weave_run_model`** です。Seedance 2.5 で生成まで通った実績があり（mouth-movement ③）、事前にノードを作る必要がありません。パラメータ（Draft・解像度・アスペクト比・Generate Audio・First Frame）は実行のたびに渡します。
  - システムプロンプトや前後処理を固定したい場合だけ、Weave で作ったワークフローを Tool 化します（「Tool化でシステムプロンプトをロック」: figma-weave-features.md）。そのときは `weave_run_tool` を使います。ツールは MCP では `recipeId` / `version`、REST では tool id / `tool_version` で指定します。
  - ノードの作成は AutoFrame の役割から外します。Weave キャンバス上のノードは、必要な場合に人が作ります。

#### C-2. チェックがプロンプトしか見ておらず、生成された映像を検査する経路がない

- **問題**: 正面を向く・口・手・物の固定・速度の5項目は、どれも映像でしか確定できません。プロンプトだけを見る C が「合格」を出しても、映像では失敗していることがあり得ます。フローは「Weave出力」で終わっていて、結果が戻ってくる矢印もありません。
- **根拠**: レビュアーが事前に行った動画生成の調査（各社ドキュメントと実務記事の整理）では、「5項目とも確定は映像のみ。プロンプト検査で捕まえられるのはリスク要因まで」と結論づけました。5項目はいずれも、時間方向の変化か生成結果の細部として現れます。そのため、プロンプトや開始フレームから分かるのは、失敗を招きやすい要因までです。これは整理の結果であり、ベンダーが項目ごとに明言しているわけではありません。主な参照先は https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide と https://academy.runwayml.com/prompt-guide です。
- **修正案**
  - C を2つに分けます。
    - **C1 事前リスク検査**: プロンプトと、開始・終了フレームを検査します。結果の表記は「リスク」とし、「OK」とは書きません（check.json では `no_risk_found`）。
    - **C2 事後レビュー**: 出力を取得し、フレームを抽出して、NG項目ごとに判定します。
  - v1 の最終判定は人によるタグ付けとし、C2 の自動判定は振り分け（トリアージ）用にとどめます。ただし、自動判定の結果は `review.json` の `auto_tags` に記録します。
  - Claude の Read ツールが画像として読めるのは PNG/JPEG/GIF/WebP です（確認済み: https://code.claude.com/docs/en/tools-reference ）。動画は読めないので、ffmpeg でコマを画像にしてから読ませます。手順は mouth-movement ④ にすでにあります（0.5秒ごとのコマ一覧、口元の切り出し、`silencedetect` による無音区間の検出）。手と物の切り出しも同じ方法で足します。大きな画像は縮小され、細部が失われるためです。
  - 音声がセリフどおりに発音されているかは自動では確認できません（whisper 未導入。mouth-movement ④）。v1 では耳で確認します。

#### C-3. クレジットを使う前の人の承認ゲートがない

- **問題**: フローは「チェック」から「生成実行」へ直接進み、元プランには費用を確認する工程がありません。一方で、1本あたりの費用は設定によって約60〜860クレジットと大きく違います（根拠は下記）。
  - 補足: 修正版の経路（MCP）では、API 側にもコスト確認の手順が組み込まれています。`weave_run_model` / `weave_run_tool` を `acknowledgedCost` なしで呼ぶと見積もりだけが返り、ユーザーの承認を得てから `acknowledgedCost` を付けて呼び直します（確認済み: https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts 。`weave_run_model` では実績あり: mouth-movement ③）。ただし、人が実際に承認したことをサーバーが検証するかは未確認です。これは技術的な強制ではなく、文書化された想定の使い方です。また、REST API（`POST` runs）にはこの手順がありません。
- **根拠**
  - Seedance 2.5（8秒・音声あり）: 画像から・16:9・720p 224（実測）、テキストから・9:16・480p Draft 104（実測）、9:16・1080p 544（見積もり）、9:16・4K 856（見積もり）クレジット（実績: mouth-movement ③）。
  - Kling 3 ノード: Standard 3秒 60〜15秒 300、Pro 3秒 80〜15秒 440 クレジット（figma-weave-features.md）。
  - Free プランでは動画モデルを使えません（figma-weave-features.md「Plans」、 https://weave.figma.com/pricing ）。
  - `POST /v1/tools/:id/cost` が返す `estimated_credit_cost` は null になる場合があります（確認済み: https://developers.figma.com/docs/weave-api/endpoints/ ）。
- **修正案**
  - 実行前の必須ゲートは、ワーカーに任せずコーディネーター自身が担当します。開始フレーム候補の生成（`weave_run_model`）にも同じゲートを適用します。
  - 表示する内容は、日本語説明・英語プロンプト・C1 のリスク・ツール/モデル・count（既定 1）・推定クレジットです。推定が null なら「不明」と表示し、明示的な承認を必須にします。
  - ジョブごと・リトライごとにクレジットの上限を設定し、自動承認はしません。
  - 実行後は `workspace_credits_remaining` を記録します。
  - **試行と再試行は Draft（480p）で行い、採用した1本だけを高解像度にします。** Draft の出力は14日以内なら `enhance_draft_asset_id` で 1080p / 4K にでき、その費用は Draft の生成後に見積もられます（実績: mouth-movement ③）。高解像度化にも同じゲートを通します。

### Major

#### M-1. Figma 用のプラグインは不要。Claude Code の Figma MCP から直接 Weave に届く

- **問題**: プラグインは Weave 内では動きません（推定、C-1）。プラグインから Weave に届く唯一の経路は REST API ですが、これには次の2つの問題があります。
  - プラグインの iframe は origin が null です。API 側が `Access-Control-Allow-Origin: *` を返すかどうかは**未確認**です。
  - API トークンを作れるのはワークスペース管理者だけです。それをクライアントコードに置くと、漏えいのリスクがあります（レビュアーの判断。Figma のドキュメントは言及していません）。
- **根拠**
  - Figma MCP には `weave_*` ツールが9つ文書化されています: `weave_list_tools`、`weave_get_tool_inputs`、`weave_upload_asset`、`weave_run_tool`、`weave_get_tool_run_output`、`weave_cancel_tool_run`、`weave_find_model`、`weave_run_model`、`weave_get_model_run_output`。利用には有料の Weave アカウントが必要です（確認済み: https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts ）。
  - CORS の制約（確認済み: https://developers.figma.com/docs/plugins/making-network-requests/ ）。
- **修正案**
  - 主経路は Claude Code → Figma MCP（Claude Code の Figma プラグインとして導入: `claude plugin install figma@claude-plugins-official`）→ `weave_run_model` とします（実績あり）。MCP の対象プランは Starter / Pro / Team / Enterprise で、実行されるのは Weave で選択中のワークスペースです（figma-weave-features.md）。
  - v1 では、Figma デスクトップで動くプラグイン（manifest の `editorType` を持つもの）は作りません。
  - 将来、デザイナーが Figma 上から起動したくなった場合は、トークンを持つ小さなサーバー側プロキシを経由する別の UI として作ります。

#### M-2. REST API は Enterprise 前提とみなし、v1 では使わない

- **問題**: REST API を前提に設計すると、契約しているプランで API が使えなかったとき、統合部分がまるごと無駄になります。
- **根拠**: 対象プランについて情報源が食い違っていますが、多数は Enterprise のみです。
  - Weave のヘルプセンターは「Weave Enterprise 契約者専用」としています（figma-weave-features.md「Weave API」）。
  - 料金ページも「Run workflows through API」を Enterprise の欄にだけ記載しています（ https://weave.figma.com/pricing ）。
  - 公式の開発者ドキュメント（現行版）だけが Pro / Team / Enterprise としています（ https://developers.figma.com/docs/weave-api/ ）。
  - Weave のクレジットは Figma AI のクレジットとは別会計です（確認済み: https://help.figma.com/hc/en-us/articles/35965787376919-Figma-Weave-FAQ ）。
- **修正案**: v1 は MCP（実績あり）だけで組みます。REST API は、Enterprise 契約があり、無人のバッチ実行が必要になった時点で検討します。その前に確認するのは次の2点だけです。
  1. `weave_find_model` で v1 の対象モデルの入力定義を取得し、`references/models/<model>.md` に保存する（Last Frame の有無、尺の選択肢、Draft、Generate Audio）。
  2. Draft で1本を最後まで生成し、実行前後のクレジット残高を記録する（mouth-movement ③ の手順の再現）。

#### M-3. 出力経路が1本しかなく、フォールバックがない

- **問題**: どの出力経路にも未確定の要素があります（REST はプラン次第、MCP のモデル直接実行は展開状況次第、モデルのラインナップは変わる）。どこか1つが失敗すると、出力がゼロになります。
- **根拠**: モデルのラインナップは、現行の料金ページと過去のキャッシュで一致しません（確認済み: https://weave.figma.com/pricing ）。
- **修正案**: 出力スキーマを共通にしたまま、経路を段階（Tier）に分けます。
  - **Tier 0（最初に作る）**: 貼り付けパック。Markdown と JSON を出力し、人が Weave のテキストノードやパラメータに手で貼ります。API がないプランでも動きます。
  - **Tier 1**: MCP の `weave_run_model`（Tool 化した場合は `weave_run_tool`）。実行のたびに人がコストを確認します。
  - **Tier 2**: REST API。Enterprise 契約で使えることを確認できた場合に限り、バッチ実行用に使います。v1 では、Tier 2 でも1件ずつゲートBで承認します。無人のバッチ実行に移る場合は、ゲートBの代わりとなる規則を先に定めます（バッチ単位で人が事前承認する。件数×推定クレジットを表示し、上限を設ける）。
  - モデル提供元の API を直接呼ぶ案（Tier 3）は v1 では検討しません。調査では、Kling v2.x（fal: https://fal.ai/docs/model-api-reference/video-generation-api/kling-video-v2-master 、Comfy）、Wan（Alibaba Model Studio）、Seedance（BytePlus）などの API 文書を確認しました。ただし、Weave で使える現行版（Kling 3、Wan 2.5、Seedance 2.5。Seedance 2.5 は `weave_find_model` で確認）を外部 API で使えるかは**未確認**です。

#### M-4. 図では A/B/C が並列に見えるが実際は直列で、A と B の分割は「役割による分割」になっている

- **問題**
  - B は A の出力を、C は B の出力を必要とするので、同時には動けません。マルチエージェント化のコストだけを払い、並列化の利点は得られません。
  - サブエージェントは、親の会話や親が読んだファイルを見られません。B に画像パスを渡さない限り、B は A の要約だけを見てプロンプトを書くことになります。その場合、開始画像を再記述してしまうリスク（物のドリフトを招く）が高まります。また、実際の頭の向きから視線の目標を決めにくくなり、A が報告し忘れた半開きの口も見逃しやすくなります。
- **根拠**
  - サブエージェントのコンテキストは分離されています（確認済み: https://code.claude.com/docs/en/sub-agents ）。
  - 「役割ではなくコンテキストで分割せよ」「マルチエージェントはトークンを 3〜10 倍使う」（確認済み: https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them ）。
  - Runway は「画像に写っている内容を再記述しない」よう助言しています（確認済み: https://academy.runwayml.com/prompt-guide ）。
- **修正案**
  - A と B をまとめます。コーディネーター本体が型Skill を読み込み、画像を直接見たうえで、`analysis.json` と `prompt.json` を同じターンで書きます。
  - 別のコンテキストに分けるのは、検証役のチェッカーだけにします。
  - Agent Teams は使いません。直列のタスクには向かず、実験的機能で、`-p` や SDK では使えないためです（確認済み: https://code.claude.com/docs/en/agent-teams ）。

#### M-5. ステップ間の入出力契約がない

- **問題**: 各ワーカーが「何を読み、何を作るか」は書かれていますが、フィールドが定義されていません。このため、チェックを決定的に行えず、リトライでどこを直すかも絞れません。
- **根拠**: 対話型の Claude Code には、サブエージェントの出力スキーマを強制する仕組みが文書化されていません。強制手段として見つかったのは Agent SDK の `outputFormat`（json_schema）だけで、これで強制できる可能性があります（未確認。検索スニペットでのみ確認: https://code.claude.com/docs/en/agent-sdk/structured-outputs ）。
- **修正案**
  - 各ステップは `runs/<run_id>/*.json` にファイルを書き、コーディネーターが JSON Schema で検証してから次へ進みます。スキーマは後述の「修正版プラン」に示します。
  - 無人で実行する段階になったら SDK の `outputFormat` に移します。

#### M-6. モデルによって指定できる項目が違うのに、型Skill と NG 定義が1つの形しか想定していない

- **問題**: モデルごとに使える入力（First / Last Frame、尺、Draft、カメラ固定）が違います。また、NG ルールは C に、その回避策は B の型にと別々の場所にあるため、2つは次第に食い違っていきます。
- **根拠**（Seedance 2.5 の入力は mouth-movement ③、その他は figma-weave-features.md より。Seedance 2.5 は Weave の比較ページに未掲載）

  | モデル | 主な入力 | 尺 | 注記 |
  |---|---|---|---|
  | Seedance 2.5 | Prompt、First Frame、Draft、解像度、Aspect Ratio、Generate Audio | 未確認（試行は8秒） | 実績あり。Last Frame とカメラ固定の有無は未確認 |
  | Seedance 2.0 | Prompt、First Frame、Last Frame、Generate Audio | 4〜15秒 | |
  | Seedance V1.5 Pro | Prompt、First / Last Frame、Generate Audio、**Camera Fixed** | 4〜12秒 | カメラ固定の入力があるのはこのモデルだけ |
  | Kling 3 | Prompt、First / Last Frame、Negative Prompt、Generate Audio、Multi Shots | 3〜15秒 | |
  | Veo 3.1（Image to Video） | Prompt、First Frame（必須）、Last Frame、Negative Prompt、Generate Audio | 8秒 | |

  - negative 欄はモデルによって有無が違います。ただし、チームの方針として **negative 欄は使わず、避けたいことは本文に肯定形で書きます**（mouth-movement ②）。Runway も「Describe what you want to see rather than what you don't want」と助言しています（ https://academy.runwayml.com/prompt-guide ）。
- **修正案**
  - 型Skill は肯定形の書き方に統一し、モデル間の差分は入力（First / Last Frame・尺・Draft・音声・カメラ固定）に絞ります。
  - 情報源を1つにまとめます。
    - `.claude/skills/autoframe-prompt/SKILL.md`（500行以内）: 構造と手順
    - `references/models/<model>.md`: `weave_find_model` で取得した入力定義、尺、費用、実績
    - `references/ng-catalogue.yaml`: NG ルール一式。lint スクリプトとチェッカーの両方が読む。口まわりのルールは [mouth-movement/Mouth_Movement_References.md](mouth-movement/Mouth_Movement_References.md) の「実務チェックリスト」から取り込み、出典としてリンクする
  - v1 の対象モデルは1つに絞ります。**推奨は Seedance 2.5** です。MCP での実行実績・実測の費用・Draft による安い試行がそろっています。Last Frame が必要と分かった場合は Kling 3 か Seedance 2.0、Last Frame とカメラ固定の両方が必要なら Seedance V1.5 Pro を候補にします。

#### M-7. テキストだけの入力のときの経路が定義されていない

- **問題**
  - テキストだけの入力では、A が解析する画像がありません。
  - テキストから直接動画を作ると、正面を向く・口・手への最も強い対策（口を閉じていて手が正しい開始フレームと、同じ頭の向きの終了フレーム）が使えません。
- **根拠**: 開始フレームの欠陥は image-to-video でそのまま引き継がれます。また、終了フレームの指定が向きや物の固定に効きます（実務記事ベースのため未検証。例: https://kling.ai/quickstart/image-to-video-guide ）。
- **修正案**
  - テキスト入力の既定ルートは次のとおりとします。まず、ゲートBと同じ手順でコストの承認を得ます。次に `weave_run_model` で画像モデル（例: Gemini 3.1 Flash（Nano Banana 2）、4〜18クレジット。単価は `weave_run_model` の見積もりで確認する）を使って開始フレームの候補を作り、人が1枚を選びます。以降は画像入力と同じ処理です。
  - テキストから直接動画を作る経路は、ユーザーが明示的に選んだ場合だけにします。Seedance 2.5 の Draft なら 104 クレジットで試せますが、試行2では構図・服の意匠・向きがずれました（実績: mouth-movement 試行2）。
  - 解析スキーマは画像入力と共通にします。テキストから埋められない項目は `unknowns[]` に入れ、推測せずにユーザーへ質問します。

#### M-8. リトライの方針と、結果を NG 定義へ戻すフィードバックがない

- **問題**: 上限のない生成→評価ループは、トークンとクレジットを使い続けます。しかも、プロンプトの書き換えでは直せない失敗があります（開始フレームの半開きの口、すでにレンズを向いている顔、崩れた手など）。
- **根拠**: evaluator-optimizer パターンが有効なのは「評価基準が明確で、反復すれば測れる形で改善する」場合です（確認済み: https://www.anthropic.com/engineering/building-effective-agents ）。
- **修正案**: 修正版プランのループ表で定義します。プロンプトで直せない失敗は、即座にエスカレーションします。直せる失敗に対しては、プロンプト修正を1生成あたり最大2回、生成のリトライをジョブあたり最大2回まで行います。2つの回数は別々にカウントします。生成のリトライは Draft で行います。全ラウンドのログを残し、NG 定義は人がレビューしてから更新します。

#### M-9. 成功指標と評価セットがない

- **問題**: マルチエージェント構成がコストに見合っているか、チェッカーが正しく判定しているかを測る方法がありません。
- **根拠**: 初期の評価は約20件で十分だったという報告があります（確認済み: https://www.anthropic.com/engineering/multi-agent-research-system ）。
- **修正案**: 後述の「成功指標と最小評価セット」を参照してください。

#### M-10. 日本語説明と英語プロンプトの内容がずれる

- **問題**: 2つを別々の自由文として書くと、日本語で承認した意図が英語プロンプトに入っていない、あるいはその逆が起こります。日本語が `prompt_en` に混入するリスクもあります。
- **根拠**: Veo 3.1 は English のみを公式サポートしています（確認済み、上記 URL）。日本語と英語のプロンプトを統制条件で比べた検証は見つかりませんでした（未確認）。
- **修正案**
  - 構造化した shot spec（`prompt.json` の各フィールド）を唯一の正とし、そこから英語プロンプトと日本語説明の両方を作ります。
  - 日本語説明には「NG ルールごとの対策」の行を含めます。
  - lint で、`「」` で囲んだセリフ以外の部分に CJK 文字があれば fail にします。セリフは `「」` で囲み、`in Japanese` と言語を書きます（mouth-movement ②）。

### Minor

#### m-1. A の解析結果は定性的な enum で返し、画像は明示的に受け渡す

- **問題**
  - Claude の空間的な出力は「approximate」とされています。姿勢・向き・遮蔽・光の精度には公式のベンチマークがありません（未確認）。
  - 画像を Weave に渡すアップロード手順がプランにありません。
- **根拠**: https://platform.claude.com/docs/en/build-with-claude/vision 、 https://developers.figma.com/docs/weave-api/endpoints/ （アセットのアップロード: 最大 500 MiB）
- **修正案**
  - 角度ではなく、信頼度付きの enum（`facing`、`mouth` など）で返します。
  - 手と顔は切り抜いて再度読ませます。
  - 実行前に画像をアップロードし、その参照を入力に使います。参照の形は経路ごとに異なります。
    - MCP（Tier 1）: `weave_upload_asset` が返す `submitUrl` と `token`（有効期限は約10分）を使って curl で POST し、返ってきたアセットのオブジェクトを**まるごと** `image_url` に渡します。url だけを渡すと期限切れになります（実績: mouth-movement ③）。
    - REST（Tier 2）: `/v1/assets/uploads` → commit で得た `asset_id` を渡します。
  - 生成結果の URL の有効期限は7日です。取得したらすぐ `runs/<run_id>/` にダウンロードします（実績: mouth-movement ③）。

#### m-2. MCP によるグラフ作成（`figma-weave-workflows` スキル）には依存しない

- **問題**: 2026-11-24 に、ノード作成や配線を `weave_*` で行うスキルが公開されました。ただし、そこで使われているツールは公式のリファレンスに載っておらず（**未確認**）、Weave のヘルプセンターも「ワークフローの作成・編集はまだできない」としています（figma-weave-features.md）。また、MCP で実行した結果がキャンバスに出てこないというフォーラム報告があり、スタッフからの回答はありません。
- **根拠**: https://raw.githubusercontent.com/figma/mcp-server-guide/main/skills/figma-weave-workflows/SKILL.md 、 https://forum.figma.com/ask-the-community-7/can-a-weave-mcp-run-be-restored-into-an-editable-canvas-workflow-58949
- **修正案**
  - 任意のスパイクとして、チームの MCP ツール一覧に該当ツールが出るかどうかだけ確認します。
  - v1 の設計はこれに依存させません。
  - 関係者には「エージェントで実行した結果は、Weave キャンバスのノードではなく、出力ファイルや URL として届く可能性がある」と伝えておきます。

#### m-3. 速度・口の動き・物のドリフトは、少数の静止画を Claude に見せるだけでは判定しにくい

- **問題**: どれも時間方向の変化なので、少数のフレームを見る LLM では見落とします。
- **根拠**: 物のドリフトを検出するには、開始フレームとのフレームごとの比較が必要です（推定）。
- **修正案**
  - v1 では人のタグ付けを正とします。
  - フレーム差分や、物の切り抜きの埋め込み類似度による自動検出は、評価セットで閾値を校正してから導入します。

## 修正版プラン

### フロー図

```
［初期セットアップ・1回だけ］
   weave_find_model で対象モデル（推奨: Seedance 2.5）の入力定義を取得
   → 型Skill の references/models/<model>.md に記録
   （設定を固定したい場合のみ: Weave でワークフローを作って Tool 化し、weave_run_tool で使う）

入力（画像 or テキスト指示）
   ↓
コーディネーター（Claude Code）
   ├─ 0 受付 … input.json に正規化
   │     └─ テキストのみ → コスト承認（候補の枚数・推定クレジット。ゲートBと同じ手順）
   │                       → weave_run_model で開始フレーム候補 → 人が1枚選ぶ【ゲートA】
   ├─ 1 構成（旧A+B、型Skill 使用、画像を直接見る）… analysis.json + prompt.json
   ├─ 2 事前リスク検査
   │     ├─ C1a lint スクリプト … ng-catalogue.yaml の語彙ルール（結果は check.json に統合）
   │     └─ C1b チェッカー subagent（Read+Bash、Weave ツールなし）
   │            … 判断系ルール＋開始/終了フレーム検査 → check.json
   │     ↺ プロンプトで直せる → 1 へ（プロンプト修正: 1生成あたり最大2回）／直せない → 人へ
   ├─ 3 承認ゲート【ゲートB・人】… 日本語説明・英語プロンプト・リスク・モデル・Draft・推定クレジット
   │     （weave_run_model を acknowledgedCost なしで呼んで見積もりを取得）
   ↓
Weave 実行（Claude Code の Figma MCP。Figma 用プラグインは作らない）
   … weave_upload_asset → curl で POST → アセットのオブジェクトをまるごと image_url に渡す
     → weave_run_model（Draft・480p。acknowledgedCost 付き）
     → weave_get_model_run_output をポーリング（8秒の動画で4〜5分）
     → 出力をすぐ runs/<id>/ にダウンロード（URL の有効期限は7日）
   （Tier 0: 貼り付けパックは毎回出力／Tier 2: REST API は Enterprise 契約の確認後のみ）
   ↓
4 事後レビュー（C2）… ffmpeg でコマ一覧・口元/手/物の切り出し・無音区間 → NG項目ごとに判定
                       （v1 は人のタグが正）→ review.json
   ↺ fail → 1 へ（生成リトライ: Draft で、ジョブあたり最大2回。プロンプト修正の回数とは別にカウント）／上限超 → 人へ
   ↓ 採用
5 仕上げ【ゲートB】… enhance_draft_asset_id で 1080p / 4K に（Draft から14日以内。費用は Draft 生成後に見積もり）
   ↓
6 記録 … runs/<id>/ と runs.jsonl → 定期的に人がレビューして ng-catalogue と型Skill を更新
```

### 入出力契約（最小例）

```json
// input.json（Tool 化した場合は "tool": { "recipeId": ..., "version": ... } を足す）
{ "run_id": "20261204-001", "mode": "i2v", "image_path": "runs/20261204-001/start.png",
  "instruction_ja": "商品ボトルを持った女性が横を向いたまま微笑む",
  "model": "seedance-2.5", "duration_s": 8 }
```

```json
// analysis.json（定性 enum のみ。角度は返さない）
{ "subjects": [{ "id": "s1",
    "facing": "profile_left",            // toward_camera|three_quarter_left|three_quarter_right|profile_left|profile_right|away
    "mouth": "closed",                   // closed|open|unclear
    "hands_quality": "ok",               // ok|suspect|n/a
    "held_objects": [{ "name": "bottle", "hand": "right", "occluded_by_hand": true }],
    "confidence": "medium" }],
  "occluders": [], "lighting": { "direction": "left", "quality": "soft" },
  "start_frame_risks": [], "unknowns": [] }
```

```json
// prompt.json（モデルに送るのは prompt_en と params のみ。入力名は references/models/<model>.md に従う。explanation_ja は絶対に送らない）
// negative 欄は使わない（チーム方針）。避けたいことは prompt_en に肯定形で書く
{ "model": "seedance-2.5", "template_version": "0.1.0",
  "prompt_en": "... keeps her eyes on the bottle ... mouth gently closed, lips stay still ...\n\nAudio: soft room tone only.",
  "params": { "duration_s": 8, "draft": true, "resolution": "480p", "aspect_ratio": "9:16", "generate_audio": true },
  "explanation_ja": "...",
  "ng_mitigations": [{ "rule_id": "NG-FACE-01", "how": "gaze target: the bottle" }] }
```

```json
// check.json（全ルールについて結果を返す。途中で打ち切らない）
{ "verdict": "fix",                      // proceed|fix|escalate
  "results": [{ "rule_id": "NG-HAND-01", "status": "risk",   // no_risk_found|risk|fail（lint の結果も同じ形でここに入る）
    "evidence": "'unscrews the cap'", "fixable_by_prompt": true, "suggested_fix": "..." }],
  "lint_version": "0.1.0" }
```

```json
// review.json（事後レビュー。v1 の正は human_tags。自動判定をする項目（手・顔の向き）では、v1 でも auto_tags を必ず記録し、指標4・5に使う）
{ "run_id": "...", "weave_run_id": "...", "credits_used": 104, "draft": true,
  "auto_tags": [{ "rule_id": "NG-HAND-01", "status": "pass", "frame_ts": "00:02.0" }],   // C2 の自動判定（rule_id ごと）
  "human_tags": [{ "rule_id": "NG-MOUTH-01", "status": "fail", "frame_ts": "00:03.2" }], // 人のタグ
  "accepted": false }
```

### ループ・リトライ・承認ゲート

| 状況 | 動作 |
|---|---|
| C1 で `fail` かつ `fixable_by_prompt=false`（開始フレームの口が開いている、顔がレンズを向いている、手が崩れているなど） | 即座に人へ。選択肢は開始フレームの差し替え、終了フレームの指定、尺の短縮 |
| C1 で `fail` かつプロンプトで直せる | `check.json` と前回の `prompt.json` だけを入力に修正。**1生成あたり最大2回**（生成リトライとは別にカウント）。毎回すべてのルールを再検査 |
| C1 で `risk` | 実行は止めず、ゲートBで表示 |
| 2回直しても解消しない | 最良の候補と未解決の rule_id を添えて人へ |
| テキスト入力の開始フレーム生成前（`weave_run_model` の実行前） | ゲートBと同じ手順で必須。候補の枚数と推定クレジットを表示し、推定が null なら「不明」と表示して明示承認を取る。自動承認はしない |
| ゲートA（テキスト入力の開始フレーム選択） | 人が1枚を選ぶ。選ばれなければ終了 |
| ゲートB（実行前） | 必須。推定コストが null なら「不明」と表示して明示承認を取る。自動承認はしない |
| C2 で fail | 該当ルールの対策を反映して 1 へ。生成のリトライは Draft で**ジョブあたり最大2回**（プロンプト修正の回数とは別にカウント）。クレジット上限は別途設定 |
| C2 で採用 | ゲートBで高解像度化の見積もりを示し、承認されたら `enhance_draft_asset_id` で仕上げる（Draft から14日以内） |
| 実行結果の取得 | `weave_get_model_run_output`（Tool 化した場合は `weave_get_tool_run_output`）をポーリングする。完了したらすぐダウンロードする（URL の有効期限は7日） |
| Tier 2（REST）を使う場合のみ | Webhook は署名がなく best-effort なので、GET で確認する（確認済み: https://developers.figma.com/docs/weave-api/ ）。レート制限は 150 req/分/トークン/エンドポイントで、429 が返ったら `Retry-After` に従う（確認済み: https://developers.figma.com/docs/weave-api/rate-limits/ ） |

## NGチェックリスト案

### 生成前にプロンプトと開始フレームで防ぐもの（C1）

| NG（rule_id） | lint で検出（決定的） | チェッカーが判断 | プロンプトでの対策 | パラメータでの対策（対応モデルのみ） |
|---|---|---|---|---|
| 共通 `NG-GEN-01` | 肯定プロンプト内の否定語（no / don't / without）、`「」` で囲んだセリフ以外の非英語、人物を代名詞で指している | 開始画像の内容を再記述していないか | 欲しい状態を肯定形で書く。1クリップ1アクション。人物には `[A: …]` のようなラベルを付ける（mouth-movement ②） | negative 欄は使わない（チーム方針） |
| 正面を向く（意図しない） `NG-FACE-01` | camera / viewer / audience / presents / poses / showcases / smiles at | 視線の目標が書かれていて一貫しているか。開始フレームの顔がレンズを向いていないか | 「keeps her eyes on the bottle」「remains in profile facing left throughout」 | 同じ向きの終了フレーム（対応モデルのみ）、カメラ固定（Seedance V1.5 Pro のみ）、短い尺 |
| 口 `NG-MOUTH-01` | says / speaks / talks / explains（セリフのないカット）、音声付きで `Audio:` の段落がない、セリフが1文30文字を超える | 開始フレームで口が開いていないか。セリフのあるカットで口が手や物に隠れていないか | 黙るカット: `mouth gently closed, lips stay still` と環境音を具体的に書く。セリフのあるカット: mouth-movement ② のルール（`「」`＋`in Japanese`、パ・バ・マ行と語尾の「ン」で唇を閉じる、話す間は `head stays still`） | 口を閉じた開始画像。Generate Audio のオン／オフの効果は未検証 |
| 手 `NG-HAND-01` | grip / twist / pinch / type / count / unscrew / hold up | 開始フレームの手の崩れ（切り抜いて確認） | 単純な動作を1つだけ、正確に書く | 高解像度でクリーンな開始フレーム、4〜6秒、ゆっくりした動き |
| 物の固定 `NG-OBJ-01` | 物に対する rotate / pick up / hand over / pour / open、カメラの orbit | 物の記述が一貫しているか。ロゴや意匠を呼び込む語（例: jersey）がないか | 物と制約を一度だけ書く（「stays upright, unchanged」）。服や物は `plain solid blue cotton T-shirts` のように無地で具体的に書く（mouth-movement 試行2） | 開始と同じ終了フレーム（対応モデルのみ）、短い尺 |
| 速度 `NG-SPEED-01` | 速度を表す語がない、quickly と smooth/cinematic のような矛盾 | 1アクションの速さが尺と対応しているか（1クリップ1アクションが前提） | real-time / slow-motion を明記する。複数アクションの順序指定（「X, then Y」）は v1 の対象外 | 尺の選択（Kling 3: 3〜15秒、Seedance 2.0: 4〜15秒。Seedance 2.5 の選択肢は `weave_find_model` で確認する） |

> 「正面を向く」が NG なのは**意図しない**向き直りです。セリフのあるカットでは、口を見せるために顔をカメラに向けるのが正しい指示です（mouth-movement ②）。shot spec に意図した向きを持たせ、C1 はそれとの食い違いを検査します。

### 生成後に映像で検査するもの（C2）

| NG（rule_id） | 検査対象 | v1 の方法 | 将来の自動化（校正後） |
|---|---|---|---|
| 正面を向く `NG-FACE-01` | 頭の向きがフレームごとに変わっていないか | 人のタグ付け。補助として、切り抜いた顔を Claude が profile / three-quarter / frontal に分類 | 専用の姿勢推定モデル |
| 口 `NG-MOUTH-01` | 無音区間で口が止まっているか。セリフのあるカットでは [Mouth_Movement_References.md](mouth-movement/Mouth_Movement_References.md) の「実務チェックリスト」 | 口元の切り出し（8fps）と `silencedetect` の無音区間を突き合わせて Claude が確認し、人が再生して確定（mouth-movement ④） | 口の切り抜きのフレーム間差分 |
| 手 `NG-HAND-01` | 指の数や形が崩れていないか | 3〜5フレームの手の切り抜きを Claude で確認し、fail か不明なら人へ | 同左。閾値を校正する |
| 物の固定 `NG-OBJ-01` | 物の形・ラベル・位置が変わっていないか | 開始フレームと最後のフレームを並べて人が確認 | 物の切り抜きの埋め込み類似度（推定の手法） |
| 速度 `NG-SPEED-01` | 速すぎる・遅すぎる・不自然なタイミング | 人のみ（自然さは映像でしか判断できない） | フレーム差分による動き量の曲線（参考情報まで） |

## 成功指標と最小評価セット

**指標**（モデル別・テンプレートのバージョン別に集計）

1. 1回目の生成で人が採用した割合（first-pass acceptance）
2. 採用1本あたりの再生成回数と、採用1本あたりのクレジット
3. NG ルール別の失敗率
4. **C2 の見逃し率**（C2 は合格、人は不合格）。最も重要な指標
5. C2 の誤検知率（C2 は不合格、人は合格）
6. C1 のリスク判定と、事後の失敗との相関（事前検査が役に立っているか）
7. 採用までにかかった実時間

**最小評価セット**（約20件）

- NG 5項目それぞれについて、失敗を誘発しやすい入力2件と、問題のない入力2件（計20件）
  - 誘発しやすい入力の例: 正面を向いた人物、製品を持つ手、口が開いた人物、回転する物、アクションの多い指示
- 画像入力とテキストのみの入力の両方を含めます。
- mouth-movement の試行1・2（失敗箇所が記録済み）を最初のケースとして入れます。
- まず**ベースライン**（単一セッション＋型Skill のみ）で実行し、そのうえで C1 と C2 を加えた構成と比較します。
- 人がラベルを付けたクリップ10〜20本（既知の失敗例を含む）を校正用に保管し、C2 の閾値調整と few-shot 例に使います。
- 型Skill や ng-catalogue を変更したら、そのたびにこのセットを再実行してからバージョンを上げます。

## 未確認事項・オーナーが決めるべき論点

1. **Weave の契約プラン**（Free / Starter / Professional / Max / Team / Enterprise）。MCP の対象は Starter / Pro / Team / Enterprise です（Max は記載なし）。REST API は Enterprise のみとみなします（M-2）。無人のバッチ実行が必要なら、Enterprise 契約が前提になります。
2. **「Figmaプラグイン経由」は必須要件か。** デザイナーが Figma UI から起動する必要があるなら、プラグインはトークンを持つバックエンドを呼ぶだけの起動役になります。必須でなければ外します。
3. **結果は Weave キャンバス上の編集可能なノードとして必要か。** それとも、出力ファイルや URL と貼り付けパックで足りるか。MCP で実行した結果がキャンバスに出ないという報告があります（未確認）。
4. **v1 の対象モデル**（推奨は Seedance 2.5）。First / Last Frame・カメラ固定・尺の選択肢・費用がこれで決まります。
5. **テキストのみの入力では、開始フレームを先に生成して人が選ぶ方式を既定にしてよいか。**
6. **実行のたびに人がコストを確認する運用でよいか。** 無人のバッチ実行が必要なら REST API が前提になります。
7. **クレジットの上限**（1本あたり・月あたり）と、リトライの上限（案: プロンプト修正は1生成あたり2回、生成はジョブあたり2回）。
8. **Tool 化を使うか。** 使う場合は、ツールの作成・保守の担当者と、ツールのバージョン（MCP: `version` / REST: `tool_version`）と型Skill の同期方法を決めます。
9. **日本語説明の読み手**（社内のオペレーターか、クライアントか）。プロンプトとどこまで厳密に対応させるかが変わります。
10. **mouth-movement の試行1・2以外に、NG 例のクリップ（良い例・悪い例）はあるか。** 評価セットと校正用の素材にします。
11. 技術的な未確認事項（参考）
    - Seedance 2.5 の Last Frame・カメラ固定・尺の選択肢（`weave_find_model` で確認）
    - `figma-weave-workflows` のツールが一般提供されているか
    - Generate Audio をオフにすると、意図しない口の動きが減るか
    - 音声がセリフどおりに発音されているかの自動確認（whisper の導入）
    - Claude の姿勢・向きの判定精度

## 次のアクション（優先順）

1. **オーナーの決定**: 上の論点 2・3 を最優先で決め、続いて 4・6・7 を決める。論点 3 で「編集可能なノードが必要」と決まった場合は、次のアクション 6・7 と修正版フロー図の「Weave 実行」を見直す。
2. **対象モデルの入力定義を取る**: `weave_find_model` で Seedance 2.5（または決定したモデル）の入力定義を取得し、`references/models/<model>.md` に保存する。Draft で1本を通し、クレジット消費を記録する（mouth-movement ③ の再現）。
3. **ng-catalogue.yaml v0.1**（5項目と共通ルール。口まわりは Mouth_Movement_References.md の実務チェックリストから取り込む）と、型Skill の対象モデル用セクションを書く。
4. **Tier 0（貼り付けパック）を実装する**: 入力 → `analysis.json` / `prompt.json` → Markdown と JSON の出力まで。ここまでは Weave を呼ばずに動く。
5. **lint スクリプトとチェッカー subagent（C1）** を追加し、評価セット20件でベースラインと比較する。
6. **Tier 1 を実装する**: ゲートB → `weave_upload_asset`（アセットのオブジェクトをまるごと渡す）→ `weave_run_model`（Draft）→ ポーリング → ダウンロード → mouth-movement ④ の ffmpeg 手順でコマを作る → 人による `review.json` のタグ付け → 採用したものだけ `enhance_draft_asset_id`。
7. **テキスト入力の経路を実装する**: コスト承認（ゲートBと同じ手順）→ `weave_run_model` で開始フレーム候補を作る → ゲートA → 以降は画像入力と同じ処理。
8. **約20本をレビューした時点で**ルール別の失敗率を集計し、ng-catalogue を改訂する。C2 の自動化は、この結果を見てから判断する。