---
name: "Dubias"
genre: "eval"
url: "https://github.com/Ikaleio/dubias"
repo: "Ikaleio/dubias"
stars: 6229
forks: 192
open_issues: 11
size_kb: 592336
language: "TypeScript"
created: "2026-09-13"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 82
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2135082926983323983"]
fetched_at: "2026-12-21T21:29:56.485198+00:00"
---

# Dubias

## 出来ること

- API応答から得た整数列の傾向を参照ライブラリのモデル別サンプルと比較し、近いモデルを順位付けします。Web検出器、CLI、TypeScript・Rust・Go・PythonのSDKが案内されています。OpenAI Responses、Chat Completions、Anthropic Messagesに対応するとREADMEは説明しています。参照ライブラリに実際のモデルが含まれない場合は別モデルが首位になることがあり、スコアや信頼度だけでは応答モデルを証明できません。

## 目的・背景

- API提供者が表示と異なるモデルへリクエストを振り分ける可能性を調べるため、モデルごとに偏りが出る整数列の応答パターンを使って候補を照合するツールです。READMEは複数回の実行と他の証拠との比較を勧めています。

## 依存関係

- CLIはNode.jsまたはBunで実行できます。SDKはTypeScript、Rust、Go、Python版が案内されています。TypeScript SDKの初回ロードでは約7.3 MBの参照データをダウンロードしてキャッシュするとREADMEにあります。

## 実行条件

- CLIの例ではNode.js 22以降またはBun 1.5.0以降を使用します。Codex CLIモードはAPIキー不要と記載されています。Windowsでは`--codex-cli-path`でネイティブの`codex.exe`を指定し、npmの`.cmd` shimは非対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでCLIを実行する例：`npx lmfpd@latest -b https://api.example.com/v1 -k sk-xxx -m gpt-6-astra`。`-b`にAPIのベースURL、`-k`にAPIキー、`-m`にモデル名を指定します。READMEは利用前に免責事項を確認し、複数回実行して他の証拠と照合するよう案内しています。

## 変更履歴

- 2026-12-22: 初回登録
