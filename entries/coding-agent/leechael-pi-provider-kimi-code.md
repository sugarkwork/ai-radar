---
name: "pi-provider-kimi-code"
genre: "coding-agent"
url: "https://github.com/Leechael/pi-provider-kimi-code"
repo: "Leechael/pi-provider-kimi-code"
license: "MIT"
stars: 91
language: "TypeScript"
created: "2026-02-05"
updated: "2026-12-27"
forks: 16
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 65
size_kb: 1250
archived: false
flags: ["unverified"]
risk_notes: "READMEにはKimi Code Planとの連携が記載されていますが、料金、各プランの利用上限、アカウントや支払い方法の要件は確認できません。機能説明はREADME上の記述で、独立した動作確認はありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138530750399955089"]
fetched_at: "2026-12-31T18:50:20.793445+00:00"
---

# pi-provider-kimi-code

## 出来ること

- READMEによると、PiにKimi Code向け機能を追加し、Kimi Code CLIとの認証情報共有、Kimi Files APIへの大きな画像のアップロード、Kimi側の検索・取得ツール、ツールスキーマの重複整理、リージョン選択に対応します。`KimiCode()`ファクトリを使った独自Piビルドへの組み込みも説明されています。

## 目的・背景

- READMEは、Pi内でKimi Codeの機能を使いたい場合にこの拡張を導入する位置づけとしています。Pi組み込みの`kimi-coding`プロバイダーはモデル検出、reasoning制御、OAuthログインに対応する一方、この拡張が扱うCLIとの認証共有、Files API経由の画像処理、Kimiネイティブツール、リージョン切り替えなどは別の機能として挙げられています。

## 依存関係

- READMEに記載された導入先はPiです。Oh My Pi（omp）ではバージョン19以降の導入コマンドも示されています。追加の依存関係は、提示されたREADME部分からは確認できません。

## 実行条件

- READMEには、PiがTypeScript拡張を直接読み込むためビルド手順は不要とあります。認証はPiの`/login kimi-coding`、既存の`kimi-code`セッション、または`KIMI_API_KEY`で扱う方法が記載されています。地域設定は`KIMI_CODE_REGION`または設定ファイルで指定でき、`mainland-cn`が既定値、`global`が選択肢です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのnpm導入例は`pi install npm:pi-provider-kimi-code`です。ローカルのチェックアウトを使う場合は`pi -e /path/to/pi-provider-kimi-code`。導入後、READMEにある認証方法のいずれかでKimi Codeの資格情報を設定します。

## 変更履歴

- 2026-12-31: 初回登録
