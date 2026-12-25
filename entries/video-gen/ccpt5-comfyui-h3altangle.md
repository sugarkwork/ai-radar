---
name: "ComfyUI-H3AltAngle"
genre: "video-gen"
url: "https://github.com/CCpt5/ComfyUI-H3AltAngle"
repo: "CCpt5/ComfyUI-H3AltAngle"
license: "MIT"
stars: 21
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 17353
archived: false
flags: ["unverified"]
risk_notes: "同一シーンの別視点生成、同期、品質、および通常の約3〜4倍という所要時間はREADMEの説明・報告で、独立した実測ではありません。READMEには追加Pythonパッケージ不要とありますが、ComfyUIのMiniMax H3組み込み対応と、README記載の4つのH3モデルファイルが必要です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2136359069107769355"]
fetched_at: "2026-12-25T18:20:00.455173+00:00"
---

# ComfyUI-H3AltAngle

## 出来ること

- 入力動画の片側を固定し、MiniMax H3で同じシーンの別カメラ視点をもう片側に生成するComfyUI用ノードとワークフローです。逆アングル、回り込み、横顔、俯瞰、クローズアップなどを指定でき、出力は新視点のみと両視点の動画です。機能や同期に関する説明はREADMEの記載で、独立実測はありません。

## 目的・背景

- READMEは、同じ瞬間・動作・タイミング・音に沿う別カメラ映像を作る方法として、キャンバスを分割する手法を説明しています。作者はこの手法をsiraxeのsplit-screen trickとして紹介し、保守や定期更新を約束しない現状共有のプロジェクトとしています。

## 依存関係

- READMEによると追加Pythonパッケージは不要です。ComfyUIの組み込みMiniMax H3対応と、ComfyUIのH3テンプレートで使われるFL2VAモデル、Qwen3-VLテキストエンコーダー（CLIP type `minimax`）、H3 video VAE、H3 audio VAEが必要です。

## 実行条件

- README記載の例ワークフローはSamplerCustomAdvanced、BasicGuider、`res_multistep`、20 steps、full denoiseを使用します。H3の24 fpsタイミングに合わせてフレームを扱い、30 fps動画でも音声同期を保つとREADMEは説明しています。短い連続ショットが向き、READMEは5〜12秒を目安として挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを`ComfyUI/custom_nodes/`にcloneしてComfyUIを再起動。2. `example_workflows/H3_Alt_Angle.json`を開く。3. Load Videoで動画を選択し、H3 Alt Angle Setupで開始位置と秒数を設定。4. H3 Alt Angle Promptに人物・場所・動作を記し、カメラ視点を選ぶ。5. Queueして出力を得る。

## 変更履歴

- 2026-12-25: 初回登録
