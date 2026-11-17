# Pushbullet受信Xリンク調査レポート — 2026-11-15〜16

## 概要

- 対象: Pushbulletで2026-11-15・16（日本時間）に受信したXリンク
- 調査日: 2026-11-16（JST）
- 対象数: 3投稿（重複なし）
- 主な話題: Irodori-TTSのComfyUIノード、MiniMax H3-ImageのGGUF対応、H3-Image向けキャラクター差し替え
- X投稿本文は各Xtracticle Markdown APIで取得。投稿日時はXtracticle表示をUTCとしてJST（+9時間）に換算。Pushbullet受信時刻と投稿時刻を分けて記載。

**既存レポートとの差分:** 11月7日のMiniMaxレポートは、動画と音声を生成するMiniMax H3のComfyUI更新（Sol-H3-VAE、latent upscaler、context window）とRTX 3060向け動画ワークフローを扱っていました。今回のMiniMax関連2件は静止画生成・編集モデルの「MiniMax H3-Image」が対象です。GGUFによるstable-diffusion.cpp実行と、画像用のcharacter-swap派生モデルが新しい差分です。H3動画モデルの新機能と混同しないよう分けて評価します。Irodori-TTSのComfyUI連携は既存レポートで扱っていない新しい音声合成トピックです。

## 記事・投稿ごとの要約

### 1. ComfyUI用Irodori-TTSノード

