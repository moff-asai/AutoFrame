# 人物の口の動き — 参考資料一覧

2026-12-04 時点。すべて実際にページを開いて内容を確認済み（✅）。6つの観点で調べ、各リンクを別のエージェントがもう一度開いて内容を照合した。数値や記述の誤りはその時点で直している。
用途の想定：AI人物（Kling 3 / Veo / Weave の Lip Sync ノード）の口の動きを自然にすること、検品の観点を揃えること。

## 先に大事な5点

1. **口は声より先に動く**：実際の発話では、口が動き始めてから声が出るまで 100〜300ms ある。アニメのリップシンクでも、口を音より1〜2フレーム先行させるのが定石。逆に**音が映像より先に来るズレの方が気づかれやすく、不気味にも見える**（ITU-R BT.1359 では音の先行約45ms、遅れ約125msで気づかれ始める）。
2. **パ行・バ行・マ行で唇が閉じているか**：これが一番の検品ポイント。ディープフェイク検出の研究でも、M/B/Pで唇が閉じないことを偽物の手がかりにしている。アニメでも B/M/P は数フレーム閉じたまま保持する。
3. **口の動きは「小さすぎ」の方が目立つ**：Appleの研究では、口の動きが小さすぎる方が、大きすぎるより評価が大きく下がった。フォトリアルな顔ほどこの差が大きい。ただし日本語は英語より口の動きが控えめで、「う」も普段の会話では唇を丸めない。**英語のつもりで大きく動かすと日本語らしく見えない**。
4. **黙っている間に口が動かないか**：無音区間や息継ぎの間も口が動き続けるのは、AIリップシンクの典型的な失敗。日本語の実機比較でも、ツールによって結果が分かれた。
5. **商用に使えないモデル・データが多い**：Wav2Lip、CelebV-HQ、LRS3、Seeing Speech は非商用。OmniHuman の商用条件は未確認。本番前に法務確認が必要。

---

## 1. 口の動きの仕組み（解剖・音声学）

