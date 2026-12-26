---
name: "3d-shorts-skill-aiwithfz"
genre: "3d-motion"
url: "https://github.com/aiwithfz/3d-shorts-skill-aiwithfz"
repo: "aiwithfz/3d-shorts-skill-aiwithfz"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1528
archived: false
flags: ["unverified"]
risk_notes: "READMEの動作確認はWindows上のNVIDIA GPU環境で、Claude CodeおよびGoogle Antigravityを使った英語の30秒動画1本と記載。Mac/Linux向けコードは未実行。READMEにある性能・出力品質の説明は作者の記述で、独立検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136613210870677543"]
fetched_at: "2026-12-26T04:32:14.273396+00:00"
---

# 3d-shorts-skill-aiwithfz

## 出来ること

- 参照画像・動画から形状、素材感、光、カメラ、色のスタイルを読み取り、`style.json`に記録して、コードから新しいBlenderオブジェクトを作る。断面表現、落下・衝突する物体群、3D文字・矢印などにも対応するとREADMEに記載。縦型リール制作では台本、音声、ショット案、テスト画像、プレビュー、字幕・音付きMP4までの工程を案内する。

## 目的・背景

- 参照の見た目を手がかりに、元のキャラクター・ロゴ・名前・シーンそのものを取り込まず、独自のオブジェクトを作ることを目的とする。写真からの正確な3DスキャンやAI画像生成ではないとREADMEに説明がある。

## 依存関係

- README記載: Claude CodeまたはGoogle Antigravity、Python 3.10以上、`requirements.txt`の依存パッケージ、Blender 4.2以上、ffmpeg。GPUは任意。コンピューター音声を使う場合、台本テキストはMicrosoftのオンラインサービスへ送信される。

## 実行条件

- READMEの手順ではスキルのフォルダーをClaude CodeまたはAntigravityの所定のskillsフォルダーに配置し、新しいセッションでスキルチェックを実行する。Blenderとffmpegは自動検出され、通常と異なる場所にある場合は`BLENDER_PATH`と`FFMPEG_PATH`を設定する。GPUがない場合はレンダリングが遅くなる旨の警告が出ると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入方法: Claude Codeではリポジトリを`~/.claude/skills/3d-shorts-skill-aiwithfz`へcloneし、新しいセッションで`run the 3d-shorts skill check`を実行する。Antigravityでは作業フォルダー内の`.agents/skills/3d-shorts-skill-aiwithfz`へcloneし、同様にスキルチェックを実行する。その後、作りたい3Dリールを依頼して質問に回答する。オブジェクトだけを作る場合は説明された工程の3段階目で止められる。

## 変更履歴

- 2026-12-26: 初回登録
