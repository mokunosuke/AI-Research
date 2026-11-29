# Character Swap

## 調査概要

- 調査日: 2026-11-26（JST）
- 対象投稿: [Stable Diffusion TutorialsのX投稿](https://x.com/SD_Tutorial/status/2121990972112515173)
- Xtracticle取得: [投稿本文](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/)
- 投稿日時: Xtracticle表示では2026-11-15 15:37（表示タイムゾーン不明）
- 関連配布物: [akhaliq/MiniMax-H3-Image-Character-Swap](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap)

## 要約

投稿は、場面画像とキャラクター参照画像を入力し、置き換える人物を文章で指定するMiniMax H3 Image向けのCharacter Swapを紹介しています。説明では背景、照明、他の人物、ポーズを保った置換をうたっています。

リンク先は単なるLoRAファイルではありません。動画向けに学習されたCharacter Swap LoRAをH3 Imageの画像DiTへ融合したチェックポイント、元のLoRAファイル、Diffusers用LoRA、ComfyUIワークフローをまとめて配布しています。ComfyUIでは融合済みチェックポイントを使う方法が最も簡単で、LoRAノードや追加カスタムノードは不要です。

## 投稿とモデルの内容

投稿本文は、シーンをPicture 1、置換したいキャラクターをPicture 2として読み込み、場面内の対象人物を名前や服装・位置で指定する使い方を説明しています。[Xtracticleで取得した投稿](https://xtracticle.com/api/markdown/2121990972112515173)

Hugging Faceのモデルカードは、ベースのMiniMax H3 Imageと[Akatz LabsのCharacter Swap LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)を融合したモデルと説明しています。元のLoRAは動画向けRef2VAモデル用として公開されており、画像版への移植は実験的な派生です。融合版のほか、元の155 MB LoRAとDiffusers用173 MB LoRAも同梱されています。[モデルカード](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap) · [元LoRAのモデルカード](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)

| 使い方 | 配布ファイル | 特徴 |
| --- | --- | --- |
| ComfyUI融合版（推奨） | `comfyui/minimax_h3_image_character_swap_bf16.safetensors`（約40 GB） | LoRA効果がDiTへ融合済み。追加LoRAノード不要。 |
| ComfyUI単体LoRA | `lora/h3_character_swap_v1.5.safetensors`（約155 MB） | 既存のH3 Imageチェックポイントへ `LoraLoaderModelOnly` で適用。モデルカードは強度1.0を初期値として案内。 |
| Diffusers用LoRA | `lora/h3_image_character_swap_diffusers.safetensors`（約173 MB） | Diffusers形式のLoRAアダプター。 |

融合版は単体LoRAを複製したものではなく、完全なH3 ImageのDiTチェックポイントです。モデルカードは、208個の対象テンソルを検証してLoRA差分を融合したと説明しています。

## ComfyUIでの導入と実行

### 必要な環境とモデル

モデルカードの案内ではComfyUI 0.45.0以上、テンプレートパック0.11.104以上が必要です。付属ワークフローはComfyUI標準のMiniMax H3 Image編集グラフを土台に、キャラクター参照入力と置換用プロンプトを加えたものです。BFSNodesなどのカスタムノードは使いません。[配布ワークフロー](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap/blob/main/comfyui/workflows/minimax-h3-image-character-swap.json)

融合版を使う場合は、次のモデルを用意します。

| ファイル | 配置先 | 容量の目安 |
| --- | --- | ---: |
| `minimax_h3_image_character_swap_bf16.safetensors`（融合版、配布リポジトリの`comfyui/`内） | `ComfyUI/models/diffusion_models/` | 約40 GB |
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | `ComfyUI/models/text_encoders/` | 約25 GB |
| `minimax_h3_image_vae_fp16.safetensors` | `ComfyUI/models/vae/` | 約1.2 GB |
| `qwen3.5_9b_w4a8_gptq.safetensors`（プロンプト拡張用、任意） | `ComfyUI/models/text_encoders/` | 約7.3 GB |

必須3ファイルだけで約66 GB、任意のプロンプト拡張モデルを加えると約73 GBのモデル保存領域が必要です。テキストエンコーダーはComfy-Orgの[MiniMax H3モデルリポジトリ](https://huggingface.co/Comfy-Org/MiniMax-H3)、VAEと画像モデルは[MiniMax H3 Imageリポジトリ](https://huggingface.co/Comfy-Org/MiniMax-H3-Image)、任意のQwen3.5モデルは[Comfy-Org/Qwen3.5](https://huggingface.co/Comfy-Org/Qwen3.5)から取得できます。サイズはモデルカード記載の概算です。

### 生成手順

1. ComfyUIを0.45.0以上に更新し、テンプレートパック0.11.104以上を用意します。
2. 付属JSONワークフローをComfyUIのキャンバスへドラッグします。標準の「MiniMax-H3-Image: Image Edit」テンプレートを使う場合は、同等のノード構成にできます。
3. DiT/UNET Loaderで融合版の`minimax_h3_image_character_swap_bf16.safetensors`を選びます。モデルカードはこのファイルを標準のH3 Image BF16チェックポイントの置き換えとして扱います。
4. 1つ目のLoad Imageにシーン画像（`<Picture 1>`）、2つ目のLoad Imageに置換先キャラクターの参照画像（`<Picture 2>`）を設定します。参照画像は、顔・髪・衣装が見分けやすいものを選びます。
5. プロンプトで対象人物を特定し、残す要素を具体的に書きます。例: “Swap the man in the purple shirt in `<Picture 1>` with the character in `<Picture 2>`. Keep the replacement character's face, hair and outfit. Preserve the background, lighting, camera and all other people.”
6. 最初は4 MP程度で実行し、結果を確認します。ワークフロー内の初期設定は6 steps、CFG 1、Euler、Simple scheduler、denoise 1です。保存名の接頭辞は`minimax_h3_character_swap`です。
7. 顔・衣装・ポーズ・背景の保持を確認してから、必要に応じて解像度を上げます。モデルカード内のワークフローノートは約4〜20 MPを有効範囲、約16 MPを目安としています。高解像度ほどメモリ負荷が上がるため、まず低めの解像度で設定を確かめるのが実用的です。

### プロンプトの要点

- 置換する人物を服装、画面内の位置、性別表現などで特定します。複数人の写真なら「左から2人目」「黄色いセーターの人物」のように曖昧さを減らします。
- 参照キャラクターの顔、髪、衣装、必要なら絵柄を維持するよう明記します。
- シーン画像で保つもの（背景、照明、カメラ、他の人物）を列挙します。
- ポーズと視線はシーン側の人物に追従する設計です。モデルカードは、参照キャラクターに同じポーズ・位置・大きさ・視線を与えると説明しています。見た目の向きが不自然な場合は、ポーズや視線の指示文を調整します。

## 代替導入: 単体LoRAを使う場合

すでに対応するH3 Imageチェックポイントを使っており、融合版の約40 GBファイルを別に置きたくない場合は、配布リポジトリ内の`h3_character_swap_v1.5.safetensors`を`ComfyUI/models/loras/`に配置し、`LoraLoaderModelOnly`でH3 ImageのDiTに接続します。モデルカードは強度1.0を案内し、対象テンソル208個の一致を検証したとしています。融合版と単体LoRAを同時に適用すると効果を重ねることになるため、どちらか一方を使います。

## Diffusersでの利用と必要リソース

モデルカードのDiffusers手順は`diffusers==0.43.0`を指定し、`ModularPipeline`でコンポーネントをロードします。サンプルはシーンとキャラクター画像を `[scene_image, character_image]` の順で渡し、4 MP程度の生成を行います。モデルカードの見積もりでは、全コンポーネントをローカルに置く場合は約140 GB VRAM（DiT約66 GBとQwen3-VLエンコーダー約67 GB）が必要です。これは一般的な単GPU環境には大きいため、作者はテキストエンコーダーを別マシンで実行する方法も記載しています。ComfyUI融合版のVRAM必要量は同じページで定量化されていません。

## 性能の根拠と限界

- 投稿の説明はモデルカードにある用途説明と一致します。モデルカードには、アニメキャラクターを実写の横顔へ置換するケース、カフェ、全身シーンなどの作例が掲載されています。
- モデル作者は8つの難例で比較し、17件の三者比較では融合版が14件（82%）で選ばれたと報告しています。ただし、同じページが評価者は1人と明記し、統計的ベンチマークではなく選好の目安として読むよう注意しています。[比較データセット](https://huggingface.co/datasets/akhaliq/h3-image-swap-tests)
- 画像版は動画向けに学習したLoRAをH3 Imageへ移植した実験的な派生で、幅広い画像で独立検証されたものではありません。作者は、小さな顔、極端なポーズ、強い遮蔽などで崩れる可能性を記載しています。
- 作者はDiffusersでの推論を検証済みと説明する一方、ComfyUI用チェックポイントは同じ数学的融合であり、ComfyUIでの実行上の問題は別途報告してほしいとしています。したがって、ComfyUIの個別環境で同じ品質が必ず得られるとは確認できません。

## ライセンスと人物画像の扱い

配布リポジトリと元LoRAは、MiniMax H3 Image Community License Agreementを示しています。ライセンス本文では、適用地域からEU、英国、韓国、米国を除外しています。また、年換算売上が100万米ドルを超える場合、または第三者向けHosted Serviceを提供する場合は、MiniMaxの事前の書面承認を求めています。再配布にはライセンス文書の同梱などの条件があります。実際の利用前に[ライセンス全文](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap/blob/main/LICENSE)を確認してください。

ライセンスのAcceptable Use Policyは、本人の同意・許可・法的権利なしに他人になりすます利用を禁止しています。実在人物の画像を扱う場合は本人の同意と配布先の規約を確認してください。

## 混同しやすい別モデル

この投稿の`akhaliq/MiniMax-H3-Image-Character-Swap`は、画像1枚内の対象人物を文章で指定し、画像2の人物へ置き換える融合チェックポイント／LoRAです。11月26日分の別投稿にあった「Multiple by Color」LoRAとは別の配布物・ワークフローです。後者は赤・青・緑の色分けで複数対象を選択する独立した構成なので、ファイル、必要ノード、手順を混ぜないようにしてください。

## 出典

- [対象X投稿](https://x.com/SD_Tutorial/status/2121990972112515173)
- [Xtracticle本文](https://xtracticle.com/SD_Tutorial/status/2121990972112515173/)
- [Character Swap融合モデルとComfyUIワークフロー](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap)
- [融合モデルのLICENSE全文](https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap/blob/main/LICENSE)
- [元の動画向けCharacter Swap LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)
- [作者提供の比較データセット](https://huggingface.co/datasets/akhaliq/h3-image-swap-tests)
- [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)
- [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image)
- [ComfyUI公式のMiniMax H3 Image編集ワークフロー](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_minimax_h3_image_edit.json)
