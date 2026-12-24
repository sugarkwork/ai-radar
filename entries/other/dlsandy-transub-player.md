---
name: "Transub Player"
genre: "other"
url: "https://github.com/dlsandy/Transub-Player"
repo: "dlsandy/Transub-Player"
license: "unknown"
stars: 1984
language: "C#"
created: "2026-09-01"
updated: "2026-12-18"
forks: 164
open_issues: 2
commits_30d: 25
commit_cadence: "daily"
commits_90d: 33
size_kb: 4401
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上で不明で、READMEにも利用条件の記載を確認できない。Windows向け手順は記載あり。macOS版はApple Silicon向けのearly版で、Intel/Rosettaは対象外とREADMEに記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123096897707802723"]
fetched_at: "2026-12-24T06:03:19.133426+00:00"
---

# Transub Player

## 出来ること

- ローカル動画やネットワークストリームを再生しながらWhisperで字幕を生成し、翻訳・原文・二言語表示を切り替えられる。READMEには、シーンに応じた色調整、3D LUT、映像補正、ストリーム録画なども記載されている。

## 目的・背景

- 字幕ファイルがない外国語の動画を視聴中に字幕化し、翻訳や原文と併せて表示するプレイヤーとして説明されている。字幕の公開品質を整える用途は姉妹製品Transubの役割とされ、Playerは字幕制作ツールではないとREADMEに記載。

## 依存関係

- README記載の構成は、WindowsのWPF、動画再生用in-process libmpv、音声認識用whisper.cpp/GGML turbo、翻訳用llama-serverとHy-MTまたはTranslateGemma GGUF。モデルは必要時にダウンロードする。

## 実行条件

- Windows 10/11に対応し、インストーラーまたはportable ZIPから導入する手順がREADMEにある。ソースからの実行にはWindowsと.NET SDKが必要で、初回にlibmpvとモデル取得のためネットワーク接続が必要。macOSはApple Silicon向けearly版として記載され、Intel/Rosettaは対象外。

対応言語: 翻訳先として簡体字中国語、繁体字中国語、日本語、韓国語、英語、スペイン語、ブラジルポルトガル語、ロシア語をREADMEに記載。（出典: https://github.com/dlsandy/Transub-Player）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからWindowsインストーラーまたはportable ZIPを取得し、初回セットアップを完了する。動画を開くと、未導入の認識・翻訳モデルについて案内が表示される。字幕が生成されたら、1/2/3キーで翻訳・原文・二言語表示を切り替える。

## 変更履歴

- 2026-12-24: 初回登録
