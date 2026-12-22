---
name: "ShortGPT"
genre: "video-gen"
url: "https://github.com/RayVentura/ShortGPT"
repo: "RayVentura/ShortGPT"
stars: 8276
forks: 1207
open_issues: 86
size_kb: 3907
language: "Python"
created: "2023-06-27"
updated: "2025-02-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/MarcButar/status/2122029363483066552"]
fetched_at: "2026-12-21T12:15:01.595966+00:00"
---

# ShortGPT

## 出来ること

- READMEによると、短尺動画の台本生成からレンダリングとYouTubeメタデータ作成、長尺動画の背景素材調達と字幕タイミング調整、動画の文字起こし・翻訳・吹き替え・字幕追加を扱う。EditingEngineはEditing Markup LanguageとJSONで編集処理を構成する。

## 目的・背景

- 動画制作、素材収集、音声合成、編集の自動化を目的とするPythonフレームワーク。作者はYouTubeやTikTok向けの制作を用途として挙げている。

## 依存関係

- READMEはMoviepyを編集・レンダリング、OpenAIを台本や編集プロンプト生成、ElevenLabsとEdgeTTSを音声合成、PexelsとBing Imageを素材収集、TinyDBを編集変数の永続化に使用すると説明する。ローカル起動にはDockerと.envファイルを使用する。各サービスの認証情報や料金条件の詳細はREADMEでは確認できない。

## 実行条件

- READMEにはDockerによるローカル実行とGoogle Colabの手順がある。ローカルではポート31415を公開し、.envを読み込む。GradioのWeb画面を使用すると説明されている。対応OSの明示はない。ライセンスはGitHubメタデータ上MIT。

対応言語: READMEはVoiceover / Content Creationについて、EdgeTTS使用時に英語、スペイン語、アラビア語、フランス語、ポーランド語、ドイツ語、イタリア語、ポルトガル語、ロシア語、中国語（北京語）、日本語、ヒンディー語、韓国語などを挙げる。（出典: https://github.com/RayVentura/ShortGPT）
日本語対応: READMEはEdgeTTSを用いるVoiceover / Content Creationの対応言語に日本語を明記する。音声認識入力や台本生成の日本語対応条件は明記していない。（出典: https://github.com/RayVentura/ShortGPT）

## 最短手順

- 1. リポジトリを取得し、installation-notes.mdを参照して.envを準備する。
2. リポジトリ直下で `docker build -t short_gpt_docker:latest .` を実行する。
3. `docker run -p 31415:31415 --env-file .env short_gpt_docker:latest` を実行する。
4. ローカルのポート31415のGradio画面を開く。
Colabを使う場合はREADMEの[ノートブック](https://colab.research.google.com/drive/1_2UKdpF6lqxCqWaAcZb3rwMVQqtbisdE?usp=sharing)を開き、セルを上から順に実行する。

## 変更履歴

- 2026-12-22: 初回登録
