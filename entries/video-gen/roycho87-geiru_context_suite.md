---
name: "Geiru Context Suite"
genre: "video-gen"
url: "https://github.com/roycho87/geiru_context_suite"
repo: "roycho87/geiru_context_suite"
license: "GPL-3.0"
stars: 245
language: "Python"
created: "2026-10-26"
updated: "2026-12-19"
forks: 16
open_issues: 0
commits_30d: 51
commit_cadence: "daily"
commits_90d: 100
size_kb: 23280
archived: false
flags: ["unverified"]
risk_notes: "README抜粋が途中で終わっているため、後続の説明・手順は未確認。作者報告の画質維持・明るさ比較は独立検証されていない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Machinedelusion/status/2122090516196012531"]
fetched_at: "2026-12-19T23:04:39.919915+00:00"
---

# Geiru Context Suite

## 出来ること

- 公式READMEによると、ComfyUI用ノードでMiniMax H3のクリップ連結や、重複ウィンドウを使った長尺レンダリングを構成できる。Geiru Contextで前クリップのフレーム・音声を保持し、Geiru Keystoneで初クリップの先頭フレームを各ショットに加える。Keystone Attention、Context Noiseなどのノードも用意されている。画質劣化を抑える効果や比較数値は作者の報告であり、独立検証結果ではない。

## 目的・背景

- READMEは、H3の各クリップを前クリップ末尾から続けると細部や色の損失が累積する問題を説明し、Keystoneで初クリップのフレームを各ショットへ戻す方法を提示している。

## 依存関係

- ComfyUIとMiniMax H3向けの利用を想定。Motion Context Adapterを使う場合はH3 Motion Context 0.9以降が必要。READMEは特定のTurbo LoRAでのテストを記載するが、他のTurboでは保持フレームの扱いが異なる可能性があるとしている。

## 実行条件

- README記載の配線例はGeiru Context → Geiru Context Noise →（Geiru Anchoring）→ Geiru Keystone →（Geiru Late Lock）→ sampler。モデルは各ノードを経由させ、最後にKeystone Attentionを通してguiderへ接続する。degradation_protectionは既定で有効と説明され、長い同一シーンではオン、カット付近ではオフを推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGeiru Toneido Defaultワークフローを開始点として案内。Geiru Contextではhead_framesを39、drop_lastを17とする設定を推奨し、シーンが変わる場合はKeystoneのsource_clipを新しいシーンを完全に示す最初のクリップへ変更する。39/17設定ではクリップ接続時に重複フレームを切り詰める必要がある。これらはREADME掲載手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-19: 初回登録
