---
name: "Remove AI Watermarks"
genre: "other"
url: "https://github.com/wiltodelta/remove-ai-watermarks"
repo: "wiltodelta/remove-ai-watermarks"
license: "Apache-2.0"
stars: 6879
language: "Python"
created: "2026-03-25"
updated: "2026-12-27"
forks: 654
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 698743
archived: false
flags: ["unverified"]
risk_notes: "READMEは合法的に自分が所有するコンテンツ向けの研究プロジェクトと説明し、保証なし・利用者責任としています。また、中国など一部地域ではAIラベルの除去や関連ツールの提供が制限される場合があると記載されています。各検出・除去機能の実用性や再現性は独立確認していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130830858877861902"]
fetched_at: "2026-12-28T06:43:46.598119+00:00"
---

# Remove AI Watermarks

## 出来ること

- READMEは、画像・動画・音声・テキストについてAI由来の手がかりを調べ、対応するAIメタデータや可視マーク等を処理するCLIを案内しています。画像には来歴確認（`identify`）、メタデータ確認・除去、既知の可視AIマーク処理があり、音声や動画にも識別・メタデータ処理等のコマンドがあります。不可視マークの画像処理は再生成方式、動画では対応するSynthID・Seedance等の再生成処理がREADMEに記載されています。

## 目的・背景

- 作者は、AI来歴シグナルに関する研究プロジェクトであり、合法的に自分が所有するコンテンツ向けと説明しています。READMEには第三者の有料コンテンツを保護する透かしを対象にしない旨も記載されています。

## 依存関係

- READMEのタスク表では、基本パッケージにPillowが含まれると記載されています。画像メタデータ処理と可視画像ラベル処理はCPU、動画の可視マーク処理は対応環境で同梱FFmpeg、音声マーク確認はffmpegとffprobeを使うとされています。不可視画像処理の例としてNVIDIA GPUとCUDAが示されています。機能ごとの追加依存はinstallation modesを参照するよう案内されています。

## 実行条件

- READMEはPython 3.11〜3.14の新しい仮想環境での基本CLI確認例を掲載しています。画像メタデータや可視画像ラベルの処理はCPUで可能と記載され、不可視画像処理の例にはNVIDIA GPUとCUDAが必要です。動画処理の要件はモードにより異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の読み取り確認例は、`python -m pip install remove-ai-watermarks` の後、Pillowで生成タグ付きの空PNGを作り、`remove-ai-watermarks identify sample.png` を実行する手順です。READMEは、この例の判定が追加したタグに基づくと説明しています。自分の画像を確認する場合は `remove-ai-watermarks identify image.png` を実行するよう案内し、出所不明はインストール済みチェックで確定的なシグナルが見つからなかった意味としています。

## 変更履歴

- 2026-12-28: 初回登録
