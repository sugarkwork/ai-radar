---
name: "xiaoke.ai"
genre: "agent-framework"
url: "https://github.com/liupig/xiaokeai"
repo: "liupig/xiaokeai"
license: "Apache-2.0"
stars: 598
language: "Python"
created: "2026-09-05"
updated: "2026-12-26"
forks: 58
open_issues: 3
commits_30d: 25
commit_cadence: "daily"
commits_90d: 100
size_kb: 362951
archived: false
flags: ["unverified"]
risk_notes: "クラウドサービスを設定した場合、そのサービスには対応するリクエストが送信されます。READMEの機能説明を記載しており、独立した実機検証は行っていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125235492320948642"]
fetched_at: "2026-12-28T03:34:25.371526+00:00"
---

# xiaoke.ai

## 出来ること

- 3Dキャラクターをデスクトップ上に表示し、音声会話、リップシンク、表情・動作・ダンスを組み合わせられるコンパニオンアプリです。VRM、MMD/PMX、GLB、Live2D/Cubism（`.model3.json`）形式のモデルを読み込めます。SillyTavernのキャラクターカードとlorebookにも対応。会話、長期記憶、思い出、ローカルモデルの重みはPCに保存するとREADMEは説明しています。設定したクラウドサービスには、それぞれのリクエストが送信されます。

## 目的・背景

- テキストチャットに3D表示、音声、キャラクター表現を加えた、ローカル優先のデスクトップコンパニオンとして公開されています。READMEでは、好み・関係・約束を記憶して後の会話で参照する機能や、キャラクタージャーナルを紹介しています。これらはREADMEに記載された機能説明で、独立した実機検証結果ではありません。

## 依存関係

- Windows配布パックにはChromiumとPythonが含まれるとREADMEに記載されています。ローカル音声認識、埋め込み、画像認識などを使う場合はA・B両パックが必要です。ローカルQwen TTSにはNVIDIA GPUを推奨。モデルによっては初回準備時にダウンロードが必要です。

## 実行条件

- README記載の配布版はWindows 10以降が対象です。オンライン版は展開して`xiaoke-ai.exe`を起動し、Settings → AI ChatでVolcengine Arkのキーを設定します。ローカルA/B版は同じ親ディレクトリに展開し、A側の`xiaoke-ai.exe`を起動してプロバイダーとモデルを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows向け配布物をREADMEのDownload Windows欄から選びます。オンライン版は単独で展開して起動し、AI Chat設定でプロバイダーを設定します。ローカル音声・埋め込み・画像認識モデルを使う場合は、同じバージョンのA・Bパックを両方ダウンロードし、同じ親ディレクトリに展開してA側の実行ファイルを起動します。

## 変更履歴

- 2026-12-28: 初回登録
