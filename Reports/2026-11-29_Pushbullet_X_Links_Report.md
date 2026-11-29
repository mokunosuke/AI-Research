# Pushbulletで受信したXリンク3件の調査レポート

## 概要

- 対象: Pushbulletで2026-11-28（日本時間）に受信したX投稿3件
- 調査日: 2026-11-29（JST）
- 取得方法: 指定スクリプトでPushbullet APIを検索し、Xtracticle Markdown APIから投稿本文を取得。関連するGitHub公式リポジトリとnote記事も確認した。
- 全体の要点: TVチューナー用ドライバーの更新、オープンソースツール10選の紹介、MiniMax H3をComfyUIで高速化する検証が含まれていた。投稿の「完全に合法」「無料」「32秒」といった表現には、利用条件や計測条件の限定がある。

投稿日時はXtracticleの投稿IDに含まれる時刻をUTCとして読み、日本時間（UTC+9）に換算した。受信時刻はPushbulletの記録をそのまま記載した。

## 記事・投稿ごとの要約

### 1. PIX-DT295(W)/DT195(W)対応とヌルパケット除去

- 受信: 2026-11-28 23:10 JST
- 投稿: 2026-11-28 22:56 JST
- [X投稿](https://x.com/Tori5ya/status/2126676506823016649) / [Xtracticle](https://xtracticle.com/Tori5ya/status/2126676506823016649/)
- Pushbulletにタイトルはなく、投稿本文からタイトルを付けた。

#### 投稿内容

投稿は、pix-dt295の更新でPIX-DT295(W)とPIX-DT195(W)に対応し、地上デジタル放送の録画でヌルパケット（PID 0x1FFF）を破棄する変更が入ったとしている。従来は他ドライバーより録画ファイルが約1.8倍大きくなることがあったため、投稿者は更新を検討している。

#### 一次情報による確認

[pix-dt295のREADME](https://github.com/smpn2/pix-dt295)は、PIX-DT295(W)とPIX-DT195(W)向けのユーザーモードドライバー／ユーティリティであること、WindowsとLinuxで使える機能、raw-TSモードでは暗号化されたままのTSを出力し、B-CAS解除をホスト側で行うことを説明している。[変更履歴0.7.0](https://github.com/smpn2/pix-dt295/blob/main/CHANGELOG.md)には、PIX-DT295W・PIX-DT195(W)対応と、PID 0x1FFFを捨てて地デジ録画サイズを抑える変更が記載されている。約1.8倍という比較値も同変更履歴に記載されている。

#### 実用上の示唆・留意点

対応機種と動作モードをREADMEで確認してから更新する。READMEは一部の機種組み合わせが実機未確認であること、パラボラアンテナのLNBへ給電しないことも明記している。raw-TSモードでは録画データがスクランブルされたままなので、利用する録画・視聴ソフト側のB-CAS処理も必要になる。

### 2. 「違法に見えるが合法」と紹介されたGitHubリポジトリ10選

- 受信: 2026-11-28 13:25 JST
- 投稿: 2026-11-28 01:25 JST
- [X投稿](https://x.com/Liyana_Coder/status/2126351597748031554) / [Xtracticle](https://xtracticle.com/Liyana_Coder/status/2126351597748031554/)
- Pushbulletにタイトルはなく、投稿本文からタイトルを付けた。

#### 投稿内容

yt-dlp、Ollama、Fooocus、Whisper、Plausible、AppFlowy、Penpot、n8n、Cal.com、Bitwardenを、各種有料サービスに代わる無料・オープンソースのツールとして紹介する投稿。機能の概要は以下のとおり。

| リポジトリ | 投稿が紹介する用途 | 確認したライセンス・提供形態 |
|---|---|---|
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 動画・音声の取得 | リポジトリはUnlicense。取得対象の利用権やサービス規約とは別問題。 |
| [Ollama](https://github.com/ollama/ollama) | ローカルでのAIモデル実行 | リポジトリのコードはMIT。個々のモデルの利用条件は別途確認が必要。 |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | 画像生成 | GPL-3.0。READMEでは現状をバグ修正中心の限定的な長期サポートとしている。 |
| [Whisper](https://github.com/openai/whisper) | 音声認識・翻訳 | コードとモデル重みはMITとREADMEに記載。 |
| [Plausible](https://github.com/plausible/analytics) | Webアクセス解析 | AGPL-3.0。Community Editionのセルフホストは無料、管理されたクラウド版は有料サブスクリプション。 |
| [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | ノート・業務ワークスペース | GitHubリポジトリはAGPL-3.0。セルフホスト手段も案内されている。 |
| [Penpot](https://github.com/penpot/penpot) | UI・プロダクトデザイン | リポジトリはMPL-2.0。セルフホストとクラウド利用を提供。 |
| [n8n](https://github.com/n8n-io/n8n) | ワークフロー自動化 | Sustainable Use LicenseとEnterprise Licenseによるfair-code。ソース公開・セルフホスト可能だが、一般的なオープンソースライセンスとは異なる。 |
| [Cal.com / Cal.diy](https://github.com/calcom/cal.com) | 予約・スケジュール調整 | リンク先はCal.diyへ転送される。Cal.diyはMITのセルフホスト向けコミュニティ版で、READMEは個人・非本番用途を推奨している。 |
| [Bitwarden Server](https://github.com/bitwarden/server) | パスワード管理サービスのバックエンド | サーバーリポジトリはAGPL-3.0。投稿の「無料」は製品・提供形態全体に一律には当てはまらない。 |

#### 背景と確認結果

GitHub上でソースが公開され、利用ライセンスが設定されていることは、各リポジトリのコードをそのライセンス条件に従って扱えることを示す。一方、それだけでは、ソフトを使って取得・生成・保存するコンテンツの権利や、外部サービスの利用規約まで包括的に許可されたことにはならない。

特にyt-dlpについて、[YouTube利用規約](https://www.youtube.com/t/terms)は、サービスが明示的に許可する場合、YouTubeと権利者の事前許可がある場合、または適用法で認められる場合を除き、コンテンツのダウンロード等を制限している。したがって、投稿の「すべて合法」という断定は、利用先・コンテンツ・権利・地域ごとの条件を無視しており、確認できない。

#### 実用上の示唆・留意点

候補選定には便利な一覧だが、導入前に各リポジトリのライセンス、クラウド版とセルフホスト版の料金、モデルやプラグインの個別条件を確認する。ダウンロードや再配布は、対象サービスの規約と権利者の許諾、適用法に照らして判断する。「無料」「オープンソース」「合法」は同じ意味ではない。

### 3. MiniMax H3 pi-H3で5秒動画を高速生成するComfyUI構成

- 受信: 2026-11-28 12:09 JST
- 投稿: 2026-11-28 07:23 JST
- [X投稿](https://x.com/sep_is_heim/status/2126441726504288596) / [Xtracticle](https://xtracticle.com/sep_is_heim/status/2126441726504288596/)
- [元記事（note）](https://note.com/sepiablue/n/n825b73d93452)
- 元記事公開: 2026-11-28（noteのページ表示は07:22 JST）
- [公開ワークフローとベンチマーク](https://github.com/sepiablue-ai/ComfyUI-H3-piFlow-X2-Stream)

#### 投稿・記事の内容

pi-H3の2-step蒸留アダプター、Spark-H3のスパースアテンション、INT8 X2 VAEとNVENC保存を組み合わせたComfyUI構成を紹介している。note記事の計測では、RTX 4070 12GBで音声付き5秒・1088×1920の動画を、事前マージ版で32.3秒、動的LoRA版で35.7秒で生成した。RTX 3060 12GBではそれぞれ60.6秒、67.0秒。

#### 一次情報・ベンチマーク条件

公開リポジトリは、生成を544×960で行い、X2 VAEで1088×1920にして保存する構成と説明している。RTX 4070の32.3秒はモデル読込済みの2回目の実行で、同じ画像・プロンプト・seedを使った測定。プロンプトを変えるとテキストエンコーダー処理などが加わり、記事とリポジトリの追加計測では約44〜45秒となる。基準の公式pi-H3 DWDワークフローで1088×1920を直接生成した場合は189秒と報告している。

ワークフローはGPL-3.0。公開リポジトリにはワークフローと導入用スクリプトがあるが、モデル重みは同梱されず、利用者が個別の配布元から用意する必要がある。RTX 50シリーズ向けワークフローも用意されるが、同リポジトリは実機で未検証としている。

#### 実用上の示唆・留意点

32.3秒は条件を限定した最速値であり、毎回プロンプトを変える通常の使い方では約45秒が目安。VRAM 12GB環境でもピーク使用量が約11.6〜11.8GBと記載され、余裕は小さい。記事では、高速アクション、14秒の長尺、日本語歌唱などで画質・音声に問題が出る例も挙げている。まずは変換不要版から試し、利用環境・モデル条件・出力品質を自分のケースで確認するのが妥当。

## 横断的な整理

3件はいずれも、投稿の短い訴求をそのまま一般化せず、公式リポジトリや元記事の条件に戻して読む必要がある。ドライバーの対応機種、ツールのライセンスと提供形態、生成速度の測定条件を分けて確認すると、更新や導入の判断に使いやすい。

## 取得できなかった情報

3件すべての投稿本文をXtracticleで取得できた。MiniMax H3のnote記事本文と、各項目に関係する一次情報も確認できた。本文未取得のURLはない。

## 出典

- Xtracticle: [PIX-DT295/DT195投稿](https://xtracticle.com/Tori5ya/status/2126676506823016649/)、[GitHubツール一覧投稿](https://xtracticle.com/Liyana_Coder/status/2126351597748031554/)、[MiniMax H3投稿](https://xtracticle.com/sep_is_heim/status/2126441726504288596/)
- pix-dt295: [README](https://github.com/smpn2/pix-dt295)、[変更履歴](https://github.com/smpn2/pix-dt295/blob/main/CHANGELOG.md)
- 10リポジトリ一覧: [yt-dlp](https://github.com/yt-dlp/yt-dlp)、[Ollama](https://github.com/ollama/ollama)、[Fooocus](https://github.com/lllyasviel/Fooocus)、[Whisper](https://github.com/openai/whisper)、[Plausible](https://github.com/plausible/analytics)、[AppFlowy](https://github.com/AppFlowy-IO/AppFlowy)、[Penpot](https://github.com/penpot/penpot)、[n8n](https://github.com/n8n-io/n8n)、[Cal.diy](https://github.com/calcom/cal.diy)、[Bitwarden Server](https://github.com/bitwarden/server)
- 利用条件: [YouTube利用規約](https://www.youtube.com/t/terms)
- MiniMax H3: [note元記事](https://note.com/sepiablue/n/n825b73d93452)、[公開ワークフロー・ベンチマーク・ライセンス](https://github.com/sepiablue-ai/ComfyUI-H3-piFlow-X2-Stream)
