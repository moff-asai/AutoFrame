# Figma Weave 機能リファレンス（Claude用）

Weaveのワークフローを設計・修正するときに、Claudeが機能の漏れを防ぐために参照する一覧です。提案の前に、ここに使える機能がないか確認します。

調べた日：2026-10-30

出典は3つあります。

- Weaveのヘルプセンター（help.weavy.ai）：記事60本あまりをすべて読みました。
- 共有いただいた動画メモ3本
- 機能の漏れを探すため、ヘルプ内をキーワード検索

ノード名は英語のまま書いています。

---

## 1. 用途別の早見表（画像編集・背景作り）

用途ごとに、まず検討すべき機能です。

| 用途 | 機能・モデル | 理由 |
|---|---|---|
| **画角の変更** | **Qwen Edit Multiangle**（Generate from Image、4クレジット） | カメラアングルを変えるための専用モデルで、ツールバーにCamera Control Optionsがある。プロンプトで指示するより確実 |
| 画角を固める（上級） | **World Labs**（3D） | 3D空間を作り、決めたカメラ位置から描画した画像を画像モデルに渡す。構図を先に固められる |
| **朝の光への変更** | **Relight 2.0**（10クレジット） | ライティングを変えるための専用モデル |
| 光の微調整 | **Gen Effect** | 言葉で作ったエフェクトにスライダーが自動で付き、再生成せずに調整できる |
| **物体・人物の削除** | **Mask By Text** → **SD3 / Bria Content-Aware Fill** | 「消す物」を文章でマスクし、プロンプトなしで埋める。周りへの影響が最も小さい |
| マスクの修正 | **Mask Extractor**、**Painter**、**Matte Grow / Shrink** | 手で塗る、選び直す、マスクを少し広げて消し残りを防ぐ |
| 人物の切り抜き | **SD3 / Bria Remove Background**、**Merge Alpha** | 2枚目の人物を透過PNGにする |
| **合成** | **Compositor** | 背景と人物をレイヤーで重ね、ブレンドモードや不透明度を調整する |
| 色合わせ | **Color Correction**、**Levels**、**Blur** | 背景と人物の露出・色温度・ぼかしを揃える |
| 比較 | **Compare**（Slider / Toggle） | 元画像と編集後、またはモデル同士を見比べる |
| 量産 | **Array → Text Iterator**、**Prompt Variables**、**CSV to Text Iterator** | 画角や時間帯の違いをまとめて生成する |
| 配線の整理 | **Router**、**Group（Cmd+G）**、**Sticky Notes** | 入力の差し替えを楽にする、工程ごとにまとめる |
| 仕上げ | **Topaz Upscale**（19）／**Recraft Crisp Upscale**（5） | 選んだ1枚だけを高解像度にする |
| 使い回し | **Saved Nodes / Groups**、**Output → Tool化** | 同じフローを次の写真にも使う。チームに配る |

### おすすめのフロー（v3）

```
[GPT Image 2.5（イーゼル削除済み）]
   ├→ [Qwen Edit Multiangle]（Camera Controlで目線の高さ・前方からの向きを指定）──┐
   └→ [Array（*区切り）→ Text Iterator] → [Nano Banana Pro（Image1=部屋, Image2=参照）]─┤
                                                                     ↓ Compareで選ぶ
                             [Relight 2.0 または Gen Effect（朝の光）]
                                                                     ↓
                                      [Blur] → [Levels] → [Topaz Upscale] → [Export]
[2枚目の写真] → [Remove Background] → [Compositor（背景＋人物）] ← 上の背景
```

- 画角は、まず**Qwen Edit Multiangle**（4クレジット）で1回だけ試します。足りなければText Iteratorで3パターンを生成します。
- 光は、画角を決めた後でRelightをかけます。2つの変更を1回の生成に混ぜないためです。

---

## 2. 動画メモにあって、ヘルプセンターにはなかった機能

| 機能 | 内容・使い道 | 出典 |
|---|---|---|
| Shift＋接続で複数のモデルに同時につなぐ | 1つのプロンプトを複数のモデルに一度で配線し、同じ条件で比べる | 動画1 05:54 |
| ノードの追加方法4つ | 右クリック／左のレール／検索／接続口からドラッグ | 動画1 10:11 |
| 実行回数の指定とクレジット表示 | 1ノードで複数枚を生成する。惜しい結果はまず再実行し、事前にクレジットを確認する | 動画1 16:43、動画2 11:49 |
| ギャラリー・バッチ表示と「i」アイコン | 大量の結果から選び、うまくいった画像のプロンプトをコピーして再利用する | 動画1 18:28 |
| 入力→出力の型でモデルを検索 | 「画像→画像」「画像→動画」など、条件に合うモデルだけを絞り込む | 動画1 29:37、動画2 11:49 |
| テキストを貼ると自動でPromptノードになる | 外部の文章をそのままPromptノードやレイヤーにする | 動画1 27:18 |
| Option＋ドラッグで接続ごと複製 | 構成を残したまま入力だけを差し替える | 動画1 35:55 |
| ノード本体に直接つなぐと入力口が自動で増える | 型が合う入力口が自動で作られる | 動画1 35:55 |
| 入力の差し替えで設定がそのまま残る | 画像を動画に替えても、色補正や文字入れがそのまま適用される | 動画2 17:28 |
| ノード名の変更 | 「main prompt」のように名前を付けて整理する | 動画3 01:09 |
| 変数の値のルール（keep／空欄） | 「keep」は参照画像の見た目を残す指示、空欄はLLMに自由に選ばせる | 動画3 02:34 |
| LLMノードの画像入力を増やす | 初期状態の1つから増やし、正面・横顔・45°などを渡す | 動画3 05:24 |
| 区切り文字（スプリッター）の指定 | LLMの出力をText Iteratorで分ける記号をシステムプロンプトで決める | 動画1 47:47、動画3 09:56 |
| 音声モデル（MiniMax Music、Sound Effect Generator） | BGMや環境音を作る | 動画1 33:19 |
| 生成画像を参照にした部分修正 | 気に入った1枚だけを直す。何度も繰り返すとディテールが劣化するので、Topaz、Magnific、Photoshopで補う | 動画3 31:05〜33:04 |
| 一部のノードを除いて実行 | 不要な修正部分を実行対象から外し、それ以外を再実行する | 動画3 |
| Tool化でシステムプロンプトをロック | 入力（画像と変えたい要素）だけを触れるツールにする | 動画1 54:16 |
| Deploy | チームメンバーのツールメニューにツールを表示する | 動画1 55:36 |
| Figmaフレームの貼り付けとレイヤーへの接続 | Figmaのデザインを貼り、画像やテキストを型が合うレイヤーにつなぐ。生成結果がすべてのデザインに一度に反映される | 動画2 29:08 |
| Edit（Weaveとつながったフレーム）と変更の取り込み | 元のフレームには触れず、Weaveとつながったフレームを作り、最新の変更をWeave側に取り込む | 動画2 31:58 |
| Routerで遠くの出力を手元に引く | キャンバス上で離れたノードの出力を引き回す | 動画2 31:17 |
| ワークフローライブラリ／チュートリアル | 既存のワークフローを複製し、中身を変えながら学ぶ | 動画1 01:42 |

---

## 3. 全機能一覧（ヘルプセンターより）

