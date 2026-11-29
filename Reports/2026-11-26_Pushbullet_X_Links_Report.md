# 2026-11-25〜26 Pushbullet受信Xリンク調査レポート

## 概要

- 対象日: 2026-11-25、2026-11-26（Asia/Tokyo）
- 調査日: 2026-11-26（JST）
- Pushbullet受信履歴: 11月25日 0件、11月26日 5件
- 重複除去後の対象: 5件
- 本文確認: 5件ともXtracticle Markdown APIで取得

11月25日の受信分は0件でした。追加で確認した11月26日分には、NovelAI V5の参照機能、Anima／MOSS-Imageのモデル整理、Muse・ComfyUI連携、MiniMax H3向けLoRAが含まれていました。以下では投稿者の説明と、公式発表や公開モデル情報で確認できた内容を分けて記録します。

## 記事・投稿ごとの要約

### 1. NovelAI V5「精密参照」のレビュー

- Pushbullet受信: 2026-11-26 10:44 JST
- Xtracticle上の投稿日時: 2026-11-25（表示タイムゾーン不明）
- [X投稿](https://x.com/studiomasakaki/status/2125595440397853011) / [Xtracticle本文](https://xtracticle.com/studiomasakaki/status/2125595440397853011/)
- 投稿者は、V5の精密参照について、キャラクター・絵柄・衣装を変えた生成テストをまとめた記事を案内しています。[レビュー記事](https://studiomasakaki.com/articles/12988408/)
- **公式発表で確認:** NovelAIは2026年11月24日にV5向け精密参照を告知しました。キャラクター、絵柄、衣装の参照を単独または複数組み合わせて使え、CuratedとFullの両モデルに対応します。強度は最大5.0、参照画像ごとに5 Anlasがかかり、精密参照を使ったインペイントは未対応です。[NovelAI公式発表](https://journal.novelai.net/precise-reference-v5-jp/)
- **レビュー上の示唆:** 参照画像を使うとキャラクターの外見を細かくプロンプト指定せずに済む一方、参照画像自体は生成画像のメタデータから復元できないと記事は報告しています。参照画像を別途保存し、強度や衣装参照の設定を記録しておくと再現しやすくなります。
- **留意点:** NovelAIの旧ドキュメントにはV4.5限定・忠実度スライダーありとの記載が残っています。V5の最新仕様は旧ドキュメントではなく、上記の新しい公式告知を基準にしてください。[旧ドキュメント](https://docs.novelai.net/en/image/precisereference/)

### 2. Anima × MOSS-Imageの週次新着カタログ

- Pushbullet受信: 2026-11-26 10:44 JST
- Xtracticle上の投稿日時: 2026-11-25（表示タイムゾーン不明）
- [X投稿](https://x.com/kagami_kami_m/status/2125445888646725731) / [Xtracticle本文](https://xtracticle.com/kagami_kami_m/status/2125445888646725731/)
- 投稿は、AnimaとMOSS-Imageの新着モデルを週次で集める個人用カタログの設計記事を案内しています。[設計記事](https://note.com/kagami_kami/n/nb8dde559d6d0)
- **記事で説明される仕様:** Civitaiの新着を6区分に分け、区分ごとに最大20件、ダウンロード数順で一覧化。週ごとの履歴を保存し、サンプル画像や成人向け画像の注意表示も備えるとしています。更新は毎週金曜21時との説明です。
- **調査者の確認:** 記事によるとカタログは作者個人用で公開リンクがなく、実物の動作や取得結果は独立検証できません。記事内のAPI権限・スケジュール・表示仕様は作者の説明として扱います。
- **実用上の示唆:** すべての新着を追うのでなく、ベースモデルで分類し、件数上限を設けて週ごとのスナップショットを残す方法は、モデル探索を継続しやすくする設計例です。

### 3. MuseとComfyUI・Anima／NovelAIを使う画像生成案

- Pushbullet受信: 2026-11-26 03:56 JST
- Xtracticle上の投稿日時: 2026-11-25（表示タイムゾーン不明）
- [Xスレッド](https://x.com/y_ruo1/status/2125553121661485255) / [Xtracticle本文](https://xtracticle.com/y_ruo1/status/2125553121661485255/)
- スレッドは、Museに日本語で画像を指示し、生成プロンプトをComfyUIへ送り、Animaで生成した画像をMuseのチャットに返す流れを説明しています。別案としてMuseとNovelAIを組み合わせた画像制作・SNS集客にも触れています。
- **一次情報で確認:** ComfyUIの公式サーバー文書には、ワークフローを`/prompt`へPOSTして検証・キュー投入し、WebSocketで実行状況を受け取るAPIが記載されています。これは説明された連携方式の一般的な実装可能性を裏付けますが、投稿者が示すMuseとの具体的な接続や構成を検証するものではありません。[ComfyUI公式API文書](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx)
- **未確認:** 引用された別投稿の「累計売上600万円超」「最高月収120万円」等は投稿者の自己申告で、独立した証拠を確認できません。短縮URLの販売案内も確認対象には含めていません。収益実績として扱わず、宣伝上の主張として読む必要があります。
- **実用上の示唆:** API連携は技術的に可能でも、各サービスの利用条件、API権限、画像の取り扱いを個別に確認してください。収益化の数字は再現性の根拠にはなりません。

### 4. MiniMax H3 Image向けポーズ転送LoRA

- Pushbullet受信: 2026-11-26 03:56 JST
- Xtracticle上の投稿日時: 2026-11-25（表示タイムゾーン不明）
- [X投稿](https://x.com/aiaicreate/status/2125561788007878900) / [Xtracticle本文](https://xtracticle.com/aiaicreate/status/2125561788007878900/)
- 投稿は、参照画像のポーズを対象画像へ移すMiniMax H3 Image向けLoRAを紹介しています。
- **公開リポジトリで確認:** [Hugging Faceのモデルカード](https://huggingface.co/supermansundies/Minimax-H3-Image-Pose-Transfer-Lora)は、ベースモデルを`Comfy-Org/MiniMax-H3-Image`、ライセンスをApache-2.0と記載。説明と作例の指示文は、画像1のポーズを画像2の人物・背景に適用する内容で、ComfyUIワークフローJSONも公開されています。
- **実用上の留意点:** リポジトリ情報は用途と配布物の確認には使えますが、生成品質を独立に評価したベンチマークではありません。導入時は配布ワークフローと必要モデルを確認し、手元の画像で試す必要があります。

### 5. MiniMax H3 Image Character Swap Multiple by Color LoRA

- Pushbullet受信: 2026-11-26 03:56 JST
- Xtracticle上の投稿日時: 2026-11-24（表示タイムゾーン不明）
- [X投稿](https://x.com/SD_Tutorial/status/2125144760050712880) / [Xtracticle本文](https://xtracticle.com/SD_Tutorial/status/2125144760050712880/)
- 投稿は、色ごとに複数キャラクターを扱うCharacter Swap LoRAとワークフローを紹介しています。[Hugging Faceのファイル一覧](https://huggingface.co/Sentinel7/minimax-h3-image/tree/main/2027766/3479493)には、LoRA重みとComfyUIワークフローJSONがあります。
- **配布情報の照合:** [Civitaiのモデルバージョン情報](https://civitai.com/api/v1/model-versions/3479493)はベースモデルをMiniMax H3 Imageとし、モデル名を「BFS - Best Face Swap」、バージョンを「H3 I. Multi Char. Swap」としています。一方、同じ配布物のREADME本文にはQwen Image Edit 2509向けの説明が多く残っています。メタデータと説明文に食い違いがあるため、H3用ワークフローと使用モデルを照合してから利用してください。
- **実用上の留意点:** まず少数のテスト画像で動作を確かめ、人物の顔や likeness を扱う場合は本人の同意と公開先の規約を確認してください。公開作例だけでは任意の画像での品質は保証されません。

## 横断的な整理

- 5件のうち3件は、モデルや参照画像を使ったローカル画像生成ワークフローの共有です。NovelAIの公式参照機能、ComfyUI API、公開LoRAがそろう一方、導入時に必要なモデル・設定・料金はそれぞれ異なります。
- 公式発表や公開モデルのメタデータで確かめられた仕様と、投稿者の作例・個人ツールの説明・収益主張は分けて扱いました。特に、非公開カタログの実動作、Museの具体的な接続、収益数字は独立確認できていません。
- MiniMax H3のCharacter Swap配布物では、ベースモデルのメタデータとREADME本文が一致しないため、説明だけで互換性を判断しないことが重要です。

## 取得できなかった情報

- 5件すべての投稿本文・スレッドはXtracticleで取得できました。
- Anima／MOSS-Imageカタログは公開されておらず、記事に書かれた仕様の実物確認はできませんでした。
- 収益実績の独立した裏付けは確認できませんでした。
- Character Swap LoRAの説明文には別ベースモデル向けの記述が残っており、実際の互換性・品質は配布ワークフローの実機検証が必要です。

## 出典

- [NovelAI V5 精密参照の公式発表](https://journal.novelai.net/precise-reference-v5-jp/)
- [スタジオ真榊のNovelAI V5レビュー](https://studiomasakaki.com/articles/12988408/)
- [Anima × MOSS-Imageおすすめカタログ設計記事](https://note.com/kagami_kami/n/nb8dde559d6d0)
- [ComfyUI Server Routes公式文書](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx)
- [MiniMax H3 Pose Transfer LoRA](https://huggingface.co/supermansundies/Minimax-H3-Image-Pose-Transfer-Lora)
- [MiniMax H3 Character Swap LoRAとワークフロー](https://huggingface.co/Sentinel7/minimax-h3-image/tree/main/2027766/3479493)
- [Character Swap LoRAのCivitaiバージョン情報](https://civitai.com/api/v1/model-versions/3479493)
- X投稿本文: [@studiomasakaki](https://x.com/studiomasakaki/status/2125595440397853011)、[@kagami_kami_m](https://x.com/kagami_kami_m/status/2125445888646725731)、[@y_ruo1](https://x.com/y_ruo1/status/2125553121661485255)、[@aiaicreate](https://x.com/aiaicreate/status/2125561788007878900)、[@SD_Tutorial](https://x.com/SD_Tutorial/status/2125144760050712880)
- [Article Research Report Master](../Master/Article_Research_Report_Master.md)
- [記事リンク受付](../References/Article_Links.md)
