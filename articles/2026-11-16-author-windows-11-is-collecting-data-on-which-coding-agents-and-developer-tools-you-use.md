---
name: "Windows 11 Is Collecting Data on Which Coding Agents and Developer Tools You Use"
genre: "article"
url: "https://xusheng.dev/posts/windows-coding-agent-telemetry/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "作者の検証環境では送信用キューへの格納を確認したと報告されている。すべての Windows 11 環境で同じ機能が有効とは確認されていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/neuronxwhite/status/2122537225686597708"]
fetched_at: "2026-12-22T13:03:38.992979+00:00"
---

# Windows 11 Is Collecting Data on Which Coding Agents and Developer Tools You Use

## テーマ

- Windows 11 の MissionControlAggregator がコーディングエージェントや開発ツールの利用情報を診断イベントに集約する仕組みと、オプションの診断データ設定を扱う。

## 著者の主張

- Xusheng Li は、Claude Code、Codex、Copilot、Cursor などの実行ファイル名が DLL 内で照合されると報告している。cmd.exe を codex.exe に改名して実行した際にも Codex の利用情報が記録されたという。調査した報告にはプロンプトやソースコードを見つけなかったとしている。

## 裏取り・注意点

- 作者は DiagTrack の送信用キューで isRequired=false のイベントを確認したと報告している。米国設定でのオプション診断データの初期状態は作者の環境での結果。機能の有効状態には環境差がある。Microsoft の案内では、Windows 11 の［設定］→［プライバシーとセキュリティ］→［診断とフィードバック］で診断データの選択を変更できる。組織管理端末では変更できない場合がある。必須の診断データは引き続き送信される。実機での再現性・実用性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者の記事 https://xusheng.dev/posts/windows-coding-agent-telemetry/
Microsoft の設定案内 https://support.microsoft.com/en-us/windows/privacy/diagnostics-feedback-and-privacy-in-windows

## 変更履歴

- 2026-12-22: 初回登録