### テキスト・LLM

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Prompt** | 基本のテキストプロンプトノード。自然な自由文で長く詳細なプロンプトを書ける。 | 画像編集モデルへの指示文（人物除去・朝の光への変更・アングル変更など）を入力する基本ノード。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Prompt Concatenator** | 複数のテキスト入力を1つに結合する。左下の＋ボタンで入力を何本でも追加でき、ノード内に追加テキストも書いて全部を連結できる。 | 共通の指示（例: 写真のリアルさを保つ）と個別指示（除去対象・時間帯・アングル）を組み合わせてプロンプトを組み立てるのに使える。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Prompt Enhancer** | Prompt ノードをつないで実行すると、画像・動画ノードが処理しやすい明確なプロンプトに改善する。左側のドロップダウンで使う LLM を選べ、その下のテキストボックスで改善の指示を編集できる。 | 短い日本語/英語のメモを、画像編集モデル向けの詳しいプロンプトに整える用途。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Run Any LLM** | テキストと画像の入力を任意の LLM に送り、テキストの応答を受け取る。LLM は左側のドロップダウンで選ぶ。 | 元のオフィス写真を見せて、除去すべき物の一覧や照明変更の指示文を LLM に作らせる、といった使い方ができる。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Image Describer** | 入力画像を分析して、その見た目を決めている主な特徴を含む説明（プロンプト）を作る。LLM は左側のドロップダウンで選べ、Image Instructions テキストボックスでノードの指示を編集できる。 | 会議室写真の内容（レイアウト・光・素材）を文章にして、照明やアングル変更のプロンプトの元にできる。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Video Describer** | 入力動画を分析して、主な特徴の説明（プロンプト）を作る。Model Instructions テキストボックスで指示を編集できる。 | 低（静止画編集が中心のため）。動画素材を使う場合のみ。 | [link](https://help.weavy.ai/en/articles/12268282-text-tools) |
| **Prompt Variables** | Prompt Node左下『Add Variables』で変数入力ハンドルを追加し、Text Nodeを接続すると変数として機能。数は無制限。プロンプト内で『@』入力または変数タグのコピペで何度でも参照可、参照削除で変数自体は消えない。右下『Display』で表示を Variable Source / Variable Value / Variable Source + Value から選択。変数はドラッグで位置移動可能。 | 『部屋の説明』『時間帯』『除去対象』などを変数化し、プロンプトをテンプレート化。Iteratorと組み合わせて条件違いを量産。 | [link](https://help.weavy.ai/en/articles/14047674-prompt-variables) |

### マット・マスク

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Mask Extractor** | 画像を自動でパーツに分割し、物体や部分を選択してマスクを作る。Shift を押しながらで追加、Alt+Shift で除外。右上で元画像とマスクのプレビューを切り替えられる。入力: Image Node。ワークフロー例: https://app.weavy.ai/flow/LtHoXqWSBuKmG5GM2IdX | 高。除去したい人物や物を手動で選び、インペイント用のマスクを作れる。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |
| **Mask By Text** | プロンプトで物体や部分をマスクする。画像とテキストの両方を入力し、作りたいマスクをできるだけ詳しく書く。入力（ドキュメントの表記）: Image Node, Image Node。 | 高。「人物すべて」「机の上の書類」などを文章で指定してマスクを自動生成でき、除去作業を自動化しやすい。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |
| **Matte Grow / Shrink** | マットチャンネルを縮める（choke）か広げて、きれいなマットにする。ノード下部のスライダーで調整。入力: Image Node / Video Node / Mask。 | 高。除去マスクを少し広げて輪郭の残りを防いだり、合成用の人物マットの縁を整えたりできる。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |
| **Merge Alpha** | 画像とそのマスクをつなぎ、マスクに沿ったアルファチャンネル付き画像を出力する。入力: Image Node, Mask。 | 高。人物を切り抜いた透過画像を作り、背景に合成する工程に使える。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |
| **Video Matte** | 動画からマットパスを取り出す。作るマットの種類は右側のドロップダウンで選ぶ。入力: Video Node。 | 低（動画用）。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |
| **Video Mask by Text** | マスクしたいものを文章で書き、動画内の物体をマスクする。入力: Video Node, Text Node。 | 低（動画用）。 | [link](https://help.weavy.ai/en/articles/12414117-matte-tools) |

### 編集ツール（AIを使わない）

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Rotate and Flip** | ワークフロー内で画像や動画を回転・反転する。 | 中。合成素材の向きを合わせるのに使える。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Color Palette** | ワークフロー内で色のセットを決めて、下流のノードに入力として渡す。色見本の画像と hex コードのリストの両方を出力する。 | 中。ブランドカラーや背景の色味の指定を後続ノードに渡すのに使える。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Color Correction** | 画像・動画の hue、saturation、brightness、contrast などの色やトーンを直接調整する。 | 高。生成した背景と合成する人物の色味を揃えたり、朝の光の雰囲気を補正したりできる。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Levels** | ヒストグラムを使い、shadows・midtones・highlights を調整して明るさ・コントラスト・トーン範囲を変える。黒・グレー・白のポイントを動かして露出補正、コントラスト強化、カラーバランス修正ができる。 | 高。背景と人物の露出合わせや、朝の明るさへの仕上げに使える。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Compositor** | 複数の画像・動画・図形をレイヤー方式で1つの出力にまとめる。各入力は独立したレイヤーになり、並べ替え、変形（位置・スケール・回転）、スタイル、ブレンドモードを個別に設定できる。クリックで選択、ドラッグで範囲選択、Cmd/Ctrl または Shift で選択の追加・解除。動画レイヤー用のタイムラインを内蔵（Timeline Editor 参照）。 | 高。会議室の背景の上に人物の切り抜きを重ねる合成の中心となるノード。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Trim** | Compositor のタイムラインを使わずに動画をトリミングする。 | 低（動画用）。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Painter** | 入力画像または設定したキャンバスの上に描く。設定は4つのタブに分かれる: Background（色とサイズ）、Brush（色・サイズ・硬さ）、Shapes（Compositor の Shapes ツールと同じ図形）、Eraser（不透明度・サイズ・硬さ）。画像とマスクの両方を出力する。 | 高。消したい物を手で塗ってインペイント用のマスクを作ったり、自動マスクを手で直したりできる。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Crop** | プリセットのアスペクト比を選ぶか、サイズを数値で指定して入力をクロップ・リサイズする。 | 高。背景画像を合成先のサイズや比率に合わせられる。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Resize** | 指定サイズに伸ばす/縮めることで画像のアスペクト比を変える。モデルの入力条件に合わせたり、参照画像を特定のサイズにしたりするのに使う。 | 中。モデル入力のサイズ合わせに使える（ただし伸縮で歪む）。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Blur** | Fast Box Blur または Gaussian Blur でぼかしをかける。ぼかしの強さを調整できる。 | 中。背景の被写界深度を出したり、マスクの縁を柔らかくしたりできる。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Invert** | 入力を反転する。マスクの反転に特に便利。 | 高。人物マスクを反転して背景側を選ぶなど、マスク操作に必須。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Channels** | 入力の Red・Green・Blue・Alpha の各チャンネルを取り出す。主に高度な合成用。 | 中。アルファ付き画像からマスクを取り出すのに使える。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Extract Video Frame** | 動画から特定フレームを1枚の画像として取り出す。ノードのタイムライン、またはフレーム番号・タイムコードの入力でフレームを選ぶ。 | 低〜中。動画素材から背景用の静止画を取り出す場合に使える。 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Video to GIF** | 動画を GIF に変換する。 | 低 | [link](https://help.weavy.ai/en/articles/12268186-editing-tools) |
| **Gen Effect** | 普通の言葉でカスタムの見た目エフェクトを作り、画像や動画に適用する（Starter・Pro・Max・Team・Enterprise プランで利用可）。手順: ノードを置く（または右クリックで検索）→ ノードにエフェクトの説明を書く、または参照画像を追加 → Generate effect → 画像/動画を入力。生成されたエフェクトには、内容に合わせたコントロールが自動で付き、再生成せずに微調整できる。プロンプトで特定のコントロールを頼めばスライダーが作られる。ノードをクリックして Edit でプロンプトや参照画像を変えて再生成。Saved セクションに保存して再利用できる。ワークフロー例: https://app.weavy.ai/flow/BFnqLw3xR40NrUOZ9Xrbzm | 中〜高。朝の暖かい光のグレーディングなど、スライダーで調整できるカスタムの色・光エフェクトを作れる可能性がある。 | [link](https://help.weavy.ai/en/articles/16118602-gen-effect-node) |

### Compositor

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Compositor - Duplicating and copying** | レイヤーまたは選択中のレイヤーを右クリックして複製、またはコピーして別の場所（別の Compositor ノードも可）に貼り付けられる。接続ノードから来るレイヤーは複製・コピーできない。 | 中。同じ人物素材を複数配置する場合などに使える。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Grouping** | 2つ以上のレイヤーをグループ化できる。レイヤーリストでドラッグしてグループへ出し入れ可能。グループは1つの単位として移動・サイズ変更・変形され、グループに設定した不透明度やブレンドモードは中身すべてに適用される。グループ内のレイヤーはダブルクリックで選択、クリック外し/Escape で戻る。グループを削除すると中身も消えるが、接続ノードから来るレイヤーは一つ上の階層に移る。 | 中。人物と影をまとめて動かす、といった管理に使える。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Background (Fill)** | プロパティパネルの Fill で背景色を任意に追加でき、外すと透明なキャンバスに戻る。 | 中。透過出力か単色背景かを切り替えられる。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Toolbar: Move / Pan** | Move はレイヤーを選択して位置を変える。Pan は何も選択せずにキャンバスを移動する。 | 中。合成の配置作業に使う。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Toolbar: Text** | キャンバス上に直接テキストレイヤーを追加する。テキストを貼り付けても自動でテキストレイヤーになる。編集はクリックで選択してからもう一度クリック。 | 低。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Toolbar: Shapes** | rectangle、ellipse、triangle、star をキャンバスに追加する。クリックで既定サイズ、ドラッグで任意サイズ。配置後はプロパティパネルで調整する。 | 低〜中。簡単な形のマスクやガイドに使える可能性がある。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Toolbar: Vector** | ペンツールで自由なベクター図形を描いて編集する。図形をダブルクリックで編集モードに入り、ポイント・エッジ・タンジェントを調整できる。Escape で抜ける。 | 中。自由形状の範囲を描くのに使える可能性がある。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Compositor - Adding media / Assets panel** | ノードをつながずに、画像・動画・音声をドラッグ、画像の貼り付け、Assets パネルの insert ボタンで直接取り込める。取り込んだものは接続レイヤーと同様に扱え、trim・mute・音量調整ができる。レイヤーリスト下の Assets パネルは構成内の全画像・動画・音声を一覧表示し（未使用のものも含む）、種類や取り込み元で絞り込め、各素材を使っているレイヤー数が分かる。レイヤーを削除しても素材はここに残り再利用できる。 | 高。人物写真や背景を直接 Compositor に入れて素早く合成を試せる。 | [link](https://help.weavy.ai/en/articles/15887786-compositor-node) |
| **Timeline Editor** | Compositor 内のタイムライン。Edit をクリックして Timeline を有効にすると、レイヤーがタイムラインレイヤーになる。duration の変更、frame rate の手入力、レイヤーのドラッグでの並べ替え、動画の始点・終点ドラッグでの trim、目アイコンで表示切替、鍵アイコンでロック、音アイコンでミュート。右側パネルで opacity、blending modes、position、scale、alignment を変更。 | 低（動画用）。ただし右パネルの opacity・ブレンドモード・配置は静止画合成にも関係する。 | [link](https://help.weavy.ai/en/articles/14689260-timeline-editor) |

### Helpers・Datatypes

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Number** | モデルに影響する数値属性を表示するノード。最小値・最大値と小数点以下の桁数を設定できる。キャンバスに出すには、対象の属性の横にある Set as Output ボタンを押す。 | 中。強さ・ステップ数などのパラメータをノードとして外に出し、まとめて管理できる。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Text** | Prompt ノードと同じように任意のテキストを書き、どのノードにもプロンプト入力として使える。モデルに影響するテキスト属性の表示でもある。 | 中。共通の指示文を複数ノードで使い回せる。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Toggle** | モデルに影響する true/false 属性を表示するノード。True か False を設定する。Set as Output ボタンでキャンバスに出す。 | 低〜中。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **List Selector** | 値の手入力、Array Node による自動リスト、モデルのリスト属性の表示、のいずれかでリストを作る。属性のドロップダウンメニューを作り、入力の候補から選べる。ワークフロー例: https://app.weavy.ai/flow/3BaPwhgDqg9VNrKZy66ieI | 中〜高。「朝/昼/夕方」やアングル候補などをドロップダウンで切り替えられる。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Seed** | モデルの Seed 属性を表示するノード。生成ごとにランダムまたは手動指定の seed が使われる。 | 中。seed を固定して結果を再現し、プロンプトの違いだけを比較できる。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Array** | 複数のテキスト入力をグループに分ける。アイテムに直接入力するか、テキスト入力をつないで、キーボードの記号を区切り文字に指定して分割する。List ノードや Text Iterator ノードへの個別入力を作るのに便利。 | 高。複数の編集指示（除去・照明・アングル）を Text Iterator に流して一括処理するのに使える。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Import Node** | ファイルをWeaveに取り込むノード。クリックしてアップロード、ドラッグ&ドロップ、またはファイルリンクの貼り付けで入力。対応形式: 画像 JPEG/JPG/PNG/HEIC/WEBP、動画 MP4/QUICKTIME、音声 MP3/WAV/OGG、3D はGLBのみ。Google Drive/iCloudから直接のアップロードは非対応。 | オフィス写真・会議室写真など編集元素材の入口。HEIC(iPhone写真)を直接取り込める点が実務で有用。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Export Node** | ノードを接続して保存先フォルダを選びファイルを書き出す。元の形式を保持（PNG生成ならPNGで書き出し）。Image/Videoノード両対応。 | 背景用に仕上げた画像の最終書き出し。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Preview Node** | 生成された画像/動画を新しいクリーンなノードでプレビュー表示。生成結果を入力として接続するだけ。 | 中間結果（人物除去後・リライト後など）の確認用。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Import Model Node** | Fal、Replicate、CivitAIのモデルをURL貼り付けで取り込む。ToolboxパネルからドラッグまたはTABで検索して追加。URLをキャンバスに直接貼っても自動インポート。取り込んだモデルのパラメータは右側ツールバーに表示。ノード下部の『Save model』で全ワークフローで使えるようになり、左パネルの『Saved』セクションに表示。Starter/Pro/Max/Team/Enterpriseプランで利用可能。 | 標準搭載にない専用モデル（インペイント、リライティング、視点変更系など）をFal/Replicateから追加して使える可能性。 | [link](https://help.weavy.ai/en/articles/12265334-importing-models) |
| **Import LoRA Node** | 自分のLoRAファイルをアップロード（Uploadボタン）して取り込む。成功するとLoRA名が表示。FluxDev LoRAなどLoRA対応モデルの『LoRA1』入力に接続。ワークフローと一緒に保存され再利用可能。右クリック→『LoRA』検索でも追加可。 | 自社オフィスの雰囲気・スタイルを学習させたLoRAで背景生成の一貫性を保つ用途に使える可能性。 | [link](https://help.weavy.ai/en/articles/11046940-importing-loras-in-figma-weave) |
| **Import Multiple LoRA's Node** | 複数LoRAをまとめて取り込むノード。最初のLoRAを選択後、画面右側のLoRAリストの『+』ボタンで追加。 | 複数スタイルの組み合わせ。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Router Node** | 1つの入力ノードを複数の出力ノードへ分配する整理用ノード。例: 同じPromptを複数画像モデルに接続する際、Routerに繋いでおけばPrompt差し替え時にRouterへの再接続だけで済む。接続先にしたい出力をダブルクリックすると自動生成。 | 同じ元写真/プロンプトを複数の編集モデルに流して比較する時に配線を簡潔化。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Output Node** | ツール(Tool)を作るためのノード。ツールに含めたい最終結果ノードに接続すると、キャンバス上部の『Tool』タブが有効になる。 | 背景編集ワークフローをチーム向けツール化する際に必須。 | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Compare Node** | 2つの画像入力を比較。比較方法は『Slider』（左右スライド）と『Toggle』（左上の目アイコンで切替）。ノード左下の『Method』で方法変更。比較した画像のどちらかの出力からワイヤーを引いて次ノードに接続し、出力として使える。 | 元写真と人物除去後/朝の光へのリライト後を比較し、選んだ方を次工程へ流せる。 | [link](https://help.weavy.ai/en/articles/14046860-compare-node) |
| **Compare Node - 比較方式（Slider / Toggle）** | Compare Nodeに画像2枚を接続すると比較オプションが表示される。ノード左下のMethodで方式を切り替える。Toggleモードは左上の目アイコンで2枚を切り替え表示、Sliderモードはスライダーを左右に動かして比較。比較中の画像のどちらかから出力ワイヤーを引いて次のノードへ接続できる。 | 人物除去前後や朝のリライティング前後の差分確認と、良い方を後段へ渡す選別に使える | [link](https://help.weavy.ai/en/articles/14046860-compare-node) |
| **Import Model - Fal / Replicate / CivitAI と、キャンバスへのURL貼り付けでの自動インポート** | Import Modelノードの取り込み元はFal・Replicate・CivitAI。モデルページのURLをキャンバスに直接貼り付けると自動でインポートされる（ノードにURLを貼る手動方式もある）。インポートしたモデルのパラメータは右側のパネルに表示される。ノード下部のSave modelで全ワークフローのSavedセクションから使えるようになる。Starter以上のプランで利用可能。 | ドキュメントの標準モデルにない専用の物体除去・リライティング・アングル変更モデルを外部から追加できる | [link](https://help.weavy.ai/en/articles/12265334-importing-models) |
| **Import Node - 対応ファイル形式（Audio / 3D GLB含む）・リンク貼り付け** | Import Nodeはクリックしてアップロード、ドラッグ&ドロップ、ファイルリンクの貼り付けで取り込める。対応形式は画像JPEG/JPG/PNG/HEIC/WEBP、動画MP4/QuickTime、音声MP3/WAV/OGG、3DはGLBのみ。Google DriveやiCloudからの直接アップロードは非対応。3Dモデルのインポートは現在GLBのみ（FAQ）。 | iPhoneで撮ったHEICのオフィス写真をそのまま取り込める。GLB対応は3D背景素材の取り込みに使える | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |
| **Router Node - 出力ハンドルのダブルクリックで作成** | Router Nodeは、ノードの出力をダブルクリックして作成する（ページの記述より。一部は途中で切れている）。1つの入力を複数の出力ノードへ分配し、例えばPromptを差し替えるときに再接続をRouterだけで済ませられる。 | 同じ写真や指示を複数の編集モデルへ一括で配り、差し替えも簡単にできる | [link](https://help.weavy.ai/en/articles/12268300-helpers-overview) |

### Iterators

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Text Iterator（Array ページで言及）** | Array ノードの説明内で、Array の出力先として名前だけが出てくる。このページに詳しい説明はない。 | 高（ユーザーが以前見落とした機能）。詳細は別ページで確認が必要。 | [link](https://help.weavy.ai/en/articles/12268346-datatypes) |
| **Image Iterator Node** | 複数画像をノードにインポートし、同じ生成モデルへ個別ランとして一括送信してバッチ生成。 | 複数のオフィス写真に同じ人物除去/リライト処理を一括適用。 | [link](https://help.weavy.ai/en/articles/12343281-iterators) |
| **Video Iterator Node** | 複数動画を同じ生成モデルへ個別ランとして一括送信しバッチ生成。 | 低（動画素材を扱う場合のみ）。 | [link](https://help.weavy.ai/en/articles/12343281-iterators) |
| **Create Iterator（既存ノードからイテレーター作成）** | 複数結果を持つノードの右上三点メニュー→『Create Iterator』で、その全結果を含むImage/Video Iteratorを新規作成し、次の処理の入力にできる。 | 複数生成した背景候補をまとめて次工程（アップスケール・リライト等）に流せる。 | [link](https://help.weavy.ai/en/articles/14688156-creating-iterators-from-existing-node) |
| **CSV to Text Iterator** | CSV をキャンバスにドロップし、列を選んで Import を押すと、その列の値を入れた Text Iterator が作られる。 | 高: 時間帯、照明、アングルなどのプロンプト違いを CSV で管理し、まとめて実行できる。 | [link](https://help.weavy.ai/en/articles/15068263-new-figma-weave-delights-3) |

### エディタ操作

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Saved section - Saved Models** | 左パネルの Saved セクション。カスタム設定をしたモデルを名前付きプリセットとして保存する（以前の My Models の置き換え）。キャンバスで設定してから、名前と説明（任意）を付けて保存。ワークスペース全員で共有され、どのキャンバスにもドラッグできる。 | 中〜高。設定済みの画像編集モデルを使い回せる。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Saved section - Saved Nodes** | カスタマイズしたツールノードをプリセットとして保存し、Saved セクションからドラッグして再利用する。 | 中。調整済みの Levels・Color Correction・Gen Effect などを再利用できる。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Saved section - Saved Groups** | 2つ以上のノードを選び、右クリック → Save group。名前・説明（任意）・代表画像を付ける。サムネイルはグループ自体か、ワークフロー全体のキャプチャから選べる。Saved セクションからどのキャンバスにもドラッグできる。 | 高。「人物除去 → 照明変更 → 合成」の処理一式をまとめて再利用できる。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Saved section - Edit/Delete & right-click access** | Saved セクションのヘッダーにある鉛筆アイコンで編集モードに入り、名前・説明の変更や削除ができる。保存したものは左パネルを開かずに、キャンバスの右クリックメニューの Saved からも使える。 | 中。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Node search via right-click** | キャンバスで右クリックしてノードを検索して追加できる（Gen Effect ページに記載）。 | 低〜中（操作の効率化）。 | [link](https://help.weavy.ai/en/articles/16118602-gen-effect-node) |
| **Sticky Notes** | キャンバス上にメモを置く機能。下部のActionsバーから取り出し、クリックした位置に配置。選択して右クリックのコンテキストメニューで色変更・文字サイズ変更。 | ワークフロー内の手順説明やチーム向け注記。 | [link](https://help.weavy.ai/en/articles/14046539-sticky-notes) |
| **Unpack（結果の展開）** | 同一ノードで生成した複数結果はノード内に保持され、表示モードを単一結果／全結果／（イテレーター使用時）特定バッチに切替可能。結果ノード右側の三点→『Unpack』で全結果を個別ノードとしてグループに展開。 | 良い候補だけを個別に取り出して後続編集。 | [link](https://help.weavy.ai/en/articles/14688070-unpack-a-node) |
| **Node basics（入力/出力・接続・追加方法）** | ノードは入力（左）と出力（右）を持つ関数。同種データ同士（テキスト→テキスト等）を出力ハンドルから入力ハンドルへドラッグして接続。追加方法: 左メニュー閲覧/検索、キャンバスでTabキー→検索、右クリックで全ノードメニュー→タイプ検索。ノード選択で右パネルにパラメータ（アスペクト比、プロンプト追従度などモデル固有設定）。 | 基本操作。 | [link](https://help.weavy.ai/en/articles/12292386-understanding-nodes) |
| **Generative AI Nodes / Non-Generative Nodes** | 生成系ノードは『Run』ボタンがあり生成ごとにクレジット消費。非生成系（painter、blur、multi-layer compositionなどの手動入力ツール、prompt concatenatorなど）はクレジット不要。 | painter(マスク描画)、blur、multi-layer compositionは人物除去・合成工程で活用可能（詳細は別記事要確認）。 | [link](https://help.weavy.ai/en/articles/12292386-understanding-nodes) |
| **Node Color Guide** | ノード色: 緑=Image、紫=Text、赤=Video、紫=LoRA、青=Array/List/3D、白=複数入力オプション、ライム=Mask。 | Mask型データ（ライム）が存在＝マスク入力を扱うインペイント系に接続可能と分かる。 | [link](https://help.weavy.ai/en/articles/12292386-understanding-nodes) |
| **Media import (drag & drop / Import Node)** | ファイルをキャンバスにドラッグ&ドロップするか Import Node で取り込む。複数ファイルをドラッグ&ドロップすると別々のアイテムになり、Import Node を使うと全ファイルが同じノードにまとまる。Cmd+I でもファイルを取り込める。 | 高: オフィス写真をまとめて1つの Import Node に入れれば、同じ編集チェーンにバッチで流す起点にできる。 | [link](https://help.weavy.ai/en/articles/14653652-working-with-media) |
| **Media sorting (name / date added)** | ソートアイコンから、ノード内のメディアを名前順または追加日順で並べ替えられる。 | 中: 素材写真やバリエーションが多いときに整理しやすい。 | [link](https://help.weavy.ai/en/articles/14653652-working-with-media) |
| **Media node display: single / all (gallery) toggle** | 複数メディアを持つノード(Import Node や GenAI ノード)では、1件ずつの表示(矢印で切替)と、全件のギャラリー表示を切り替えられる。iterator 使用時は特定のバッチだけを表示するモードもある。 | 中: 複数の生成候補(リライト、アングル違いなど)を見比べるのに使える。 | [link](https://help.weavy.ai/en/articles/14653652-working-with-media) |
| **Gallery view (full screen)** | メディアノード右下のギャラリーアイコンをクリック、またはノードにホバーして Space キーを押すと、出力を全画面で表示できる。 | 中: 背景プレートの消し残しや破綻を細かく確認するのに使える。 | [link](https://help.weavy.ai/en/articles/12292408-media-gallery) |
| **Generation History (Show info)** | ギャラリー表示で「Show info」を押すと、生成時のプロンプト、パラメータと設定、seed 番号などの技術情報が見られる。 | 高: うまくいった物体除去や朝光リライトの prompt と seed を記録して再現するのに使える。 | [link](https://help.weavy.ai/en/articles/12292408-media-gallery) |
| **Download media (current / all in node)** | ノード右上の三点メニューから、表示中のファイル1件、またはノード内の全ファイルをダウンロードできる。 | 中: 完成した背景プレートを合成作業用に書き出せる。 | [link](https://help.weavy.ai/en/articles/14654565-downloading-media) |
| **Download All (group / selection)** | グループ範囲を右クリックして Download All を選ぶとグループ内の全ファイルを一括ダウンロードできる。選択ボックスで複数ノードを選び、右クリックの Download All でも一括ダウンロードできる。 | 中: 複数の背景バリエーションをまとめて書き出せる。 | [link](https://help.weavy.ai/en/articles/14654565-downloading-media) |
| **Remove Current Generation / Remove All Other Generations** | 三点メニューから、選択中のファイルをノードから削除(Remove Current Generation)するか、選択中以外をすべて削除(Remove All Other Generations)できる。 | 中: 採用する結果だけを残し、後段ノードに渡すものを絞れる。 | [link](https://help.weavy.ai/en/articles/12968045-removing-a-file-from-a-node) |
| **Resizing a text node** | テキストノードの端をドラッグしてサイズを変え、表示領域を広げられる。 | 低 | [link](https://help.weavy.ai/en/articles/14654816-resizing-a-text-node) |
| **Canvas navigation (Hand tool / pan / zoom)** | H キーまたはツールバーで Hand tool に切り替え、ドラッグやスクロールでパンする。Cmd/Ctrl を押しながらホイールで拡大縮小でき、トラックパッドではピンチで拡大縮小できる。V と H で Select tool と Hand tool を切り替える。 | 低 | [link](https://help.weavy.ai/en/articles/12292356-navigating-the-canvas) |
| **Group / Ungroup nodes** | Cmd/Ctrl+G または右クリックの Group Selection でグループ化する。グループごと移動でき、内部のノードを動かすとグループが自動で広がる。右クリックで Resize to Fit、Title Size、Color、Ungroup が使える。タイトルはクリックして編集する。ノードの三点メニューの Remove from Group でグループから外せる。 | 中: 物体除去、リライト、アングル変更の工程ごとにまとめて整理できる。グループは Saved Groups や Download All の単位にもなる。 | [link](https://help.weavy.ai/en/articles/13560959-group-and-ungroup-nodes) |
| **Connecting edges/wires** | 入力または出力からワイヤーをドラッグして接続する。出力からキャンバス上で離すと、新しいノードを選ぶメニューが出る。既存ノードに落とすと、型が合う入力(text→text、image→image)へ順番に自動接続する。合う入力がなければ接続しない。複数入力に対応したノードでは、接続するたびに入力スロットが自動で増える。 | 中: 複数の参照画像を1つのモデルに入れるとき(人物と背景など)に関係する。 | [link](https://help.weavy.ai/en/articles/14688276-connecting-edges-wires) |
| **Deleting edges/wires** | 右クリックでワイヤーを選び、Delete キーかダブルクリックで削除する。選択ボックスで複数のワイヤーを選んでまとめて Delete もできる。 | 低 | [link](https://help.weavy.ai/en/articles/14655207-deleting-edges-wires) |
| **Keyboard shortcuts** | Tab: ノードメニュー / Cmd/Ctrl+C: コピー / Cmd/Ctrl+X: カット / Cmd/Ctrl+V: ペースト / Cmd/Ctrl+D: 複製 / Cmd/Ctrl+Z: 元に戻す / Cmd/Ctrl+Shift+Z: やり直し / Cmd/Ctrl+P: Prompt ノード作成 / ワイヤーをドラッグ中に Option/Alt を押す: ドロップ時にノード候補を出して自動接続 / V・H: Select・Hand 切替 / Cmd+I: ファイル取り込み。 | 中: ワークフローを速く組める。 | [link](https://help.weavy.ai/en/articles/14688389-keyboard-shortcuts) |
| **Unpack a node** | 三点メニューの Unpack で、1つのノードにまとまった複数の結果を、個別ノードとしてグループ内に展開する。 | 高: 生成候補を1枚ずつ別ノードにして、別々の後処理(アングル変更や合成)に回せる。 | [link](https://help.weavy.ai/en/articles/14878372-new-figma-weave-delights-2) |
| **Delete Node and Maintain Flow (Shift+Delete)** | ノードを選んで Shift+Delete を押すと、ノードだけを消し、前後の接続はつないだまま残す。 | 中: 工程を外して比べる(リライトなしで試すなど)のが簡単になる。 | [link](https://help.weavy.ai/en/articles/14878372-new-figma-weave-delights-2) |
| **Duplicate with Connections** | 選択ボックスで選んで Cmd/Ctrl+Shift+D を押す、または Alt を押しながらドラッグすると、接続を保ったまま複製できる。 | 高: 同じ処理チェーンを別の写真や別の設定用に丸ごと複製できる。 | [link](https://help.weavy.ai/en/articles/15068263-new-figma-weave-delights-3) |
| **Handpick Node Selection (Shift+click)** | ノードをクリックで選び、Shift+クリックで選択に追加していく。 | 低 | [link](https://help.weavy.ai/en/articles/15068263-new-figma-weave-delights-3) |
| **Multi-Connect Selection** | 複数のノードを選び、そのうち1つから edge をドラッグして対象に落とすと、選んだノードすべてが一度に接続される。 | 中: 複数の画像を1つのモデルの入力にまとめてつなげる。 | [link](https://help.weavy.ai/en/articles/15263628-new-figma-weave-delights-4) |
| **Smart Edge Dragging (Shift+drag hover)** | Shift を押しながら edge をドラッグし、対象ノードの上をなぞると次々に接続される。 | 中: 1つのプロンプトを複数のモデルにすばやく配れる。 | [link](https://help.weavy.ai/en/articles/15263628-new-figma-weave-delights-4) |
| **Prompt Node from Handle** | ノードの text handle をダブルクリックすると、接続済みの Prompt ノードがすぐ横に作られる。 | 中 | [link](https://help.weavy.ai/en/articles/15263628-new-figma-weave-delights-4) |
| **Set as cover image（カバー画像／サムネイル）** | キャンバス上の任意の画像を右クリック→「Set as cover image」でファイルのサムネイルに設定。Compositorノードの出力を使う場合はPreviewノードを接続し、Previewノードからカバー画像を設定する。 | 低（ただしCompositor出力をPreviewノード経由で扱うという仕様は参考になる） | [link](https://help.weavy.ai/en/articles/12943508-creating-or-changing-a-cover-image-thumbnail) |
| **Node lock/unlock（ノードのロック）** | ノード右上の「...」からロック／アンロック。ロックした入力ノードはTool画面で非表示。三点の横の鍵アイコンで状態確認。 | 中：Tool化時に固定プロンプト（例：「人物を消す」指示）を隠し、ユーザーには画像入力だけ見せられる | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Mandatory inputs（星マーク）** | 各ノードには入力・出力接続がある。入力に星マークがあればモデル実行に必須の入力。全必須入力を接続しないと実行不可または正しく動かない。 | 高：画像編集モデルノードで必須の画像／プロンプト入力を見落とさないため | [link](https://help.weavy.ai/en/articles/12343730-how-can-i-know-which-inputs-are-mandatory-for-a-model-to-run) |
| **Export Audit Trail** | 生成アセットの監査証跡（プロンプト・入力など）をスプレッドシートで書き出す機能。1アセット1行で、ワークフロー/ワークスペース/ノード名とID、ファイル名・メディア種別・サイズ、モデル・プロンプト・タイムスタンプ、親アセット/親ノード（Lineage）を含む。ノードの三点メニュー > Download > Audit Trail（Export current / Export all）、ワークフロー内のWeaveアイコン > Export audit trail、My Files/Workspace Filesのカード右クリックから実行。Enterpriseのワークスペース管理者とワークフロー所有者が対象。 | どの写真をどのモデル・プロンプトで加工したかを記録として残せる。背景素材の出所管理に有用 | [link](https://help.weavy.ai/en/articles/16912146-export-audit-trail) |
| **Node Properties パネル / Run ボタン / TAB検索** | ノードを選択すると右側パネルにアスペクト比やprompt adherenceなどモデル固有のパラメータが表示され、そこで調整する。生成モデルは必須入力を接続してからノードのRunボタンで実行する。TABキーでノード検索（例：Import Model）ができる。カラーガイドでは青＝Array/List/3D、白＝複数入力オプション、ライム＝Maskと示されている。 | 編集モデルの詳細パラメータは右パネルで調整するという基本操作 | [link](https://help.weavy.ai/en/articles/12292386-understanding-nodes) |
| **Media Gallery - Spaceキーでフルスクリーン表示** | メディアノードにホバーしてSpaceキーを押すと、ギャラリービュー（フルスクリーン）が開く（ギャラリーアイコンのクリックと同じ）。 | 加工結果の細部をすばやく拡大確認できる | [link](https://help.weavy.ai/en/articles/12292408-media-gallery) |
| **Sticky Notes - Actions barからの追加・色・文字サイズ** | 付箋はキャンバス下部のActions barから取って配置する。右クリックメニューで色の変更と文字サイズの調整ができる。 | 低（ワークフロー内の注記用） | [link](https://help.weavy.ai/en/articles/14046539-sticky-notes) |

### Saved・バージョン・ワークフロー

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Saved section: Saved Models** | 設定済みのモデルを名前と説明(任意)付きのプリセットとして保存する(以前の My Models を置き換えた機能)。ワークスペース内で共有され、どのキャンバスにもドラッグで置ける。 | 高: 「朝光リライト」や「人物除去」用に調整したモデル設定を保存して使い回せる。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Saved section: Saved Nodes** | カスタマイズした tool ノードをプリセットとして保存し、別のワークフローにドラッグで再利用する。 | 中 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Saved section: Saved Groups** | 2つ以上のノードを選び、右クリックの Save group で保存する。名前、説明(任意)、代表画像を付けられる。サムネイルはグループかワークフロー全体のキャプチャから選ぶ。ヘッダーの鉛筆アイコンで編集・削除し、キャンバスの右クリックメニュー Saved からも呼び出せる。 | 高: 「除去→リライト→アングル変更」の処理チェーンを部品として再利用できる。 | [link](https://help.weavy.ai/en/articles/15495911-using-the-saved-section) |
| **Version History** | Weave アイコンから Version History を開く。自動保存された過去のバージョンが右パネルに並び、Restore で今のワークフローを戻すか、Duplicate で別のコピーを作る。 | 中: ワークフローを試行錯誤しても元に戻せる。 | [link](https://help.weavy.ai/en/articles/16110597-version-history) |
| **Consistent character workflow example** | 一貫したキャラクター生成には明確なプロンプトと良い入力画像が必要と説明し、例のワークフローを提示：https://app.weavy.ai/flow/u1BtK17FN8BnTgVlmnW1 | 中：同一人物を複数背景に合成する場合の参考 | [link](https://help.weavy.ai/en/articles/12344493-how-can-i-create-a-consistent-character-on-figma-weave) |

### ツール化・共有・公開

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Tools（旧Design Apps）** | ワークフローを共有可能なカスタムツール化。Output Node接続でToolタブ解放。入力を持たないノード（Prompt、Import Image等）がツールの属性になる。ノード右上三点で lock/unlock して属性を非表示に（ロックアイコンで状態確認）。『Create tool』で名前・説明・サムネイルを設定、専用ビューで公開。『Update tool』で変更を反映。 | 『写真を入れると人物除去＋朝の光の背景が出る』ツールを社内配布可能。 | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Share tool** | 右上『Share tool』で招待、リンクコピー、ワークフローへ戻る。アクセス範囲: 招待者のみ／ワークスペース全員／リンクを知る全員。ワークフロー共有（キャンバスのShare）とは別。共有相手はツールモード、作成者は常に編集モード。 | チームへの配布。 | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Publish to Figma Community** | 共有モーダル下部から公開。名前・説明・サブカテゴリ・タグ・アイコン・画像を設定しPublish。未検証モデルを使うツールは公開不可。Figma Design上で実行できるのは画像/ベクター出力のみ。Starter/Pro/Max/Teamプランで利用可能。 | 低（社内用途なら不要）。Figma内でツール実行する場合の制約として参考。 | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Tool Version Management** | Create/Updateごとに名前・日時付きバージョンを自動保存。Update tool横に現在バージョン表示、日付クリックで過去版一覧から読み込み。過去版は編集不可だが閲覧・共有可。 | ツール改修時のロールバック確認。 | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Share（ワークフロー共有）** | 右上「Share」ボタン。権限：Only people with access / Anyone in your workspace / Anyone with the link。メールアドレスで個別招待可。Read-Only共有（相手は複製可）またはOwnerとして共有（ワークフローは相手のワークスペースへ移り、自分はRead-Onlyになる）。 | 低（チーム共有用） | [link](https://help.weavy.ai/en/articles/12944804-sharing-files) |
| **Change Owner** | ファイルを右クリック→「Change Owner」→ドロップダウンからオーナー選択→「Change Owner」ボタン。 | 低 | [link](https://help.weavy.ai/en/articles/12292543-file-collaboration) |
| **Tool template examples** | 複製して試せるTool例：https://app.weavy.ai/flow/w2XgD044RfY7I0RmzQiF 、https://app.weavy.ai/flow/XvULalxaRR01K0RA1T0Kqx 、チュートリアル動画 https://www.youtube.com/watch?v=aEoHwSdWWWM | 中：Tool構成の参考 | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Sharing Files - 権限レベル / Duplicateで編集** | Shareボタンの権限は『Only people with access』『Anyone in your workspace』『Anyone with the link』の3つで、メールで招待もできる。共有されたファイルを編集するにはDuplicateで自分用のコピーを作る。 | 低（チームでワークフローを共有する時に使う） | [link](https://help.weavy.ai/en/articles/12944804-sharing-files) |

### 連携（Figma・MCP・API）

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Figma Node** | Figmaでフレームをコピーし、Weaveに貼り付けて作成（ファイル編集権限が必要、未連携ならSettings > Profile > Linked accountsでFigmaアカウント連携を促される）。ノードの『Add Input』またはサイドパネルInputsの『+』でText/Image入力を追加し、フレーム内レイヤーに接続して内容を置換、Weave内で反映確認。『Connect』で元ファイルまたは新規ファイルに接続すると、Weaveでの変更がFigmaへ自動プッシュ（Figma側にWeaveインジケーター表示）。Figma側の変更は自動同期されず、『Update』で取り込み。 | 生成した背景画像をFigmaの合成用フレームのImageレイヤーに直接流し込める。 | [link](https://help.weavy.ai/en/articles/16440592-figma-node) |
| **Figma MCP: Weave tools/models from external agents** | Figma MCP server を通じて、外部エージェントから次の操作ができる: Weave tool の一覧、必要な入力の確認、ファイル(画像、動画、音声、3D)のアップロード、tool の実行、model の直接実行(システムモデルのみ。インポートしたモデルは不可)、進捗の確認、キャンセル。Weave の credits を使い、実行前にコストを確認する。ワークフローの作成・編集はまだできない。Starter/Pro/Team/Enterprise プランが対象。Settings > Profile > Linked accounts で Figma アカウントを連携し、対象はアクティブなワークスペースに限られる。 | 高: 作った背景生成 tool を Claude などのエージェントから大量の写真にバッチ実行できる(このセッションの mcp__plugin_figma_figma__weave_* ツールが該当)。 | [link](https://help.weavy.ai/en/articles/16202764-running-weave-tools-and-models-from-external-agents-mcp) |
| **Publish to Community（ワークフロー公開）** | Shareモーダル下部「Publish to Community」で、名前・説明・サブカテゴリ・タグ・画像を設定しFigma Community（figma.com/community/ai-workflows）へ公開。他ユーザーが発見・複製可能。 | 中：逆にFigma Communityの公開AIワークフローから画像編集系を探して複製できる | [link](https://help.weavy.ai/en/articles/15624624-publish-weave-workflows-to-the-figma-community) |
| **Publish tool to Figma Community** | Share toolモーダルから公開。名前・説明・サブカテゴリ・タグ・アイコン・画像を設定。unverifiedモデルを使うToolは公開不可。Figma Design上で実行できるのは画像またはベクター出力のみ（動画・3D出力は公開可だがキャンバスでは動かない）。Starter/Pro/Max/Teamプランで利用可。 | 中：画像出力Toolなら社内のFigma Designから直接使える | [link](https://help.weavy.ai/en/articles/12267755-tools) |
| **Weave tools in Figma** | Config 2026で発表。Figma Designキャンバス上で画像を選択→Toolを選び入力設定→Figmaを離れずに生成。 | 中〜高：Figma上の写真素材に対し、Weaveで作った画像編集Toolを直接適用できる | [link](https://help.weavy.ai/en/articles/15623550-what-s-new-from-config-2026) |
| **Weave API** | 自社アプリやワークフローからFigma Weaveの生成機能を呼び出せるAPI。Weave Enterprise契約者専用。ワークスペース管理者がSettings > API Tokensでトークンを発行する（ワークスペース単位、名前と有効期限を設定、シークレットは一度しか表示されない）。初回はWeaveとFigmaのアカウント連携とFigmaプランの選択が必要。API経由の実行は既存のWeaveクレジットプールから現行レートで消費される。 | オフィス写真の背景加工ワークフローを社内システムから一括実行・自動化できる（Enterprise限定） | [link](https://help.weavy.ai/en/articles/17239354-weave-api) |

### ダッシュボード

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Create new file** | 画面左上の「Create new file」ボタンで新規Weaveファイル（ワークフロー）を作成。 | 低（新規ワークフロー作成の起点） | [link](https://help.weavy.ai/en/articles/12292303-creating-files) |
| **Duplicate（ファイル複製）** | 他人が作成したWeaveファイルを開き、右上の「Duplicate」で自分の編集可能コピーをワークスペースに作成。共有ファイルを編集する唯一の方法でもある。 | 中：テンプレートや公開ワークフロー（例：consistent character、Toolテンプレート）を複製して画像編集用に改造できる | [link](https://help.weavy.ai/en/articles/12292303-creating-files) |
| **New Folder / Move（フォルダ作成・整理）** | ワークスペースの空白を右クリック→「New Folder」。ファイルをドラッグでフォルダへ移動、または右クリック→「Move」で移動先を選択。 | 低（オブジェクト除去／リライト／アングル変更などの用途別整理に便利） | [link](https://help.weavy.ai/en/articles/12943563-creating-and-arranging-folders) |
| **Workspace Files（Team Plan）** | Team Planでサイドバーの「Workspace Files」タブからチームメンバー全員のワークフロー/ファイルを一覧。Read-Onlyで、オーナー許可なく編集不可。 | 低（チームの既存ワークフロー参照に有用） | [link](https://help.weavy.ai/en/articles/12292543-file-collaboration) |
| **Delete / Archive / Restore（ワークフローのゴミ箱）** | ワークフローを右クリック→Deleteで「Archive」へ移動。30日間保持後に自動削除。Archiveで選択→Restoreで復元。 | 低 | [link](https://help.weavy.ai/en/articles/14688405-workflow-trash) |

### 設定・アカウント・クレジット

| 機能 | 説明 | 今回の作業での使い道 | 出典 |
|---|---|---|---|
| **Enterprise Model Management** | Enterprise管理者向け。名前→Settings→Model Managementでモデル一覧と検証状態を表示、『Approved』で許可/制限、Filters（Admin Approval/Status/Type）。Settingsで『Auto-approve new verified models』『Notify about new verified models』。Fal/Replicateのモデルインポート制御は別記事（Enterprise Model Import Controls）。 | 低（管理者設定）。 | [link](https://help.weavy.ai/en/articles/12792774-enterprise-model-management) |
| **Preferences** | 左上の Weave アイコンから Preferences を開き、各オプションをオン/オフする(このページには個別の項目名は書かれていない)。 | 低 | [link](https://help.weavy.ai/en/articles/13560649-preferences-settings) |
| **Wire Style (Elbow / Line / Bezier)** | Preferences > Wire Style で、ワイヤーの見た目を Elbow、Line、Bezier から選ぶ。すべてのワークフローに適用される。 | 低 | [link](https://help.weavy.ai/en/articles/14047607-changing-wire-styles) |
| **Switching Workspaces** | 左上の名前をクリックし、矢印を押してワークスペース(チームと個人)を切り替える。 | 低: ただし MCP 実行はアクティブなワークスペースが対象なので注意が必要。 | [link](https://help.weavy.ai/en/articles/12292496-switching-workspaces) |
| **Custom Fonts（カスタムフォントアップロード）** | 有料プランで利用可。左上の名前→Settings→Fonts→「+ Add」で.TTF/.OTF/可変フォントをアップロード（スタイルごと）。Team/Enterpriseはワークスペース管理者のみ管理可。Compositorノードのテキストレイヤーのフォントドロップダウンから検索・使用。削除時はデフォルトフォントにフォールバックし、次回開く時に置換フォント選択を促す。ワークスペース外へ共有／複製しても引き継がれないが、Toolとしてはフォント適用状態で実行可能。 | 低〜中：合成画像にブランドフォントでテキストを入れる場合に有用 | [link](https://help.weavy.ai/en/articles/12343717-uploading-custom-fonts) |
| **Import file size limit** | インポート画像の上限は一般に1GB、動画は20GB。モデルによって大きな高解像度ファイルを受け付けないため、生成できない場合は入力画像を縮小すると解決することが多い。 | 高：高解像度のオフィス写真でモデルが失敗する場合はリサイズが必要 | [link](https://help.weavy.ai/en/articles/12414427-what-is-the-size-limit-for-imported-files) |
| **Figma Weave FAQ（アカウント・クレジット）** | WeavyはFigmaに買収されFigma Weaveに。app.weavy.aiで従来通りログイン可。FigmaとWeaveのクレジット・プランは別々で相互利用不可。データ／PIIはプラットフォーム間で共有されない。Collective、Discord、Office Hoursは継続。 | 低 | [link](https://help.weavy.ai/en/articles/12692387-figma-weave-faq) |
| **Credit Usage Log（クレジット使用履歴のダウンロード）** | 名前 > Settings > Workspace Settings > Credits > Download Credits Usage Historyから、期間を指定してクレジット使用ログをダウンロードできる。 | 低（コスト確認用） | [link](https://help.weavy.ai/en/articles/13751776-credit-usage-log) |
| **Figma Weave Credit System（モデル単価の確認方法・トップアップ）** | モデルノードをクリックすると画面右上の*の横にクレジット単価が表示される。左のToolboxでモデル名にホバーしても確認できる。秒数や解像度などパラメータで価格が変わるモデルあり。トップアップは$10で1,000クレジット（Starter）/1,200クレジット（Pro・Max・Team）。トップアップ分は1年間有効。ロールオーバーはPro・Teamが最大3ヶ月、Maxが最大4ヶ月、Starterは毎月リセット。 | 編集モデルを選ぶときに、解像度とコストのトレードオフを比較できる | [link](https://help.weavy.ai/en/articles/12267166-figma-weave-credit-system) |
| **Plans（Free / Starter / Professional / Max / Team / Enterprise）** | Freeは月150クレジット・ワークフロー5件まで。動画モデル、インポートモデル、ワークフロー共有、カスタムフォント、ツール公開、ワークフロー履歴は有料プランのみ。Starterは月1,500、Professionalは月4,000、Maxは月10,000、Teamは1ユーザーあたり月4,500クレジット。Teamは共有クレジットプール・ワークスペースファイル共有・メンバー管理付き。EnterpriseはTeamの内容に加え、カスタムクレジット割当とWeave APIが使える。 | Import Model・動画モデル・Version Historyを使うには有料プランが必要という前提条件 | [link](https://help.weavy.ai/en/articles/12267070-plans) |
| **Enterprise Model Import Controls** | Enterpriseワークスペースは既定でFal/Replicateからのモデルインポートが無効。Model Management > Settings > Enable Imported Modelsで有効化できる。メンバーがインポートすると承認リクエストになり、管理者にメールとツール内で通知される。管理者はApprove/Rejectを選び、矢印で複数のリクエストを切り替えられる。承認・ブロック後のモデルにはUser Requestedタグとモデルページへのリンクが付く。 | Enterprise環境で外部の編集モデルを使いたい場合の申請・承認フロー | [link](https://help.weavy.ai/en/articles/15179921-enterprise-model-import-controls) |
| **Enterprise Model Management - フィルター / 自動承認・通知設定** | Model ManagementダッシュボードのFiltersでAdmin Approval・Status・Typeによる絞り込みができる。Approved列で許可/制限を切り替え、Date Addedで更新日を確認できる。右上のSettingsに『Auto-approve new verified models』（新しい検証済みモデルを自動有効化しメール通知）と『Notify about new verified models』（自動承認がオフのときだけ通知）がある。 | 低（管理者向け） | [link](https://help.weavy.ai/en/articles/12792774-enterprise-model-management) |
| **Browser configuration（ハードウェアアクセラレーション / WebGL）** | 動作が重いときは、ブラウザを最新にし、ハードウェア（グラフィックス）アクセラレーションを有効にして、get.webgl.orgでWebGLを確認する。推奨ブラウザはGoogle Chrome。 | 低（Compositorや3D表示が重い時の対処） | [link](https://help.weavy.ai/en/articles/12449982-how-do-i-configure-my-browser-for-figma-weave) |
| **Billing / Subscription管理（Invoice, Billing details, Cancel, Refund, Sign out, Team seats）** | 請求書と請求履歴、請求情報の管理、サブスクリプションの解約・返金、サインアウト、席が足りない時のユーザー招待、ユーザーの追加/削除に関するヘルプ記事がある（今回は見出しのみ確認し、本文は未読）。 | 低 | [link](https://help.weavy.ai/en/articles/12792443-invoice-management-and-billing-history) |
| **Tutorials（YouTubeプレイリスト）** | 公式チュートリアルはすべてYouTubeのプレイリストにまとまっている。 | 低（使い方の参考） | [link](https://help.weavy.ai/en/articles/12344482-where-can-i-find-your-tutorials) |

## 4. モデル一覧（ヘルプのモデル比較ページより）

> クレジットは比較ページに載っていた値です。最新の値は、ノードをクリックしたとき画面右上に表示される単価で確認してください。

### 3D

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **World Labs（Gaussian Splat）** | 画像・動画を、動き回れる 3D シーン（Gaussian Splat）に変える。入力は画像・プロンプト・動画のいずれか1つ以上。画像は最大5枚で、複数枚ほどシーンを制御しやすい。モデル: Plus（高精細・高精度）、Mini（低コスト・試行向け）。点の集まりなので近くや特定の角度では粗く見えるが、画像モデルでレンダリングすれば最終結果には残らない。 | 高。会議室の写真から 3D シーンを作り、別のカメラアングルの背景を作れる。 |
| **World Labs - Camera controls** | Orbit（既定。固定点の周りを回る）と Fly（向いている方向に移動。W/S で前後、A/D で左右、E で上、Q で下、マウスで見回す）。W/A/S/D で自動的に Fly、ドラッグ開始で Orbit に戻る。ノードの Camera Mode トグルでも切り替え可。中ボタンドラッグでパン。Field of View（画角）と Dimensions（出力の幅・高さ。縦横比固定のオプションあり）。Reset で Camera Mode・Field of View・Dimensions を既定値に戻す。鍵アイコンでこの3つをロック。 | 高。会議室の視点・画角・出力サイズを正確に決められる。 |
| **World Labs - Outputs / Rendering** | 出力は2つ: 動き回れる 3D ワールドと、現在のカメラアングルからレンダリングした画像。決めたアングルのレンダリング画像を、スタイルやライティングを書いたプロンプトと一緒に画像モデルに入れて最終結果を作る。プロンプトだけでカメラを制御するより、先に構図を固められる。 | 高。アングルを固めた後に画像モデルで朝の光などに仕上げる流れに直結する。 |
| **Gaussian Splat - .ply import/export** | Gaussian Splat のシーンは .ply 形式。.ply を読み込んで既存シーンを見て動き回れる。Weave で作ったシーンを書き出して他で使える。 | 中。作った会議室の 3D シーンを保存・再利用できる。 |
| **Sam 3D Objects** | 必須: Image, Prompt。クレジット: 3。 | 低。 |
| **Rodin / Rodin V2** | 必須: Image。任意: Prompt。クレジット: Rodin 48 / V2 36。追加: Rodin=Materials, T pose mode / V2=Materials, Quality Mesh options。 | 低。 |
| **Trellis 3D V2 / Trellis** | 必須: Image。クレジット: V2 30 / Trellis 2。追加: V2=Topology and Remesh / Trellis=Texture size, Mesh Simplifications。 | 低。 |
| **Meshy V6** | 必須: Image。任意: Texture Prompt, Texture Image。クレジット: 96。追加: Topology and Remesh。 | 低。 |
| **Hunyuan 3D V3 / Hunyuan 3D / Hunyuan 3D V2.1** | V3: 必須 Input Image、任意 Back/Left/Right Image、80、追加 Polygon types。Hunyuan 3D: 必須 Front Image、任意 Back/Left/Right Image、18、追加 Target face number。V2.1: 必須 Image、25、追加 Textured mesh。 | 低。 |

### Edit Image

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **ChatGPT Images 2.0 Edit** | 必須: Prompt, Image。クレジット: 1-37。出力: PNG。サイズ: 1024x1024, 1536x1024, 1024x1536, 2048x2048, 2048x1152, 3840x2160, 2160x3840。複数画像入力: Yes。 | プロンプト指示型編集+複数画像+4K出力。物体除去/再ライティング/人物合成の汎用候補(ページに用途記載はなし)。 |
| **Gemini 3.1 Flash (Nano Banana 2)** | 必須: Prompt。任意: Image。クレジット: 4-18。出力: PNG。比率: 8:1, 4:1, 21:9, 16:9, 5:4, 4:3, 3:2, 1:1, 2:3, 3:4, 4:5, 9:16, 1:4, 1:8, Same as original Image。追加: Enable Web Search。複数画像入力: Yes。 | 元画像と同じ比率で出力でき複数画像入力可。指示型の物体除去・朝の光への変更・参照画像からの人物合成の候補。 |
| **Gemini 3 Pro** | 必須: Prompt。任意: Image。クレジット: 15-30。出力: PNG。比率: 21:9, 16:9, 5:4, 4:3, 3:2, 1:1, 2:3, 3:4, 4:5, 9:16, Same as original Image。追加: Enable Web Search。複数画像入力: Yes。 | 同上(高価格帯)。複数参照の合成候補。 |
| **Seedream V5 Edit** | 必須: Prompt。任意: Image。クレジット: 4。出力: PNG。比率: Custom, 1:1 HD, 1:1, 4:3, 16:9, 3:4, 9:16, 2K, 3K。追加: Enhance Prompt Mode。複数画像入力: Yes。 | 低価格で複数画像入力可。合成・編集候補。 |
| **Seedream V4.5 Edit / Seedream V4 Edit** | V4.5: 必須 Prompt、任意 Image、クレジット4、PNG、比率 1:1, 9:16, 16:9, 4:3, 3:4, Custom, Same as original image、複数画像Yes。V4: 必須 Prompt, Image、クレジット4、PNG、比率 16:9, 1:1, 1:1 HD, 4:3, Custom、複数画像Yes。 | 複数画像入力の編集候補。 |
| **Reve Edit** | 必須: Prompt, Image。クレジット: 4。出力: PNG。比率: Same as original Image。複数画像入力: No。 | 元比率維持の単画像指示編集(物体除去・ライティング変更の候補)。 |
| **Qwen Image Edit 2511** | 必須: Prompt。任意: Image, Negative Prompt, LoRA, LoRA Strength。クレジット: 10。出力: PNG, JPEG, WEBP。比率: 1:1, 1:1 HD, 9:16, 16:9, 4:3, 3:4, Same as original image。追加: LoRA。複数画像入力: Yes。 | LoRA併用可能な複数画像編集。 |
| **Qwen Edit Image Plus** | 必須: Prompt, Image。任意: Negative Prompt。クレジット: 3。出力: PNG。比率: 1:1, 9:16, 16:9, 4:3, 3:4, Same as original image。複数画像入力: Yes。 | 低価格の複数画像編集候補。 |
| **Flux 2 Inpaint Klein 9B** | 必須: Prompt, Image, Mask。任意: Reference Image。クレジット: 10。出力: PNG。比率: Same as original Image。追加: LoRA。複数画像入力: No。 | Maskで範囲指定したインペイント。物体/人物除去の局所修正に適合(Mask必須)。 |
| **Runway Gen-4 Image** | 必須: Prompt。任意: Image。クレジット: 6。出力: PNG。比率: 1:1, 16:9, 9:16, 4:3(表記4:2), 3:4, 21:9。追加: Reference Tags。複数画像入力: Yes。 | Reference Tagsで複数参照画像をプロンプトから参照 → 人物と背景の合成候補。 |
| **Flux Kontext (表記: Klux Kontext)** | 必須: Prompt, Image。クレジット: 3。出力: PNG, JPEG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 9:21, 21:9。複数画像入力: No。 | 低価格の単画像指示編集候補。 |
| **Flux Kontext Multi Image** | 必須: Prompt, Image 1, Image 2。クレジット: 10。出力: PNG, JPEG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 9:21, 21:9, 4:5, 5:4, 1:2, 2:1。複数画像入力: Yes。 | 2枚入力が必須 → 人物画像+背景画像の合成に直結する候補。 |
| **Flux Kontext LoRA** | 必須: Prompt。任意: Image, LoRA, LoRA Weight。クレジット: 12。出力: PNG, JPEG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 9:21, 21:9, 4:5, 5:4。追加: Add multiple LoRA's。複数画像入力: No。 | 中。 |
| **GPT Image 1.5 Edit / GPT Image 1 Edit** | 必須: Prompt, Image。クレジット: 1.5=7, 1=8。出力: PNG。サイズ: 1024x1024, 1536x1024, 1024x1536。複数画像入力: Yes。 | 複数画像入力の指示型編集候補。 |
| **SeedEdit 3.0** | 必須: Prompt, Image。クレジット: 4。出力: PNG。比率: 1:1。複数画像入力: No。 | 1:1固定のため横長の会議室写真には不向きの可能性。 |
| **Gemini 2.0 Flash** | 必須: Prompt, Image。クレジット: 0.1。出力: PNG。比率: 1:1。複数画像入力: Yes。 | 最安。1:1固定。 |
| **Flux 2 Max** | 必須: Prompt。任意: Image。クレジット: 10。出力: (記載なし)。比率: 1:1, 4:3, 16:9, Auto, Custom, HD。複数画像入力: Yes。 | 複数画像入力の編集候補。 |
| **Kolors Virtual Try On** | 必須: Person Image, Garment Image。クレジット: 8。出力: PNG。比率: 1:1。複数画像入力: Yes。 | 人物の服装差し替え用途。 |

### Edit Image (Background)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **SD3 Remove Background / Bria Remove Background** | SD3: 必須 Image、クレジット2。Bria: 必須(表記) Prompt、クレジット0.6。出力: PNG、比率: As Original Image。複数画像入力: No。 | 人物の切り抜き → 背景への合成に直結。 |
| **Replace Background** | 必須: Prompt, Subject Image。任意: Style Reference Image 1。クレジット: 4。出力: PNG。比率: As Original Image。追加: Style。複数画像入力: Yes。 | 人物(被写体)の背景を差し替え → 会議室背景への人物合成候補。 |
| **Bria Replace Background** | 必須: Background Prompt, Image。任意: Reference Image。クレジット: 2。出力: PNG。比率: As Original Image。複数画像入力: Yes。 | 参照画像(=生成済み背景)を使って人物の背景を差し替える候補。 |

### Edit Image (Fill)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **SD3 Content-Aware Fill / Bria Content Aware-Fill** | 必須: Image, Mask。クレジット: SD3=4, Bria=5。出力: PNG。比率: As Original Image。複数画像入力: No。プロンプト不要。 | Mask範囲をプロンプトなしで埋める → オフィス写真からの物体・人物除去に最も直接的。 |

### Edit Image (Inpaint)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Flux Fill Pro** | 必須: Prompt, Image, Mask。クレジット: 6。出力: PNG, JPEG。比率: 1:1。複数画像入力: No。 | Maskインペイント → 物体除去候補。 |
| **Flux Dev LoRA Inpaint** | 必須: Prompt, Image, Mask。任意: LoRA, LoRA Weight。クレジット: 4。出力: PNG, JPEG。比率: 1:1, 4:3, 16:9。追加: Add multiple LoRA's。複数画像入力: No。 | Maskインペイント → 物体除去候補。 |
| **Ideogram V3 Inpaint** | 必須: Prompt, Image, Mask。クレジット: 11。出力: PNG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 4:5, 5:4, 3:1, 1:3, 2:1, 1:2, 10:16, 16:10。追加: Add Multiple Image Inputs, Style。複数画像入力: Yes。 | Mask+複数画像入力 → 除去や局所置換候補。 |
| **Ideogram V2 Inpaint** | 必須: Prompt, Mask。任意: Image, Negative Prompt。クレジット: 10。出力: PNG。比率: 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 16:10, 10:16, 3:1, 1:3。追加: Style。複数画像入力: No。 | Maskインペイント候補。 |
| **SD3 Inpaint / Bria Inpaint** | 必須: Prompt, Image, Mask。任意: Negative Prompt。クレジット: SD3=4, Bria=5。出力: PNG。比率: 1:1。複数画像入力: No。 | Maskインペイント候補。 |

### Edit Image (Outpaint)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Flux Pro Outpaint / SD3 Outpaint** | Flux Pro Outpaint: 必須 Prompt, Image、クレジット6、PNG/JPEG。SD3 Outpaint: 必須 Image、任意 Prompt、クレジット5、PNG。比率はいずれも Outpaint options。複数画像入力: No。 | 背景画像の画角拡張(合成用の余白作り)に使える。 |

### Edit Image (Relighting)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Relight 2.0** | 必須: Prompt, Image。任意: Negative Prompt。クレジット: 10。出力: PNG, JPEG。比率: 1:1, 16:9, 4:3。追加: Denoise, Downscale。複数画像入力: No。 | ライティング変更専用モデル → 朝の光への再ライティングに直結。合成後の人物と背景の光の統一にも可能性。 |

### Edit Image (highlight)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **[用途別まとめ] 編集系モデルの適合(表の入力仕様からの整理)** | ページ自体に用途の推奨記述はないため、入力ノード仕様からの整理。物体/人物除去: SD3 Content-Aware Fill, Bria Content Aware-Fill(Image+Maskのみ), Flux 2 Inpaint Klein 9B, Flux Fill Pro, Flux Dev LoRA Inpaint, Ideogram V3/V2 Inpaint, SD3/Bria Inpaint(Mask必須)、およびプロンプト指示型(Gemini 3.1 Flash, Gemini 3 Pro, ChatGPT Images 2.0 Edit, Reve Edit, Flux Kontext, Qwen系, Seedream系)。再ライティング: Relight 2.0(専用)。カメラアングル変更: Qwen Edit Multiangle(Generate from Imageページ、Camera Control Options)。構図維持の再生成: Flux Depth Pro / Flux Canny Pro。複数画像参照(人物+背景合成): Flux Kontext Multi Image(2枚必須), Runway Gen-4 Image(Reference Tags), Gemini 3.1 Flash/3 Pro, ChatGPT Images 2.0 Edit, Seedream V5/V4.5/V4 Edit, Qwen Image Edit 2511, Qwen Edit Image Plus, GPT Image 1.5/1 Edit, Flux 2 Max, Ideogram V3 Inpaint, Replace Background, Bria Replace Background。背景処理: SD3/Bria Remove Background, Replace Background, Bria Replace Background。画角拡張: Flux Pro Outpaint, SD3 Outpaint。 | ユーザーの3用途(除去・朝の光・アングル変更)+人物合成に直接対応する候補一覧。 |

### Enhance Image

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Topaz Upscale / Topaz Sharpen** | 必須: Image。クレジット: 各19。出力: Upscale=PNG, JPEG / Sharpen=PNG, JPEG, JPG, TIFF, TIF。比率表記: 1:1。 | 編集後背景の高解像度化・シャープ化。 |
| **Recraft Crisp Upscale** | 必須: Image。クレジット: 5。出力: PNG。 | 低価格アップスケール。 |
| **Magnific Skin Enhancer** | 必須: Image。任意: Prompt。クレジット: 18。出力: PNG, JPEG。追加: Skin details。 | 合成人物の肌質改善。 |
| **Magnific Upscale** | 必須: Image。任意: Prompt。クレジット: 12。出力: PNG, JPEG。倍率: 2X, 4X, 8X。追加: Style。 | 仕上げのアップスケール。 |
| **Magnific Precision Upscale / V2** | 必須: Image。クレジット: 各18。出力: PNG。追加: 無印=Details and sharpening / V2=Details and grain。 | 仕上げのアップスケール。 |
| **Enhancor Image Upscale / Enhancor Realistic Skin** | 必須: Image。クレジット: 各36。出力: PNG。比率: As original Input。追加: Upscale=Upscale modes / Realistic Skin=Enhancement Modes, Skin Details。 | 中。 |

### Enhance Video

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Bria Video Upscale / Topaz Video Upscaler / Real-ESRGAN Video Upscaler** | 必須: Video。クレジット: Bria 154 / Topaz 118-176 / Real-ESRGAN 71(2K/4K、MOV with Alphaは非対応)。比率: As Original。 | 低。 |
| **Video Smoother** | 必須: Video。クレジット: 5。追加: Output Video FPS。 | 低。 |

### General

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **(共通注記) Model comparison pages** | 全10ページ共通の冒頭注記: モデルと価格は頻繁に変わるため一覧は古い可能性があり、最新はWeave上で確認するよう記載。各ページは表形式で Model Name / Input mandatory nodes / Optional input nodes / Credit price per run / Output options / Output aspect ratio options / Additional options / Multiple image inputs (ページにより Output duration / Output resolution / Notes) の列を持つ。強み(strengths)を記述している列は Image models ページの「Does it excel in something specific?」のみで、他ページには強みの記述なし。いずれのページにも他のhelp記事へのリンクはなかった。 | モデル選定時は表の入力ノード(Mask/Reference等)・価格・出力比率で判断する必要あり。最新状況はWeave内で要確認。 |

### Generate from Image

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Flux Dev Redux** | 必須: Image。クレジット: 3。出力: PNG, JPEG, WEBP。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 9:21, 21:9, 4:5, 5:4。複数画像: No。 | 画像からのバリエーション生成。 |
| **Flux ControlNet & LoRA** | 必須: Control Image。任意: Prompt, Negative Prompt, LoRA。クレジット: 10。出力: PNG, JPEG。比率: 1:1。注記: LoRAはリンクとして追加する必要あり。 | 構図維持の再生成。 |
| **Flux Canny Pro / Flux Depth Pro** | 必須: Prompt, Control Image。クレジット: 各6。出力: PNG, JPEG。比率: Canny=1:1 / Depth=1:1, 9:16, 16:9, 3:4, 4:3, 3:2, 2:3, 9:21, 21:9, 4:5, 5:4。Depth追加: Add Multiple LoRA's。 | 会議室のエッジ/深度構造を保ったまま時間帯や内装を変えた背景を再生成する用途に可能性。 |
| **Image to Image** | 必須: Prompt, Image。任意: Negative Prompt。クレジット: 10。出力: PNG。比率: 1:1。 | 中。 |
| **Stable Diffusion controlnets** | 必須: Prompt, Control Image。任意: Negative Prompt。クレジット: 1。出力: PNG。比率: 1:1。 | 中。 |
| **Sketch To Image** | 必須: Prompt, Sketch Image。クレジット: 0.1。出力: PNG。比率: 1:1。追加: Type。 | 低。 |

### Generate from Image (Camera angle)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Qwen Edit Multiangle** | 必須: Image。任意: Prompt。クレジット: 4。出力: PNG, JPEG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, Match Input。注記: ツールバーにCamera Control Optionsあり。複数画像: No。 | カメラアングル変更に直結する唯一のモデル。会議室写真の視点変更用。 |

### Generate from Video

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Kling O1 Edit Video / Kling O1 Reference Video to Video / Kling O3 Edit Video** | O1 Edit: 必須 Prompt, Video、任意 Image、147、追加 Keep Audio, Multiple Image inputs。O1 Reference V2V: 必須 Prompt, Video Reference、任意 Image、5s 92/10s 184。O3 Edit: 必須 Prompt, Video、任意 Image、Pro 300/Standard 400、追加 Keep Audio, Elements。 | 低。 |
| **Kling Motion Control** | 必須: Image URL, Video URL。任意: Prompt。クレジット: Pro 80 / Standard 50。長さ: 10s。追加: Keep Audio。 | 低。 |
| **LTX 2 Video to Video** | 必須: Prompt, Video。任意: First Frame, Negative Prompt。クレジット: 30。比率: 16:9。追加: Generate Audio。 | 低。 |
| **Runway Aleph / Runway Act-Two** | Aleph: 必須 Prompt、任意 Image, Negative Prompt、66、720p/580p/480p。Act-Two: 必須 Prompt、任意 First Frame, Negative Prompt、5s 165/10s 330。 | 低。 |
| **Luma Reframe / Luma Modify** | 必須: Prompt。任意: Reframe=Negative Prompt / Modify=First Frame, Negative Prompt。クレジット: Fast 320 / Standard 600。長さ: 8s。追加: Generate Audio。 | 低。 |
| **Wan 2.2 Animate - Replace / Move** | Replace: 必須 Video, Character Image。Move: 必須 Character Image, Driving Video。クレジット: 480p 48 / 580p 72 / 720p 100。 | 低。 |
| **Wan Vace Depth / Pose / Reframe / Outpainting** | Depth/Pose/Reframe: 必須 Prompt、任意 First Frame(Reframeは+Last Frame, Negative Prompt)。Outpainting: 必須 Prompt, Video、任意 Negative Prompt、120、追加 Expand Ratio。 | 低。 |
| **Hunyuan Video to Video** | 必須: Prompt, Video。クレジット: 60。比率: 16:9, 9:16。 | 低。 |

### Image (text-to-image)

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **ChatGPT Images 2.0** | 必須入力: Prompt。クレジット/回: 1-37。出力: PNG。サイズ: 1024x1024, 1536x1024, 1024x1536, 2048x2048, 2048x1152, 3840x2160, 2160x3840。複数画像参照: No。 | 4K(3840x2160)出力可能なので背景素材の新規生成に使える可能性。 |
| **Reve** | 必須: Prompt。任意: Reference Image。クレジット: 4。出力: PNG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, 2:3, 3:2。複数画像参照: Yes。 | 参照画像つき生成で背景の類似生成に利用可能性。 |
| **Higgsfield Image** | 必須: Prompt。任意: Reference Image。クレジット: 21。出力: PNG。サイズ: 1152x2048, 2048x1152, 2048x1536, 1536x2048, 1344x2016, 2016x1344, 960x1696, 1536x1536, 1536x1152, 1696x960, 1152x1536, 1088x1632, 1632x1088。複数参照: No。追加: Different Style Options。 | 中。 |
| **GPT Image 1** | 必須: Prompt。クレジット: 8。出力: PNG, JPEG。サイズ: 1024x1024, 1536x1024, 1024x1536。複数参照: No。追加: Transparent Background。得意分野(ページ記載): Style and Reference Imitation。 | 透過背景出力は合成用素材作成に有用。 |
| **Imagen 4 / Imagen 3 / Imagen 3 Fast** | 必須: Prompt。任意: Negative Prompt。クレジット: Imagen 4=6, Imagen 3=6, Imagen 3 Fast=3。出力: PNG。比率: 1:1, 9:16, 16:9, 3:4, 4:3。複数参照: No。 | 低(画像入力なし)。 |
| **Flux 2 Pro / Flux 2 Flex** | 必須: Prompt。任意: Image。クレジット: Pro=5, Flex=14。出力: PNG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, Custom。複数参照: Yes。 | 複数画像参照可能。参照ベースの背景生成に可能性。 |
| **Flux 2 Dev LoRA** | 必須: Prompt。任意: LoRA, LoRA Weight, Image 1。クレジット: 4。出力: PNG, JPEG。比率: 1:1, 9:16, 16:9, 3:4, 4:3, Custom。複数参照: Yes。 | LoRAで画風/被写体の一貫性を保つ用途。 |
| **Flux 1.1 Ultra / Flux Pro 1.1** | 必須: Prompt。任意: Image。クレジット: Ultra=7, Pro 1.1=5。出力: Ultra=PNG, JPEG / Pro 1.1=PNG, JPEG, WEBP。比率: Ultra=1:1, 21:9, 9:21, 16:9, 9:16, 3:2, 2:3, 4:3, 3:4, 5:4, 4:5 / Pro 1.1=1:1, 16:9, 9:16, 3:2, 2:3, 4:5, 5:4, 3:4, 4:3。複数参照: No。 | 中。 |
| **Flux Fast** | 必須: Prompt。クレジット: 0.4。出力: PNG, JPEG, WEBP。比率: 1:1, 21:9, 9:21, 16:9, 9:16, 3:2, 2:3, 4:3, 3:4, 5:4, 4:5。複数参照: No。 | 低価格の試作用。 |
| **Flux Dev LoRA** | 必須: Prompt。任意: Image, LoRA, LoRA Weight。クレジット: 4。出力: PNG, JPEG。比率: 1:1, 16:9, 9:16, 3:4, 4:3。複数参照: No。追加: Multiple LoRA Input。 | 中。 |
| **Recraft V3** | 必須: Prompt。クレジット: 5。出力: PNG。サイズ: 1024x1024, 1365x1024, 1024x1365, 1820x1024, 1024x1820, 1024x2048, 2048x1024, 1434x1024, 1024x1434, 1024x1280, 1280x1204(表記のまま)。複数参照: No。追加: Baked Styles。 | 低。 |
| **Mystic** | 必須: Prompt。任意: Style Image, Control Image。クレジット: 12。出力: PNG。解像度: 1K, 2K, 4K。複数参照: No。 | Control Imageで構図を固定した背景生成に可能性。 |
| **Ideogram V3** | 必須: Prompt。任意: Negative Prompt, Remix Image, Style Reference。クレジット: 4。出力: PNG。比率: 1:1, 3:4, 9:16, 16:9, 4:3。複数参照: Yes。追加: Different Style Options。 | 中。 |
| **Ideogram V3 Character** | 必須: Prompt。任意: Negative Prompt, Character Reference Image, Mask。クレジット: 15。出力: PNG。比率: 1:1, 3:4, 9:16, 16:9, 4:3。複数参照: Yes。追加: Different Style Options。 | 人物参照+Maskで人物合成用途に可能性。 |
| **Stable Diffusion 3.5** | 必須: Prompt。任意: Image。クレジット: 8。出力: PNG, JPEG, WEBP。比率: 1:1, 21:9, 9:21, 16:9, 9:16, 3:2, 2:3, 4:3, 3:4, 5:4, 4:5。複数参照: No。 | 中。 |
| **Minimax Image 01** | 必須: Prompt。クレジット: 1。出力: PNG。比率: 1:1, 16:9, 9:16, 4:3, 3:4, 2:3, 3:2, 21:9(表記)。複数参照: No。 | 低。 |
| **Bria** | 必須: Prompt。任意: Negative Prompt。クレジット: 6。出力: PNG。比率: 1:1, 16:9, 9:16, 4:3, 3:4, 2:3, 3:2, 4:5, 5:4。複数参照: No。 | 低。 |
| **Dalle 3** | 必須: Prompt。クレジット: 5。出力: PNG。比率: 1:1。複数参照: No。 | 低。 |
| **Luma Photon** | 必須: Prompt。任意: Reference Image, Style Reference, Character Reference image。クレジット: 2。出力: PNG。比率: 1:1, 16:9, 9:16, 3:4, 4:3, 9:21, 21:9。複数参照: Yes。 | 低価格で参照/スタイル/人物参照が可能。 |
| **Nvidia Sana** | 必須: Prompt。任意: Negative Prompt。クレジット: 0.2。出力: PNG。複数参照: No。 | 低。 |
| **Nvidia Consistory** | 必須: Subject Prompt, Scene Prompt 1, Scene Prompt 2, Style Prompt。任意: Additional Scene Prompt, Negative Prompt。クレジット: 5。出力: PNG。比率: 1:1。複数参照: Yes。追加: Subject Tokens。 | 同一被写体を複数シーンで一貫させる用途。 |

### Lip Sync

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Omnihuman V1.5 / Sync 2 Pro / Pixverse Lipsync / Kling AI Avatar Pro** | Omnihuman: 必須 Audio, Image、352。Sync 2 Pro: 必須 Audio, Video、184。Pixverse Lipsync: 必須 Video URL、任意 Audio, Text、300、追加 Voice ID。Kling AI Avatar Pro: 必須 Image, Audio、任意 Prompt、253。出力: MP4。 | 低。 |

### Parameters

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **LoRA strength control (Number node → LoRA1 scale / LoRA2 scale)** | Numberノードを『LoRA1 scale』に接続してLoRA影響度を制御。1でフル強度、弱める場合はNumberノードの『show more』で型を『float』にし0〜1（例0.7）を設定。2本目のLoRAは新しいImport LoRAノードを『LoRA2』に、強度は『LoRA2 scale』へ。 | スタイルの効き具合調整。 |

### Vector

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Vectorizer** | 必須: Image。クレジット: 24。出力: SVG, EPS, PDF, DXF, PNG。 | 低。 |
| **Recraft V3 SVG** | 必須: Prompt。クレジット: 10。出力: PNG(表記)。サイズ: 1024x1024, 1365x1024, 1024x1365, 1024x1536, 1536x1024, 1820x1024, 1024x1820, 1024x2048, 2048x1024, 1434x1024, 1024x1280, 1280x1024, 1024x1707, 1707x1024。 | 低。 |
| **Text To Vector** | 必須: Prompt。任意: Negative Prompt。クレジット: 6。出力: PNG(表記)。比率: 1:1, 3:4, 9:16, 16:9, 4:3, 2:3, 5:4, 3:2, 4:5。 | 低。 |

### Video

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **Seedance 2.0 / Seedance 2.0 Reference** | 必須: Prompt。任意: 2.0=First Frame, Last Frame / Reference版=Reference。クレジット: Fast 4s 116 / 15s 443、Standard 4s 145 / 15s 552(1080pは別価格)。長さ: 4-15s。比率: 16:9, 9:16, 1:1, 21:9, 3:4, 4:3。解像度: 1080p/720p/480p。追加: Generate Audio。 | 低(静止画用途外)。 |
| **Kling 3** | 必須: Prompt。任意: First Frame, Last Frame, Negative Prompt。クレジット: Pro 3s 80 / 15s 440、Standard 3s 60 / 15s 300。長さ: 3-15s。比率: 16:9, 9:16, 1:1。追加: Generate Audio, Multi Shots (with description)。 | 低。 |
| **Seedance V1.5 Pro** | 必須: Prompt。任意: First Frame, Last Frame。クレジット: 25-74。長さ: 4-12s。比率: 16:9, 9:16, 1:1, 21:9, 3:4, 4:3。解像度: 720p/480p。追加: Generate Audio, Camera Fixed。 | 低。 |
| **Wan 2.5 / Wan 2.2** | 必須: Prompt。任意: Image, Negative Prompt。クレジット: 2.5=55, 2.2=66。長さ: Flexible。比率: 16:9, 9:16, 1:1。解像度: 2.5=1080p/720p/480p, 2.2=720p/580p/480p。 | 低。 |
| **Grok Imagine Video** | 必須: Prompt。任意: Image。クレジット: 36-90。長さ: 1-15s。比率: 16:9, 9:16, 1:1, 2:3, 3:2, 3:4, 4:3。解像度: 720p/480p。 | 低。 |
| **Sora 2** | 必須: Prompt。任意: First Frame。クレジット: Normal 96 / Pro 288。長さ: 4s/8s/12s。サイズ: 720x1280, 1280x720, 1024x1792, 1792x1024。 | 低。 |
| **LTX 2 Video** | 必須: Prompt。任意: First Frame。クレジット: Fast 6s 50 / 8s 100 / 10s 200、Pro 6s 70 / 8s 140 / 10s 280。長さ: 6/8/10s。サイズ: 1920x1080, 2560x1440, 3840x2160。 | 低。 |
| **Moonvalley** | 必須: Prompt。任意: First Frame, Negative Prompt。クレジット: 5s 165 / 10s 330。サイズ: 1920x1080, 1080x1920, 1152x1152, 1536x1152, 1152x1536。 | 低。 |
| **Veo 3.1 / Veo 3 (Text to Image表記 / Image to Video)** | Text版: 必須 Prompt、任意 Negative Prompt、比率16:9/9:16/1:1。Image to Video版: 必須 Prompt(+3.1はFirst Frame必須)、任意 First Frame/Last Frame/Negative Prompt、解像度720p/1080p。クレジット: Fast 120 / Standard 320。長さ: 8s。追加: Generate Audio。 | 低。 |
| **Veo 2** | 必須: Prompt。任意: First Frame。クレジット: 5s 300 / 8s 400。比率: 16:9, 9:16。 | 低。 |
| **Seedance V1.0** | 必須: Prompt。任意: First Frame。クレジット: Lite 5s 18 / 10s 36、Pro 5s 88 / 10s 176。比率: 16:9。 | 低。 |
| **Pixverse V4.5** | 必須: Prompt。任意: First Frame, Last Frame, Negative Prompt。クレジット: 5s 60 / 10s 90。比率: 16:9, 9:16, 1:1。解像度: 1080p/720p/540p/360p。追加: Sound Effect, Style。 | 低。 |
| **Runway Gen-4.5 / Gen-4 Turbo / Gen-4 / Gen-3** | Gen-4.5: 必須 First Frame, Prompt、5s 70/8s 112/10s 140。Gen-4 Turbo: 必須 First Frame、任意 Prompt、5s 30/10s 60。Gen-4: 必須 First Frame、任意 Prompt、2s-10s (2s 28〜10s 140)。Gen-3: 必須 First Frame、任意 Last Frame/Prompt、5s 30/10s 60、1280x768/768x1280。 | 低。 |
| **Kling 1.6 / Kling Video** | Kling 1.6: 必須 Prompt、任意 First Frame, Last Frame, Negative Prompt, Reference Image、Standard 5s 18〜Pro 10s 75、追加 Add multiple Image Reference inputs。Kling Video: 必須 Prompt、任意 First Frame、2.1 Standard/Pro/Master, 2.5 Turbo Pro, 2.6 Pro の価格帯あり(5s 25〜)。比率 16:9/9:16/1:1。 | 低。 |
| **Kling O1 / 2.5 / 2.1 First & Last Frame** | 必須: Prompt, First Frame。任意: Last Frame, Negative Prompt。クレジット: O1 5s 56/10s 112、2.5 5s 35/10s 70、2.1 5s 45/10s 90。比率: 16:9。 | 低。 |
| **Luma Ray 2 / Luma Ray 2 Flash** | 必須: Prompt。任意: First Frame, Last Frame。クレジット: Ray 2 5s 108/9s 194、Flash 5s 36/9s 65。比率: 16:9。追加: Camera Concepts。 | 低。 |
| **Minimax Video Director / Minimax Video 01** | Director: 必須 Prompt、任意 First Frame、60、5s、Flexible。Video 01: 必須 First Frame、任意 Last Frame, Reference Image、60、5s、16:9/9:16。 | 低。 |
| **Hunyuan / Skyreels / Wan Video / Higgsfield Video** | Hunyuan: 必須 Prompt、任意 Negative Prompt、60。Skyreels: 必須 Prompt, First Frame、任意 Negative Prompt、36、5s。Wan Video: 必須 Prompt、24、480p。Higgsfield Video: 必須 Prompt、任意 First Frame、Lite 14/Turbo 45/Preview 62、追加 Video movement and VFX features。 | 低。 |
| **Seedance 2.5（モデル）** | プロモーション記事に登場する動画モデル名（2026年8月の50%引き、年間Maxプラン向けの25%引きは11月15日まで）。Video Models Comparisonにはまだ載っていない（Seedance 2.0までのみ）。 | 低（動画用） |

### 一般

| モデル | 仕様（必須入力・クレジット・比率など） | 今回の作業での使い道 |
|---|---|---|
| **FluxDev LoRA (model)** | LoRA対応モデルの例として記載。入力: prompt、LoRA1、LoRA1 scale、LoRA2、LoRA2 scale。検索ボックスで『FluxDev LoRA』と入力して追加。 | LoRAを使った画像生成のベースモデル。 |
| **Verified / Unverified models** | 『Verified by Figma』バッジ＝Figmaと提供元間に契約があり、コンテンツは学習に使われない。未検証は提供元の規約・プライバシーポリシーに従う（ノード下部にリンク）。左ツールバーでモデルにホバーしポップアップ右隅でバッジ確認。Enterpriseでは未検証モデル実行に管理者承認が必要。 | 社内オフィス写真を扱う際のデータ取扱い確認に重要。 |
| **Nano Banana 2.1（モデル）** | ローンチプロモーション記事に登場するモデル名。2026年10月7日から31日まで、有料プランでは実行クレジットが50%引き。モデル比較ページ（Edit Image）にはまだ載っていない（Gemini 3.1 Flash（Nano Banana 2）のみ掲載）。 | Nano Banana系の画像編集モデルの新版。ノード上の機能詳細はドキュメントに記載なし |

## 5. 読めなかった・未確認の情報

- Enterprise Model Import Controls（リンク先URL未取得のため未読）
- Workflow examples on app.weavy.ai/flow/*（アプリ内リンクのため未読）
- YouTubeチュートリアル（Tools、LoRA、Figma node）は未視聴
- help.figma.com の Use Weave tools in Figma / Guide to the Figma Community（外部ドメインのため未読）
- Embedded videos/images in all articles (only text was read)
- Preferences article lists no individual option names (only a screenshot)
- https://help.weavy.ai/en/articles/14689260-timeline-editor: linked tutorial video not readable
- Model Management (Enterprise) article link text found but not followed
- External Figma help pages (help.figma.com Guide to the Figma MCP server, Use Weave tools in Figma, Guide to the Figma Community) not read - outside help.weavy.ai
- https://help.figma.com/hc/en-us/articles/40779260614935-Use-Weave-tools-in-Figma (外部サイトのため未読)
- https://help.figma.com/hc/en-us/articles/39582753756695-What-s-new-from-Config-2026 (外部サイトのため未読)
- Toolsページ内の「verified and unverified models」リンクはリンク抽出で見つからず未読
- 10ページいずれにも他のhelp.weavy.ai記事へのリンクは含まれていなかった(追加で辿った記事なし)
- 表セル内の比率リストは区切り文字なしで連結されて取得された箇所があり(例: 1:19:1616:9)、1:1/9:16/16:9等と解釈して記載。原文表記の誤記(Klux Kontext, Style Promot, Germent, 1280X1204, Veo 'Text to Image', Remash)はページ通り
- Image models ページの「Does it excel in something specific?」列はGPT Image 1(Style and Reference Imitation)以外は空欄。その他のページに強みの記述はない
- Billing関連記事（invoice-management, manage-billing-details, cancel-my-subscription, refund, sign-out, adding-removing-users, invite-users-no-seats）は見出しのみ確認し、本文は未読
- Router Nodeの作成手順は取得テキストが途中で切れていた（'double-click on the output you w...'）
- モデル比較ページの表は、Nano Banana / Seedance 2.5 / Kling O3 / Veo の文字列検索だけで確認した。全モデル名の差分照合はしていない
