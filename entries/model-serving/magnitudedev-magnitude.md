---
name: "Magnitude"
genre: "model-serving"
url: "https://github.com/magnitudedev/magnitude"
repo: "magnitudedev/magnitude"
license: "Apache-2.0"
stars: 8408
language: "Rust"
created: "2026-06-12"
updated: "2026-11-25"
forks: 605
open_issues: 49
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 185543
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Ollamaより2倍超高速」と主張しているが、比較条件や独立検証はこの資料では確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/akshay_pachaar/status/2125573832039891119"]
fetched_at: "2026-11-25T17:30:26.474088+00:00"
---

# Magnitude

> 出典の確認日時: 2026-11-25 17:29 UTC ～ 2026-11-25 17:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- オープンモデルをGPU・システムRAM・SSDに分散して実行する推論エンジン。READMEによると、Apple Silicon、NVIDIA、AMD、Intel GPUおよびCPUに対応し、Pi、OpenCode、Hermes、Codexなどのエージェントへ接続できる。その他のエージェントはOpenAI互換API経由で利用できると説明されている。

## 目的・背景

- 手元の一般的なMacやPCで大規模なオープンモデルを実行することを目指す。READMEでは、GPUメモリに収まりきらないモデルについて、利用頻度の高い部分をGPUやRAMに置き、残りをNVMe SSDから先読みすると説明している。

## 依存関係

- READMEで具体的な追加依存パッケージは確認できない。対応モデルはHugging FaceのGGUF形式のうち、サポート対象ファミリーとされている。

## 実行条件

- macOS、Linux、Windowsに対応。READMEにはmacOS Apple silicon/Intel、Windows x64、Linux x64およびARM64向けインストーラーが記載されている。GPUはApple Silicon、NVIDIA、AMD、Intelに対応し、GPUなしのCPU実行も可能と説明されている。モデルのアクティブなエキスパートを収めるVRAMが必要で、より多くのVRAM/RAMと高速なNVMe SSDが性能向上に役立つとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Get started」から利用環境に合うインストーラーを選ぶ。サーバー用途では、macOS/Linux向けに `curl -fsSL https://magnitude.dev/install.sh | sh`、Windows PowerShell向けに `irm https://magnitude.dev/install.ps1 | iex` のCLIインストール手順が示されている。モデルの選択やDocker導入はREADMEが案内する公式ドキュメントを参照。

## 変更履歴

- 2026-12-05: 初回登録
