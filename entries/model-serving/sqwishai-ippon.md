---
name: "ippon"
genre: "model-serving"
url: "https://github.com/sqwishai/ippon"
repo: "sqwishai/ippon"
license: "Apache-2.0"
stars: 163
language: "Python"
created: "2026-11-24"
updated: "2026-12-28"
forks: 11
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 76157
archived: false
flags: ["unverified"]
risk_notes: "速度・メモリ・ベンチマーク値はREADMEに記載された作者の測定主張で、独立検証は確認していない。モデルごとの利用条件は各モデルのライセンスに従う。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137541824734503287"]
fetched_at: "2026-12-29T01:47:46.531371+00:00"
---

# ippon

## 出来ること

- READMEによると、Apple silicon搭載Mac上で意思決定モデルをローカル実行し、テキスト・画像・音声・動画を扱える。Claude Code、Codex、Cursor、OpenCode、Pi、Hermesとの連携と、他のエージェント向けMCPサーバーを案内している。速度・メモリ効率や確率出力の忠実性に関する数値はREADMEの作者報告であり、独立検証済みの結果ではない。

## 目的・背景

- モデル提供元の実装と同じ確率出力を保ちながら、エージェントが使う意思決定モデルをMac上で実行するランタイムとして説明されている。READMEはモデル提供元のコードとの照合や、他ランタイムとの速度・メモリ比較を掲げる。

## 依存関係

- READMEのバッジはPython 3.11以上とmacOS Apple siliconを示す。導入手順は公式インストーラーを使う。個々のモデルのダウンロード・実行には、そのモデル作者のライセンスが適用される。

## 実行条件

- READMEに記載された対象はApple silicon搭載Mac、Python 3.11以上。モデルの選択は入力種別とMacの適合状況に応じて行う。モデルのサイズや利用可能なビルドはモデルごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `curl -fsSL https://sqwish.ai/ippon/install.sh | sh`。セットアップ後は `ippon recommend text --json` などで入力種別に合うモデルを選び、`ippon decide MODEL request.json --server` で判定を実行できる。Pythonからは `from ippon import Decider, YesNo` と `Decider.load(MODEL).decide(...)` を使う例が示されている。

## 変更履歴

- 2026-12-29: 初回登録
