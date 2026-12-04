# AutoFrame

AI映像制作のためのリファレンスと手順。

## mouth-movement/
AI人物の口の動き（リップシンク・セリフ・口元の破綻）に関する資料。

- [Mouth_Movement_References.md](mouth-movement/Mouth_Movement_References.md) — 参考資料一覧（解剖・口形の表・AIリップシンクのモデル・動画生成のプロンプト・検品・素材・法務）とチェックリスト
- [Mouth_Movement_Workflow.md](mouth-movement/Mouth_Movement_Workflow.md) — 調査 → プロンプト → Figma Weave（Seedance 2.5）で生成 → ffmpeg で検品、の手順と試行結果

## その他
- [figma-weave-features.md](figma-weave-features.md) — Figma Weave のノード・モデル一覧
- [PLAN_REVIEW.md](PLAN_REVIEW.md) — AutoFrame（画像/テキスト → プロンプト作成 → チェック → Weave 生成）の構成案のレビューと修正版プラン
- [PLAN_IMAGE_TO_VIDEO.md](PLAN_IMAGE_TO_VIDEO.md) — 画像→動画パイプラインの詳細プラン（プロンプト5案の選択 → Gemini の顔＋GPT のシーンで顔の置き換え → ノード表示 → 画像の修正・質感 → Seedance Draft → プレビューと修正 → 4K）
