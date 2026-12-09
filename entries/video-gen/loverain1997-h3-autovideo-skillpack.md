---
name: "H3 AutoVideo Skillpack"
genre: "video-gen"
url: "https://github.com/LoveRain1997/H3-AutoVideo-Skillpack"
repo: "LoveRain1997/H3-AutoVideo-Skillpack"
license: "unknown"
stars: 75
language: "Python"
created: "2026-12-02"
updated: "2026-12-09"
forks: 7
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 41188
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「動画生成速度が大幅に向上」「Qwen4-35B-A3Bで良好な作品を生成」という効果は、添付READMEでは確認できません。READMEは8GB VRAM向けの量子化重みを案内していますが、その条件での実用性・再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/LoveUolanda/status/2130361798436294689"]
fetched_at: "2026-12-09T19:37:16.628881+00:00"
---

# H3 AutoVideo Skillpack

## 出来ること

- MiniMax H3向けの制作支援スキルパック。Dance MV、短劇、動作移行、Galgameの制作フローを扱い、創作設計やプロンプト作成からComfyUIまたはTelaへの生成依頼、監視、成果物の取得までをまとめています。READMEによれば、推論はComfyUIまたはTelaが担当し、このパック自体は推論エンジンを実装しません。

## 目的・背景

- 素材や制作意図の分析、演出・振付設計、H3プロンプト作成、ワークフロー構築と実行を、追跡可能な工程として整理するプロジェクトです。画像・音楽分析やワークフロー分析などの機能もREADMEに記載されています。

## 依存関係

- 動画の実生成には、ComfyUIと対応するAPIワークフロー、またはTela実行ファイルと量子化重みが必要です。FFmpegは任意依存で、ない場合は動画セグメントを納品できても自動結合できず、Telaの継続セグメントで末尾フレームを取得する処理にも使えないとREADMEにあります。

## 実行条件

- READMEでは動画生成にPython 3.9以上と、ComfyUIサービスおよび対応APIワークフロー、またはTela実行ファイルと量子化重みを挙げています。Telaは動画生成のDance、Drama、Motion Transfer向けとされ、画像生成の経路はComfyUIのみです。画像・音楽の分析やプロンプト設計だけなら生成エンジンは不要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) リポジトリを取得して作業ディレクトリへ移動する（`git clone https://github.com/LoveRain1997/H3-AutoVideo-Skillpack.git`、`cd H3-AutoVideo-Skillpack`）。2) DeepSeek Harnessを使う場合、Windowsでは`install_dsh_skill.bat`、macOS/Linuxでは`bash install_dsh_skill.sh`を実行し、DSHを再起動する。スクリプトはSkill文書をコピーするもので、Runnerやツール、Schema、知識ベースはコピーしないため、リポジトリを残す。3) 実生成する場合はComfyUIまたはTelaを用意する。4) Agentに目標と素材パスを伝える。実生成時は設定概要を確認してから実行へ進む。

## 変更履歴

- 2026-12-09: 初回登録
