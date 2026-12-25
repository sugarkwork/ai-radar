---
name: "wx-cli"
genre: "other"
url: "https://github.com/pandorafuture/wx-cli"
flags: ["unverified"]
risk_notes: "READMEでは全文検索のsearchは非表示設定を自動適用しない。元投稿のローカル保持という説明には、Agentへの出力や明示的なネットワーク公開時のデータ取り扱いまで保証する根拠はない。鍵抽出にはSIP無効化が必要と記載され、macOSの保護機能が低下する。"
repo: "pandorafuture/wx-cli"
stars: 1291
forks: 572
open_issues: 9
size_kb: 502
language: "Rust"
created: "2026-06-04"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xGky/status/2123364695629578544"]
fetched_at: "2026-12-25T01:12:14.258172+00:00"
---

# wx-cli

## 出来ること

- WeChatのローカル履歴を連絡先・グループ・日時・種別で検索し、会話をJSONやテキストに出力するCLI。新着メッセージのwatch/SSE購読、画像・音声・動画の処理、REST API、Claude Code・Codex・Cursor向けAgent Skillを提供するとREADMEに記載。送受信機能はなく、既存のローカルデータを読む。

## 目的・背景

- 作者は、チャット履歴をAgentの検索・記憶補完・日報作成などに利用する用途を説明している。CLI、REST API、SSEから同じローカルデータにアクセスする構成。自動返信は別のAgent操作能力との組み合わせ例であり、wx-cli単体の送信機能ではない。

## 依存関係

- ソースビルドにはRustツールチェーンが必要。READMEのLLDB方式の鍵抽出にはDevToolsSecurity、_developerグループ、Xcode Command Line Toolsのlldbとpython3を使用する。音声抽出にはffmpegが必要。既存の鍵を手動登録する場合は鍵抽出時のSIP要件を回避できると記載。

## 実行条件

- Apple SiliconのmacOS、WeChat 4.1.7以上。鍵抽出はWeChatを再起動し、SIP無効化を要するとREADMEに記載。設定には鍵が保存され、復号済みDBはキャッシュに残る。REST APIの既定値は127.0.0.1:9100。外部公開例ではtokenを要求している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応環境で公式ReleasesのmacOS arm64版を配置するか、Rustでcargo build --releaseを実行。wx-cli doctorとwx-cli statusで環境を確認する。正当に利用できる既存のDB鍵がある場合はkey setで登録し、wx-cli decryptで復号する。wx-cli sessions --limit 10またはwx-cli search <关键词>で確認する。JSON出力には--format jsonを指定する。Agent連携の導入例はnpx skills add pandorafuture/wx-cli。

## 変更履歴

- 2026-12-25: 初回登録