| サイト | 種類 | 分かること |
|---|---|---|
| ✅ [The Natural Statistics of Audiovisual Speech（Chandrasekaran 2009）](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000436) | 論文（CC BY） | 口は声より100〜300ms先に動く。語頭の子音ごとの先行時間は /m/約137ms、/p/約195ms、/b/約205ms。口の開きと音量は相関し、どちらも毎秒2〜7回のリズムで変化する |
| ✅ [The visual speech head start（Karas 2019）](https://www.biorxiv.org/content/10.1101/626259v1) | 論文 | 口が先に動く単語では、顔が見えることで聞き取りが28%改善した（声が先の単語は4%） |
| ✅ [Facial Action Coding System（Wikipedia）](https://en.wikipedia.org/wiki/Facial_Action_Coding_System) | 解説 | 口まわりのAU10〜28の一覧（AU18 すぼめる、AU23 締める、AU24 押し付ける、AU25 唇が離れる、AU26 顎が下がる など） |
| ✅ [Paul Ekman Group: FACS](https://www.paulekman.com/facial-action-coding-system/) | 公式 | FACSの本家。マニュアルは有料（$350） |
| ✅ [Orbicularis oris muscle（Kenhub）](https://www.kenhub.com/en/library/anatomy/orbicularis-oris-muscle) | 解剖解説 | 口輪筋は唇を閉じる・突き出す・押し付ける動きを担う。/p/ /b/ と /f/ /v/ の作り方。口角のモダイオラス |
| ✅ [Orbicularis oris and jaw posture（Stavness 2013）](https://arxiv.org/abs/1307.2548) | 論文 | 唇を丸めるには顎が閉じ気味である必要がある。「顎を大きく開けたまま唇を丸める」口形はおかしい、と判断する根拠 |
| ✅ [Characteristics of the mouth shape in Japanese（福田・比企 1982）](https://www.jstage.jst.go.jp/article/ast1980/3/2/3_2_75/_article/-char/ja/) | 論文 | 日本語の単音節100個の口形を10ms間隔のストロボ撮影で計測した研究（話者は女性1名） |
| ✅ [CAST-J 日本語読唇訓練システム（藤生・Benguerel 1990）](https://www.jstage.jst.go.jp/article/jjlp1960/31/4/31_4_363/_article/-char/ja) | 論文 | 日本語の口形（視覚素）を15個に分類（母音5・子音7・拍3）。英語の口形表をそのまま当てはめない根拠。一覧は本文にあり未確認 |
| ✅ [日本人の子どもの長母音の唇の動き（白瀬・北村 2025）](https://www.jstage.jst.go.jp/article/onseikenkyu/29/1/29_123/_article/-char/en) | 論文 | 大人は長母音（ー）で唇を大きめに開く |
| ✅ [日本語学習乳児の音声口形マッチング（麦谷ほか 2006）](https://www.jstage.jst.go.jp/article/onseikenkyu/10/1/10_KJ00007631642/_article/-char/ja) | 論文 | 音と口形の対応は、その言語での経験によって育つ。英語寄りのモデルの口が日本人に違和感を与えうるという示唆 |
| ✅ [英語の母音[u]の発音（Weblio）](https://eikaiwa.weblio.jp/column/study/pronunciation/english-pronunciation-u) | 日本語解説 | 日本語の「う」は普段の会話では唇を丸めない。英語の[u]は丸めて突き出す |
| ✅ [ストレッチ式発声術（現代ビジネス）](https://gendai.media/articles/-/40469) | 日本語記事 | 日本語は発音の筋肉の使い方が控えめ、英語は口・舌・あごを大きく使う（筆者個人の主張） |
| ✅ [Responsive Listening Head Generation（ViCo, ECCV 2022）](https://arxiv.org/abs/2112.13548) | 論文 | 黙って聞いている人の反応（うなずき・微笑み）は、話す顔とは別の課題として研究されている |
| ✅ [MultiTalk: 多言語の3Dトーキングヘッド（Interspeech 2024）](https://arxiv.org/abs/2406.14272) | 論文 | 口の動きは言語ごとに異なり、英語中心のモデルは他言語で劣る（日本語が含まれるかは未確認） |

## 2. 口形（ビセム）の標準表とアニメのリップシンク技法

| サイト | 種類 | 分かること |
|---|---|---|
| ✅ [Oculus Lipsync Viseme Reference（Meta）](https://developers.meta.com/horizon/documentation/unity/audio-ovrlipsync-viseme-reference/) | 公式 | 英語の口形15種（PP=p/b/m、FF=f/v ほか）。控えめ版と強調版の参照画像がある。ページは更新停止 |
| ✅ [Get facial position with viseme（Microsoft Azure）](https://learn.microsoft.com/azure/ai-services/speech-service/how-to-speech-synthesis-viseme) | 公式 | 口形22種とIPAの対応表、口元の画像付き。3Dの表情値を55個、60fpsで出力する |
| ✅ [ARKit BlendShapeLocation（Apple）](https://developer.apple.com/tutorials/data/documentation/arkit/arfaceanchor/blendshapelocation.json) | 公式 | jawOpen / mouthPucker / mouthPress / mouthRoll など、口の動きを言葉にするときの語彙 |
| ✅ [Adobe Character Animator: Lip-sync mouth shapes](https://www.adobe.com/learn/adobe-character-animator/web/lip-sync-mouth-shapes) | 公式 | 無音時の口3種と発話時の口11種。無音の口を別に定義している点が参考になる |
| ✅ [Rhubarb Lip Sync](https://github.com/DanielSWolf/rhubarb-lip-sync) | GitHub（MIT） | Hanna-Barbera発祥とされる基本6口形＋G/H/X。2Dの事実上の標準 |
| ✅ [Tech Note: Enhancing Oculus Lipsync with Deep Learning](https://developers.meta.com/horizon/blog/tech-note-enhancing-oculus-lipsync-with-deep-learning/) | 公式ブログ | 滑らかに見せるには、最も強い1つの口形だけでなく全口形の混ぜ具合を出す |
| ✅ [JALI（SIGGRAPH 2016）](https://history.siggraph.org/?p=102850) | 論文 | 口の動きを「顎の開き（JA）」と「唇の形（LI）」の2系統に分けて考える |
| ✅ [Proven Tips for Believable Lip Sync（Pluralsight）](https://www.pluralsight.com/resources/blog/software-development/proven-tips-animating-believable-lip-sync) | 解説 | 主要な口形だけ打つ。顎の動きは小さく。顎は1〜2フレーム早く開く。B/M/Pは閉じて保持（ブレンドで通過させると「but」が「ut」に見える） |
| ✅ [Lip-sync Must-Know for Limited Animation（Animator Island）](https://www.animatorisland.com/?p=3446) | 解説 | 文末では、開いた口を音の終わりより少し長く残してから閉じる |
| ✅ [Animation Mouth Chart（frameo.ai）](https://frameo.ai/en/learn/animation-mouth-chart) | 解説 | Preston Blairの9口形。「母音は保持、子音はスナップ」 |
| ✅ [Softimage Face Robot: Phonemes and Visemes（Autodesk）](https://download.autodesk.com/global/docs/softimage2014/en_us/files/face_lipsync_AboutPhonemesandVisemes.htm) | 公式（旧製品） | 音素と口形の違い。音素数は米英語38、日本語23 |
| ✅ [CGWORLD 用語集「口パク」](https://cgworld.jp/terms/%E5%8F%A3%E3%83%91%E3%82%AF.html) | 日本語 | とじ口・中あき口・あき口の3枚で表す |
| ✅ [アニメのセリフができるまで（静岡新聞）](https://www.at-s.com/life/article/ats/1662108.html) | 日本語 | 伝統的な口パクは1文字3コマ |
| ✅ [青池良輔 クリエイターになる方法 第22回（マイナビ）](https://news.mynavi.jp/techplus/article/kurieita-22/) | 日本語 | 3枚口をランダムに切り替えるとパチパチして見える。伸ばす音は「あー/おー」が開き、「いー/うー/えー」が半開き、「んー」が閉じ |
| ✅ [リップシンクのやり方（CRYSTAL METHOD）](https://crystal-method.com/blog/lip-sync-how-to/) | 日本語 | 日本語の基本口形はあいうえお＋閉口の6種。「ん」「っ」は前後の音で口形が変わる。英語前提のツールは日本語で精度が落ちる |
| ✅ [リップシンク解説（CRYSTAL METHOD）](https://crystal-method.com/blog/lip-sync/) | 日本語 | AIリップシンクの典型的な失敗（約80〜160msのズレで違和感、ま・ぱ・ばで閉じない、無音時に動く、母音の無声化に弱い、口だけ動いて顔が連動しない） |
| ✅ [Live2D Cubism SDK：リップシンク](https://docs.live2d.com/cubism-sdk-manual/lipsync/) | 公式 | 音量で口の開閉だけを動かす方式（母音の口形は扱わない） |

## 3. AIリップシンク／話す顔の生成モデル

Weave のノード：Omnihuman V1.5（画像＋音声、352クレジット）、Sync 2 Pro（動画＋音声、184）、Pixverse Lipsync（動画、任意で音声・テキスト、300）、Kling AI Avatar Pro（画像＋音声、任意でプロンプト、253）。出典は ✅ [Lip Sync Models Comparison（Weave ヘルプ）](https://help.weavy.ai/en/articles/12441548-lip-sync-models-comparison)（内蔵ブラウザで確認）。

| サイト | 種類 | 分かること | 商用 |
|---|---|---|---|
| ✅ [Sync Labs: Lipsync models](https://sync.so/docs/models/lipsync) | 公式（Weave「Sync 2 Pro」） | 2-proは歯・ヒゲの細部を保持する。temperature（0〜1）で口の動きの大きさを調整できる。苦手なのは静止した映像、横顔、小さい顔、無発話区間、口が隠れる場面 | 有料API |
| ✅ [Sync Labs: Media Content Tips](https://sync.so/docs/compatibility-and-tips/media-content-tips) | 公式 | **元の動画の段階で「自然に話している」口の動きを付けておく**（2/2-proの前提）。音声は話者1人のクリーンな声にする | 同上 |
| ✅ [Sync Labs: Improving Lip Sync Quality](https://sync.so/docs/compatibility-and-tips/improving-lip-sync-quality) | 公式 | 手やマイクで口が隠れるなら遮蔽検出をオン。長い尺は2分未満に分ける。尺がずれるならsync_mode=cut_off | 同上 |
| ✅ [OmniHuman-1.5](https://omnihuman-lab.github.io/v1_5/) | 公式デモ | 画像＋音声（＋テキスト）から、発話の意味に合った表情やジェスチャーまで生成する | ⚠️ 条件は未確認 |
| ✅ [Kling AI Avatar 2.0 User Guide](https://kling.ai/quickstart/kling-ai-avatar-2-user-guide) | 公式 | 日本語に対応。プロンプトには表情・体の動き・カメラを書く。発話の間はTTSの読点で作る | Klingの規約で確認 |
| ✅ [KlingAvatar 2.0 Technical Report](https://arxiv.org/abs/2512.13313) | 論文 | 唇と歯の描写の自然さをうたっている（抄録に数値はない） | — |
| ✅ [fal: Kling AI Avatar v2 API](https://fal.ai/docs/model-api-reference/video-generation-api/kling-video-ai-avatar-v2) | API | 出力の長さは音声の長さで決まる | API規約 |
| ✅ [PixVerse Lipsync（WaveSpeed）](https://wavespeed.ai/docs/docs-api/pixverse/pixverse-lipsync) | API | 正面向き・頭の動きが少ない・明るい・口が終始見える動画を推奨 | API規約 |
| ✅ [Hedra Character 3](https://www.hedra.com/models/video/hedra/character-3.md) | 公式 | クリーンな音声を推奨。手の動きが大げさならプロンプトで抑える | ページに記載なし |
| ✅ [HeyGen Avatar IV API](https://www.heygen.com/blog/announcing-the-avatar-iv-api) | 公式 | 写真＋原稿から話す動画を作る。横顔にも対応 | プランによる |
| ✅ [LatentSync](https://github.com/bytedance/LatentSync) | GitHub | 既存の動画の口を差し替える。guidance_scaleを上げると同期は良くなるが歪みやすい | Apache-2.0 |
| ✅ [MuseTalk](https://github.com/TMElyralab/MuseTalk) | GitHub | リアルタイム向け。ヒゲや唇の色が保たれない場合がある、ジッターが残る、と公式が明記 | MIT（学習データHDTFは要確認） |
| ✅ [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | GitHub | 吹き替え（既存動画の口・頭・体を音声に合わせ直す）。1分を超えると色ずれが出る | Apache-2.0 |
| ✅ [Hallo2](https://github.com/fudan-generative-vision/hallo2) | GitHub | 参照画像の条件：顔が画面の50〜70%、正面向き、回転30°未満 | MIT＋S-Lab |
| ✅ [LivePortrait LICENSE](https://raw.githubusercontent.com/KwaiVGI/LivePortrait/main/LICENSE) | GitHub | 音声ではなく動画で口を動かす方式 | MIT。ただし同梱のInsightFaceは非商用 |
| ✅ [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | GitHub | 古典的なモデル。口が二重になるなら--nosmooth、顎が切れるなら--pads | ❌ 非商用のみ |
| ✅ [リップシンクAI比較検証（miralab）](https://miralab.co.jp/media/?p=126564) | 日本語の実機比較 | 無音区間で口が閉じるかを比較：DomoAIは開く、Klingはわずかに開く、WaveSpeedは3か所中2か所で閉じる | 記事内で整理 |

## 4. 動画生成モデルのプロンプト（セリフ・口を閉じたまま・破綻対策）

| サイト | 種類 | 分かること |
|---|---|---|
| ✅ [Kling 3.0 Omni Native Lip-Sync & Audio Guide](https://kling.ai/blog/kling-video-3-omni-native-lip-sync-audio-guide) | Kling公式 | 口をきれいに出す要点は、セリフを明確に書く、話す顔を見せる、話し方の注記を読みやすく書く、の3つ。長い文は短いセリフに分ける。声はElementに紐付けて固定できる |
| ✅ [Kling 3.0 Model User Guide](https://kling.ai/quickstart/klingai-video-3-model-user-guide) | Kling公式 | 書式は `話者（話し方・言語）: セリフ`。日本語は「」で囲む。日本語に対応 |
| ✅ [Kling 3.0 Prompting Guide（fal）](https://blog.fal.ai/kling-3-0-prompting-guide) | 解説 | 複数人の場面では固有のラベルを付ける（代名詞は使わない）。セリフの前に動作を書き、話者の切り替えには Immediately を入れる |
| ✅ [Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) ／ [日本語版](https://cloud.google.com/blog/ja/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) | Google公式 | セリフは `says in a weary voice, "..."` の形。効果音は SFX:、環境音は Ambient noise: で分ける |
| ✅ [Veo on Vertex AI prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide) | Google公式 | 音声は別の文で書く。表情は smiling / slow blink のような具体的な動作で書く |
| ✅ [Sora 2 Prompting Guide](https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide) | OpenAI公式 | セリフは Dialogue: ブロックに分ける。4秒なら1〜2往復。長いセリフは口と合いにくい |
| ✅ [Veo 3.1 dialogue prompts（Magic Hour）](https://magichour.ai/blog/how-to-prompt-for-speaking-in-veo-3) | 解説 | 1ショット1話者、短いセリフ、固定カメラ。歯・舌・顎はコマ送りで確認する |
| ✅ [Seedance 2.0 Audio Guide（Cutout.pro）](https://www.cutout.pro/learn/blog-seedance-2-0-audio-guide/) | 解説 | セリフ中のうなずき・首振りはリップシンクと競合する。8秒を過ぎると口が崩れていく。横顔は不安定。日本語は長いフレーズでずれやすい |
| ✅ [Veo 3で日本語を話させる方法（genai）](https://genai-ai.co.jp/ai-kanri/blog/cc-veo3-japanese-speech/) | 日本語 | 1文20〜30文字に区切る（記事内で15〜20文字という記述もある）。40〜50文字を超えると崩れる。促音・濁音・拗音が崩れやすい |
| ✅ [Veo 3 unwanted dialogue 対策（apipass）](https://apipass.dev/blogs/how-to-solve-veo-3-keep-generating-unwanted-dialogue) | 解説（非公式） | 話させないには `mouth firmly closed, lips do not move` と肯定的に書き、環境音で音声を埋める |
| ✅ [AI video flicker diagnosis（Pippit）](https://www.pippit.ai/blog/ai-video-flicker-diagnosis) | 解説 | `restrained lip movement` で一文だけ話し、その後口を閉じて静止させる。1ショットに動作1つ |
| ✅ [Fix AI video mouth artifacts（EvoLink）](https://evolink.ai/blog/fix-ai-video-mouth-artifacts) ／ [日本語版](https://evolink.ai/ja/blog/fix-ai-video-mouth-artifacts) | 解説 | 消音で再生して「タイミングのずれ」と「形の崩れ」を見分ける。歯の崩れは表情を単純にして再生成する。口が隠れるならインサートカットに差し替える |
| ✅ [Veo 3 has a subtitles problem（MIT Tech Review）](https://www.technologyreview.com/2025/07/15/1120156/googles-generative-video-model-veo-3-has-a-subtitles-problem/) | 記事（2025年） | セリフがあると意味不明な字幕が出ることがある（現行版でどうかは未確認） |

## 5. 検品・評価（音ズレの許容値、指標、知覚研究）

| サイト | 種類 | 分かること |
|---|---|---|
| ✅ [ITU-R BT.1359-1](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1359-1-199811-I!!MSW-E.doc) | 勧告（Word） | 気づかれる閾値は音先行+45ms〜遅れ-125ms、許容できる閾値は+90ms〜-185ms |
| ✅ [Audio-to-video synchronization（Wikipedia）](https://en.wikipedia.org/wiki/Audio-to-video_synchronization) | 解説 | EBU R37（+40/-60ms）、ATSC（+15/-45ms）、映画（±22ms）を比べられる |
| ✅ [EBU R 037](https://tech.ebu.ch/publications/r037) | 勧告 | 放送の音ズレの基準（数値はPDFにある） |
| ✅ [Wav2Lip 論文](https://arxiv.org/abs/2008.10010) ／ [評価README](https://huggingface.co/camenduru/Wav2Lip/blob/main/evaluation/README.md) | 論文 | LSE-D / LSE-C は正解動画なしで計算できる |
| ✅ [syncnet_python](https://github.com/joonson/syncnet_python) | GitHub（MIT） | 完成した映像の音ズレを何フレームか数値で出せる |
| ✅ [THEval（2025）](https://arxiv.org/html/2511.04520v2) | 論文 | **LSE は人の好みと相関しない。最も相関したのは口元の画質**。無音時に口が静止しているかの指標も提案 |
| ✅ [What comprises a good talking-head video?](https://ar5iv.labs.arxiv.org/html/2005.03201) | 論文 | 口のランドマーク距離（LMD）は知覚と結びつかない。首振りが大きいと画質が落ちる |
| ✅ [Lip Articulation in Visual Speech Perception（Apple）](https://ar5iv.labs.arxiv.org/html/2203.10117) | 論文 | 口の動きは小さすぎる方が大きすぎるより評価が下がる。フォトリアルほど顕著 |
| ✅ [Onset asynchrony and the uncanny valley（Tinwell 2015）](https://vbn.aau.dk/da/publications/the-effect-of-onset-asynchrony-in-audio-visual-speech-and-the-unc) | 論文 | 音が先に来るズレは不気味さを強める（113人の実験） |
| ✅ [Phoneme-Viseme Mismatches（Agarwal, CVPRW 2020）](https://mlanthology.org/cvprw/2020/agarwal2020cvprw-detecting) | 論文 | M/B/Pで唇が閉じないことがディープフェイクの手がかりになる |
| ✅ [Beyond Lip Sync: RGOR（2026）](https://arxiv.org/abs/2609.38019) | 論文 | AIは「平均的な口」を描くため、唇の形・歯並び・歯の見え方が本人と変わる |

## 6. 本物の口の動きを観察する素材

| サイト | 種類 | 分かること | 商用 |
|---|---|---|---|
| ✅ [Seeing Speech](https://www.seeingspeech.ac.uk/) | 教材 | 音ごとの舌・声道の動きをMRI・超音波で見られる | ❌ 非商用・AIへの入力禁止 |
| ✅ [Dynamic Dialects](https://www.dynamicdialects.ac.uk/) | 教材 | 音声と同期した唇の動画を見比べられる | ❌ 同上 |
| ✅ [USC 75-Speaker Speech MRI](https://pmc.ncbi.nlm.nih.gov/articles/PMC8292336) | データ | 約83fpsのMRIで、会話速度での唇・顎・舌の動き | データ本体は未記載 |
| ✅ [MEAD](https://github.com/uniBruce/Mead) | データ | 俳優60人×8感情×7方向。感情で口の形がどう変わるか | 利用条件は未確認 |
| ✅ [HDTF](https://github.com/MRzzm/HDTF) | データ | 高解像度の話す顔（YouTubeのURL一覧） | CC BY 4.0表示（元動画の権利は別） |
| ✅ [TalkingHead-1KH](https://github.com/tcwang0509/TalkingHead-1KH) | データ | 約50万クリップ（CC BY 3.0の動画） | NVIDIAに問い合わせ |
| ✅ [CelebV-HQ](https://github.com/CelebV-HQ/CelebV-HQ) | データ | 口の動作ラベルあり | ❌ 非商用 |
| ✅ [LRS3 license](https://mm.kaist.ac.kr/datasets/lip_reading/files/license.txt) | データ | TED由来の読唇データ | ❌ 実質非商用 |
| ✅ [VoxCeleb](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/) | データ | 実環境での発話7,000人超 | 記載なし |
| ✅ [Pexels License](https://www.pexels.com/license/) | ストック | 話す人の参照映像を探す先 | 商用可（人物を悪く描くこと、推奨しているように見せることは禁止） |

メモ：日本語の話す顔の動画コーパスで、公開されていてライセンスが確認できるものは見つからなかった。

## 7. 法務

| サイト | 種類 | 分かること |
|---|---|---|
| ✅ [生成AIによるパブリシティ権侵害等に関する解釈指針 第1.1版（法務省, 2026年8月）](https://www.moj.go.jp/content/001468286.pdf) | 政府資料 | 実在の人物の肖像や声をAIで使う場合の整理（声が保護対象に含まれるか、俳優・声優の例）。目次まで確認し、本文の結論は未読 |

---

## 実務チェックリスト（上の資料からまとめたもの）

**プロンプト**
- セリフは短く切る。日本語は1文20〜30文字以内、1カットに1話者、固定カメラ、正面か浅い斜め（3/4）
- Kling 3：`人物ラベル（話し方・日本語）:「セリフ」`。声はElementで固定し、プロンプトでトーンを指定し直さない
- セリフ中にうなずき・首振り・大きなジェスチャーを入れない（リップシンクと競合する）
- 話させないカット：`mouth gently closed, lips still` と肯定的に書き、環境音を具体的に書く（Weaveではネガティブ欄を使わず本文に書く）
- Sync 2 Pro に渡す元動画は、最初から「自然に話している」動きで生成しておく。口を閉じたままの素材には sync-3 系が必要

**検品（等倍・コマ送り、消音でも確認）**
- [ ] パ・バ・マ行で唇が閉じているか
- [ ] 無音区間や息継ぎで口が静止しているか
- [ ] 口が音より先か同時に動いているか（音が先に来ていないか）。24fpsなら音を1フレーム早めるだけで気づかれる境目近くになる
- [ ] 歯の本数・形が一定か（特に笑顔、首の回転）
- [ ] 口の動きが小さすぎないか。ただし日本語なのに英語のような大きな口や、「う」で突き出していないか
- [ ] 語尾の「ん」で口が開いたまま止まっていないか
- [ ] 口だけ動いて、頬・顎・目が連動していない状態になっていないか

## 確認できなかったこと
- OmniHuman 1.5 の商用利用条件（BytePlus / Dreamina の規約を直接確認する必要がある）
- 日本語音声でのリップシンク精度を客観的に比べた一次資料
- CAST-J の日本語15口形の個別の一覧（論文本文）
