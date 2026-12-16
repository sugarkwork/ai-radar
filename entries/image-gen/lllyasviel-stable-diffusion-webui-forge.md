---
name: "Stable Diffusion WebUI Forge"
genre: "image-gen"
url: "https://github.com/lllyasviel/stable-diffusion-webui-forge"
repo: "lllyasviel/stable-diffusion-webui-forge"
flags: ["unverified"]
risk_notes: "READMEの機能状況表は作者による手動確認の記録で、記載された最終確認日は2024年7〜9月。現行環境での動作や性能は確認していない。"
stars: 13211
forks: 1694
open_issues: 1159
size_kb: 47477
language: "Python"
created: "2024-01-14"
updated: "2025-07-31"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:02:04.027583+00:00"
---

# Stable Diffusion WebUI Forge

## 出来ること

- Stable Diffusion WebUIを基盤にした画像生成WebUI。READMEは、リソース管理の最適化、推論の高速化、実験的な機能の検討をプロジェクトの目的として説明している。Fluxの量子化モデル対応などもREADMEに記載されている。これらは公式READMEの説明であり、現行環境での性能を独立に検証した結果ではない。

## 目的・背景

- Stable Diffusion WebUI上で開発を容易にし、リソース管理や推論を改善することを目指す。READMEによると、ForgeはSD-WebUI 1.10.1を基にしている。

## 依存関係

- READMEはワンクリックパッケージにGitとPythonが含まれると説明している。手動導入ではGitとPythonを用意してForgeリポジトリをcloneする手順が案内されている。

## 実行条件

- READMEにはCUDA 12.1 + PyTorch 2.3.1を推奨するワンクリックパッケージが掲載されている。CUDA 12.4 + PyTorch 2.4版については、MSVCに問題がある可能性とxformersが動作しない可能性が注記されている。GPUなどの最低要件はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、ワンクリックパッケージをダウンロードして展開し、`update.bat`を実行してから`run.bat`を実行する。READMEは、更新を実行しないと修正前のバージョンを使う可能性があると説明している。

## 変更履歴

- 2026-12-16: 初回登録