- Pushbullet受信: 2026-11-15 03:51 JST
- Xtracticle投稿日時: 2026-11-14 21:14 JST（API表示: Nov 14, 2026, 12:14 PM UTC）
- [元投稿](https://x.com/aiaicreate/status/2121577619481416037) · [Xtracticle本文](https://xtracticle.com/aiaicreate/status/2121577619481416037/)
- 投稿内の[ComfyUI-IrodoriTTSリポジトリ](https://github.com/hybskgks28275/ComfyUI-IrodoriTTS) · [Irodori-TTS本体](https://github.com/Aratako/Irodori-TTS) · [v4.1-Smallモデル](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small) · [v4-Largeモデル](https://huggingface.co/Aratako/Irodori-TTS-v4-Large)

**投稿の内容:** 日本語音声合成Irodori-TTSをComfyUIから使うカスタムノードの紹介です。投稿は48kHz音声、キャプション、LoRA、Speaker Inversion、日本語UI、公式量子化モデル、参照音声の書き起こし不要を挙げています。

**一次情報による確認:** ノードのREADMEでは、出力は48kHz・モノラルのComfyUI `AUDIO`です。テキストのみ、テキスト＋キャプション、参照音声、Speaker Inversionなど6種類の入力モードが記載されています。参照音声を使う場合も書き起こしテキストを必須としていません。対応モデルはv4.1-Small、v4-Largeと公式量子化版です。ComfyUI V3 APIの`MultiCombo`・`MultiType`に対応した版が必要で、ComfyUI本体と同じPython環境に依存パッケージを入れて再起動します。

**RTX 3060 12GBでの見立て:** ノードの公開資料では、LargeのBF16重みだけで約6.1GiB、FP32では約12.3GiBです。量子化INT4はAmpere以降（CC 8.0以上）を要件としており、Ampere世代のRTX 3060は候補になります。ただし、これは重み・量子化方式の要件で、推論時の総VRAM、速度、音質を3060で実測した結果ではありません。小型のv4.1-Smallから始めるのが現実的です。ノードの依存関係が既存ComfyUI環境に合うかも先に確認します。

**実用上の示唆・注意:** キャプションで話し方を指定し、参照音声を使わずに音声を作れる点は動画ワークフローのナレーション下書きに有用です。一方、LargeモデルはGemma系ライセンス、小型モデルはMITライセンスで条件が異なります。ノード自体のMITライセンスとモデル重みのライセンスを混同せず、利用モデルごとに確認してください。投稿およびREADMEに3060での速度・音質ベンチマークはありません。

### 2. MiniMax H3-ImageのGGUF版とstable-diffusion.cpp

- Pushbullet受信: 2026-11-16 05:17 JST
- Xtracticle投稿日時: 2026-11-15 18:13 JST（API表示: Nov 15, 2026, 9:13 AM UTC）
- [元投稿](https://x.com/mapte_fireball/status/2121894330705334559) · [Xtracticle本文・スレッド](https://xtracticle.com/mapte_fireball/status/2121894330705334559/)
- [GGUF配布ページと測定条件](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF) · [stable-diffusion.cppのMiniMax H3ガイド](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md) · [MiniMax公式H3-Imageモデル](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)

**投稿の内容:** MiniMax H3-Imageの量子化版をstable-diffusion.cppで動かす方法の紹介です。投稿者は、Q4_K_M（約11.4GB）のGGUFを使い、10GB RTX 3080で1024×1024画像を約61秒で生成した例を示しています。また、画像編集にも対応すると説明しています。

**一次情報による確認:** 配布ページは対象を画像生成・画像編集用のH3-Imageと明記し、stable-diffusion.cpp `master-1088`以降で変換済みモデルが読み込めるとしています。RTX 3080の測定条件はVulkan、システムRAM 32GB、Q2_K_Mテキストエンコーダー、`--auto-fit on`、`--max-vram 6`、6 stepsです。同じ条件のQ4_K_Mでは1024×1024が合計61秒（サンプリング38秒）、2048×2048が77秒、1024×1024の編集が76秒とされています。これは配布者自身の測定で、独立検証ではありません。

**RTX 3060 12GBでの見立て:** 10GBのRTX 3080でシステムRAMへオフロードする条件の測定があるため、12GBカードで試す材料にはなりますが、RTX 3060で同じ速度が出る根拠にはなりません。Q4_K_Mの11.4GB、Q3_K_Mの8.77GBは拡散モデルファイルの容量です。別途VAEとテキストエンコーダーが必要で、テキストエンコーダーQ2_K_Mも13.1GBあります。ファイル容量をそのまま必要VRAM量とみなさず、`--max-vram`とCPUオフロードを含めて考える必要があります。

**実用上の示唆・注意:** ComfyUI以外で静止画生成・編集を試す選択肢が増えました。動画／音声を生成するH3とは別のモデルであり、H3動画の16GB VRAM要件や速度データとは比較しません。配布ページは元のMiniMax H3-Image Community Licenseを適用するとしています。量子化版のライセンスも元モデルに従うため、使用前に地域・商用条件を確認してください。

### 3. MiniMax H3-ImageのCharacter-Swap

- Pushbullet受信: 2026-11-16 05:01 JST
- Xtracticle投稿日時: 2026-11-16 00:37 JST（API表示: Nov 15, 2026, 3:37 PM UTC）
- [元投稿](https://x.com/SD_Tutorial/status/2121990972112515173) · [Xtracticle本文](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/)
- 投稿が示す[H3-Image Character-Swapモデル](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap) · [元の155MB LoRA配布元](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)

**投稿の内容:** シーン画像とキャラクター参照画像を入力し、置換対象を指定すると、背景・照明・他の人物・ポーズを保ちながら人物を差し替えるというH3-Image派生モデルの紹介です。

**一次情報による確認:** 投稿リンク先の`akhaliq/MiniMax-H3-Image-Character-Swap`は、LoRA単体ではなく、動画向けCharacter-Swap LoRAをH3-ImageのDiTへ統合したフルサイズのマージ済みチェックポイントです。モデルカードは、別配布の155MBアダプターをComfyUIで使う選択肢も示しています。カードにある比較では17例中14例でマージ版が選好されましたが、評価者は1人で、広範な独立ベンチマークではありません。作者の説明でも、学習したLoRAは元来動画向けであり、画像モデルへの移植検証は限られたケースです。

**RTX 3060 12GBでの見立て:** マージ済みフルチェックポイントはモデル全体を取得する必要があり、3060 12GBで扱えるという測定は確認できませんでした。155MB LoRA単体なら追加ストレージは小さくできますが、ベースとなるH3-Image自体の推論メモリは必要です。LoRAファイルが小さいことを、モデル全体が軽いことと取り違えないでください。

**実用上の示唆・注意:** ComfyUIで試す場合は、統合済みチェックポイントとLoRA単体のどちらを使うのかを先に決め、対応するH3-Image構成・ワークフローと重み形式を照合します。モデルカードはポーズ・視線の維持を意図した仕様とし、極端な横顔、小さな顔、遮蔽では崩れる可能性を挙げています。また、実在人物の肖像・同意、MiniMax H3-Image Community Licenseの地域・商用条件に注意が必要です。

## 横断的な整理

3件のうち2件はH3-Imageの画像生成・編集をローカル利用する話題で、別々の入口を示します。GGUF版はstable-diffusion.cppで量子化推論し、Character-Swapは画像モデルへ追加学習差分を統合またはLoRAとして適用します。前者のGPU測定はRTX 3080・32GB RAMの配布者測定、後者のキャラクター保持評価は限定的な作者評価であり、3060上での再現性は未確認です。残るIrodori-TTSは日本語音声生成のComfyUI連携で、H3の機能とは無関係です。

## 取得できなかった情報

- 3投稿ともXtracticle本文・スレッドを取得しました。投稿内で参照された配布元・リポジトリも確認しました。
- Irodori-TTSノードのRTX 3060での実測速度・ピークVRAM・音質比較は確認できませんでした。
- H3-Image GGUFのRTX 3060での実測は確認できませんでした。RTX 3080測定は配布者の単一環境に限られます。
- Character-Swapの独立した広範囲評価、およびRTX 3060での実測は確認できませんでした。

## 出典

- [X: Irodori-TTS ComfyUIノード](https://x.com/aiaicreate/status/2121577619481416037) · [Xtracticle](https://xtracticle.com/aiaicreate/status/2121577619481416037/) · [ComfyUIノード](https://github.com/hybskgks28275/ComfyUI-IrodoriTTS) · [Irodori-TTS](https://github.com/Aratako/Irodori-TTS) · [v4.1-Smallモデルカード](https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small) · [v4-Largeモデルカード](https://huggingface.co/Aratako/Irodori-TTS-v4-Large)
- [X: MiniMax H3-Image GGUF](https://x.com/mapte_fireball/status/2121894330705334559) · [Xtracticle](https://xtracticle.com/mapte_fireball/status/2121894330705334559/) · [GGUF配布元・測定条件](https://huggingface.co/Hearthscale/MiniMax-H3-Image-GGUF) · [stable-diffusion.cppガイド](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md) · [MiniMax公式H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)
- [X: H3-Image Character-Swap](https://x.com/SD_Tutorial/status/2121990972112515173) · [Xtracticle](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/) · [マージ済みモデルカード](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap) · [LoRA単体](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)
- 差分比較: [2026-11-07 MiniMax調査レポート](2026-11-07_MiniMax_Report.md) · [2026-11-05 X投稿レポート](2026-11-05_X_Posts_Report.md)
