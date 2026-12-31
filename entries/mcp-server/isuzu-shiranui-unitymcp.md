---
name: "UnityMCP"
genre: "mcp-server"
url: "https://github.com/isuzu-shiranui/UnityMCP"
repo: "isuzu-shiranui/UnityMCP"
license: "MIT"
stars: 391
language: "C#"
created: "2025-04-16"
updated: "2026-12-30"
forks: 30
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 12315
archived: false
flags: ["unverified"]
risk_notes: "投稿の「無窗口运行Unity」や自律的なバックグラウンド開発ループの実現範囲は、添付READMEだけでは確認できない。READMEの性能値は作者記載の特定環境での測定で、独立検証されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Jackmudr/status/2138421374498861273"]
fetched_at: "2026-12-31T04:22:13.121586+00:00"
---

# UnityMCP

## 出来ること

- READMEによると、Unity Editor内で動作するMCPサーバーとCLIから、診断、アセットやシーンの作成・変更、描画診断、ビルド、C#スニペット実行、Editorへの入力シミュレーションなどを利用できる。`verify`は再コンパイルとエラー収集を行い、`--test`でテストも実行する。描画関連ツールは実効設定値、GPU統計、キャプチャ差分、描画コスト等を返すと説明されている。

## 目的・背景

- Unity Editorの操作や確認をMCPクライアントまたはCLIから行うための統合フレームワーク。READMEでは、MCPとCLIが同じツール・コードパスを使い、Claude CodeとCodexではCLI用スキルを利用できると説明されている。

## 依存関係

- README記載では`com.unity.nuget.newtonsoft-json` 3.2.1が依存として自動解決される。Git URLで導入する場合はGit 2.14.0以降が必要。CLIを`dotnet tool`で導入する場合は.NET 10 SDKが必要だが、ネイティブバイナリを使う方法では別ランタイム不要とされる。

## 実行条件

- Unity Editor 2022.3以降。CLIはWindows、macOS、Linuxに対応するとREADMEに記載。サーバーはEditor内で起動し、127.0.0.1にバインド、OPTIONS以外のリクエストにbearer tokenを要求する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unity Package Managerで「Add package from git URL」を選び、`https://github.com/isuzu-shiranui/UnityMCP.git?path=jp.shiranui-isuzu.unity-mcp`を指定する。続けてREADME記載のOS別手順、winget、GitHub ReleasesのいずれかでCLIを導入し、`isuzu-unity-cli setup`でClaude Code/Codex向けスキルを設定する。Editorでプロジェクトを開いた後、例として`isuzu-unity-cli projects`、`isuzu-unity-cli tools`、`isuzu-unity-cli verify`を実行する。

## 変更履歴

- 2026-12-31: 初回登録
