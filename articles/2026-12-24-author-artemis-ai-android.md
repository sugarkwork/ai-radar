---
name: "ARTEMIS でAIエージェントによるAndroid端末の操作を試す"
genre: "article"
url: "https://note.com/npaka/n/n59b51850dde4"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事内のGemini以外のAPIキー利用可否とモデル切り替え条件は、今回確認した公式READMEでは詳細を確認できていない。記事に記載された手順の実用性・再現性は独立検証していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/junya108/status/2136945211083530697"]
fetched_at: "2026-12-27T01:15:43.492742+00:00"
---

# ARTEMIS でAIエージェントによるAndroid端末の操作を試す

## テーマ

- ARTEMISを使い、AIエージェントからAndroid端末を操作する手順を紹介する記事。MacにUSB接続したAndroid実機を例に、Web UIでの操作とCodexへのMCPサーバー登録を扱う。

## 著者の主張

- 著者は、自然言語によるAndroid操作、複数アプリをまたぐタスク、実機・エミュレータ対応、画面表示やログ収集、MCP連携などをARTEMISの特徴として説明している。記事では、Gemini APIキーの設定、バッテリー残量を調べるWeb UIの例、電卓を操作するMCPの例を掲載。AndroidWorldでの99%以上の完了率は開発元の報告として紹介している。

## 裏取り・注意点

- 記事本文には、端末の開発者向けオプションとUSBデバッグの有効化、ARTEMIS導入、APIキー設定、Web UI起動、MCP登録の手順が記載されている。公式リポジトリREADMEでもAndroid実機・エミュレータの接続、macOS/Linuxの起動手順、Web UI、Codexを含むMCP設定、Accessibility Helperの初回導入と削除、iOSがロードマップ上にあることを確認した。AndroidWorld 99%超は公式READMEにも記載された開発元の主張であり、独立実測ではない。記事の手順は実機で再現確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（手順と著者の説明）: https://note.com/npaka/n/n59b51850dde4
公式ARTEMIS README（機能、起動、MCP、Android対応、開発元ベンチマーク報告）: https://github.com/google/artemis

## 変更履歴

- 2026-12-27: 初回登録
