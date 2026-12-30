---
name: "Oathburn"
genre: "other"
url: "https://github.com/Oathbreaker-AI/oathburn"
repo: "Oathbreaker-AI/oathburn"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "READMEが説明する機能・所要時間は作者側の記述。個別モデルでの効果や再現性は独立確認していない。"
stars: 585
forks: 153
open_issues: 3
size_kb: 3712
language: "Python"
created: "2026-11-28"
updated: "2026-12-30"
archived: false
commits_30d: 35
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/mingzi206/status/2138149490783867269"]
fetched_at: "2026-12-30T08:51:21.009506+00:00"
---

# Oathburn

## 出来ること

- 公式READMEは、言語モデルの拒否応答抑制を既定動作として説明し、設定例としてslop、ユーモア、迎合的な応答の抑制、感情的な傾向の変更、応答の短縮を挙げている。設定ファイルのほか、独自のscorer pluginを使える。作者の説明する機能であり、個別モデルでの効果は独立確認していない。

## 目的・背景

- READMEによると、OathburnはHereticのメンテナンスフォークで、Hereticの設定ファイル、プラグイン、再現可能なモデルとの互換性を保つ。モデルの内部構造を手作業で理解しなくても、設定に応じた変更を探索する設計と説明されている。

## 依存関係

- 公式READMEはPython 3.11以上と、使用するハードウェア向けにインストールしたPyTorch 2.6以上を前提としている。4-bit量子化にはbitsandbytesを使うと記載。Qwen 4にはtransformers 5.26以上が必要とされている。

## 実行条件

- ローカル環境で実行する。READMEは多くのdenseモデル、一部のmultimodalモデル、複数のMoEおよびhybrid構成をサポートすると説明している。新しい構造では設定のlayer_module_targets指定が必要な場合がある。RTX 3090で既定設定のQwen3-4B-Instruct-2507を処理する所要時間は約30〜40分という作者側の参考値。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.11以上と環境に合ったPyTorch 2.6以上を用意し、次を実行する。

```sh
pip install -U oathburn
oathburn Qwen/Qwen3-4B-Instruct-2507
```

別のモデルを処理する場合はモデルIDを置き換える。既定では拒否応答を抑制し、別の動作にはREADME掲載の設定ファイルまたは独自設定を選ぶ。

## 変更履歴

- 2026-12-30: 初回登録
