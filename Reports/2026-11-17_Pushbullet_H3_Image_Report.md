# Pushbullet受信Xリンク調査レポート — 2026-11-16受信分

## 概要

- Pushbullet受信対象日: 2026-11-16（日本時間）
- 調査日: 2026-11-17（JST）
- 対象: 2投稿（重複なし）
- 話題: MiniMax H3-ImageのGGUF量子化によるローカル画像生成・編集、H3-Image向けCharacter-Swap
- 2件ともXtracticle Markdown APIで投稿本文を取得。API表示日時をUTCとしてJSTへ換算した。

**既存レポートとの差分:** 2026-11-16作成の[前回レポート](2026-11-16_Pushbullet_AI_Tools_Report.md)では、11月15日受信のIrodori-TTS投稿も含めて計3件を扱いました。今回は受付ファイルの対象を11月16日受信の2件に絞っています。H3-ImageのGGUF実行と画像用Character-Swapは前回レポートにすでに登場しており、今回新たに別のベンチマークや機能更新が確認されたわけではありません。既存記述を日別に整理し、GGUFのVRAM・RAM条件と、Character-Swapの「LoRA」と配布チェックポイントの違いを再掲します。11月7日のMiniMaxレポートが扱った動画・音声生成MiniMax H3とも区別します。

## 記事・投稿ごとの要約

### 1. MiniMax H3-ImageのGGUF量子化版をstable-diffusion.cppで実行

- Pushbullet受信: 2026-11-16 05:17 JST
- Xtracticle投稿日時: 2026-11-15 18:13 JST（API表示: Nov 15, 2026, 9:13 AM UTC）
- [元投稿](https://x.com/mapte_fireball/status/2121894330705334559) · [Xtracticle本文・スレッド](https://xtracticle.com/mapte_fireball/status/2121894330705334559/)
- [GGUFモデル配布ページ・実測条件](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF)
- [stable-diffusion.cppのモデルガイド](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md) · [MiniMax公式H3-Imageモデル](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)

**投稿の内容:** MiniMax H3-ImageをGGUF量子化し、stable-diffusion.cppで使う方法を紹介しています。投稿本文は、Q4_K_M（約11.4GB）で10GB RTX 3080上の1024×1024画像生成が61秒だったと報告し、画像編集も可能としています。

**背景・一次情報による確認:** 配布者のモデルカードには、Vulkan、RTX 3080 10GB、システムRAM 32GB、Q2_K_Mテキストエンコーダー、`--auto-fit on`、`--max-vram 6`、6 stepsという条件が記載されています。同じ構成のQ4_K_Mでは、1024×1024生成が合計61秒（サンプリング38秒）、2048×2048生成が77秒、1024×1024画像編集が76秒という配布者測定です。独立した再現試験ではありません。

Q4_K_M（11.4GB）とQ3_K_M（8.77GB）は拡散モデルファイルの容量です。別途VAEとテキストエンコーダーが必要で、Q2_K_Mテキストエンコーダーは13.1GBです。投稿ではモデル全体をVRAMに載せる場合の目安をQ4で16GB、Q3で12GBと説明しています。したがって、モデルファイルの容量だけから必要VRAMを判断できません。stable-diffusion.cppのモデルガイドはMiniMax H3の動画・音声用手順も同じページに含むため、今回のH3-Image向け画像モデルと混同しないようにします。MiniMax公式カードでもH3-Imageは画像生成・編集用のモデルとして説明されています。

**実用上の示唆:** ComfyUI以外のC++推論経路として、H3-Imageをローカルで試す選択肢です。10GB RTX 3080と32GB RAMのオフロード測定は、12GB RTX 3060で試す参考にはなりますが、3060の速度やVRAM使用量を保証しません。初回は低い解像度、Q3またはオフロード設定から始め、VAE・テキストエンコーダーを含む構成とシステムRAMも記録してください。元モデルのCommunity Licenseが適用されるため、使用地域と用途条件を確認します。

### 2. MiniMax H3-Image Character-Swap

- Pushbullet受信: 2026-11-16 05:01 JST
- Xtracticle投稿日時: 2026-11-16 00:37 JST（API表示: Nov 15, 2026, 3:37 PM UTC）
- [元投稿](https://x.com/SD_Tutorial/status/2121990972112515173) · [Xtracticle本文](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/)
- 投稿内の[H3-Image Character-Swapモデル](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap) · [元の155MB LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)

**投稿の内容:** シーン画像とキャラクター参照画像を与え、置換したい人物を指定すると、背景・照明・他の人物・ポーズを保ちながらキャラクターを差し替えるという紹介です。

**背景・一次情報による確認:** 投稿のリンク先は、155MBのLoRA単体ではなく、Character-Swap LoRAをMiniMax H3-ImageのDiTへ統合したフルサイズのマージ済みチェックポイントです。モデルカードではLoRA単体を別ファイルとして案内し、ComfyUI向けの選択肢も記しています。モデル作者の比較では17例中14例でマージ版が選ばれていますが、評価者1人の選好結果であり、独立した広範囲ベンチマークではありません。作者は画像モデルへの移植テストが限られたケースであること、横顔・遮蔽・小さい顔などで崩れ得ることも説明しています。

**実用上の示唆:** ComfyUIで使う場合、統合済みチェックポイントとLoRA単体のどちらを導入するのかを明確にし、ベースモデル、ワークフロー、重み形式を合わせます。155MBというLoRAのファイルサイズは追加分のサイズで、ベースH3-Imageの推論負荷を小さくするものではありません。RTX 3060 12GBでの実測は確認できませんでした。実在人物の画像を使う場合は同意や肖像権に配慮し、Community Licenseの条件も確認してください。

## 横断的な整理

2件ともH3-Imageの静止画生成・編集が対象です。GGUF投稿は量子化とシステムRAMオフロードを使うC++推論経路、Character-Swap投稿は特定編集を強化するマージ済みモデルまたはLoRAを扱っています。どちらも投稿者・モデル作者による測定や比較で、RTX 3060 12GBの独立検証は見つかりませんでした。動画と音声を生成するMiniMax H3の機能や前回のComfyUI動画ワークフローの測定値を、H3-Imageの評価へ流用できません。

## 取得できなかった情報

- 2件ともXtracticle本文・スレッドを取得し、リンク先のモデルカードと実装ガイドを確認しました。
- RTX 3060 12GBでのGGUF推論時間・ピークVRAM、およびCharacter-Swapの実測品質は確認できませんでした。
- Character-Swapの17例の比較は単一評価者によるため、独立した評価者間一致やより大きなテストセットの結果は未確認です。

## 出典

- [X: MiniMax H3-Image GGUF](https://x.com/mapte_fireball/status/2121894330705334559) · [Xtracticle](https://xtracticle.com/mapte_fireball/status/2121894330705334559/) · [Hearthscale GGUF配布ページ・測定条件](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF) · [stable-diffusion.cppガイド](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md) · [MiniMax公式H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)
- [X: MiniMax H3-Image Character-Swap](https://x.com/SD_Tutorial/status/2121990972112515173) · [Xtracticle](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/) · [マージ済みモデルカード](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap) · [LoRA単体](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)
- 既存レポート比較: [2026-11-16 Pushbullet AIツールレポート](2026-11-16_Pushbullet_AI_Tools_Report.md) · [2026-11-07 MiniMax調査レポート](2026-11-07_MiniMax_Report.md)
