---
name: "OpenPanelのWebhook JavaScriptテンプレートにおけるサンドボックス脱出（GHSA-8vg5-8rxw-wx38）"
genre: "article"
url: "https://github.com/Openpanel-dev/openpanel/security/advisories/GHSA-8vg5-8rxw-wx38"
published: "2026-12-21"
flags: ["malicious", "unverified"]
risk_notes: "advisoryには任意コード実行、ファイル書き込み、環境変数の読み取りを行う実証用ペイロードが掲載されている。登録内容では実行用コードを転載しない。 advisoryの投稿者は隔離コンテナで2回再現したと報告しているが、こちらで独立した再現・実用性の確認はしていない。影響バージョンはadvisory上で「< 3.38.0」とされる一方、詳細の試験対象としてv3.32.0とmainのコミット21e87d3が記載されているため、個別環境への適用は対象版を確認すること。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135246644853776634"]
fetched_at: "2026-12-22T19:57:48.228136+00:00"
---

# OpenPanelのWebhook JavaScriptテンプレートにおけるサンドボックス脱出（GHSA-8vg5-8rxw-wx38）

## テーマ

- OpenPanelのWebhook JavaScriptテンプレート検証を回避し、通知ワーカー上でコードを実行できるサンドボックス脱出脆弱性。advisoryは影響バージョンを3.38.0未満、修正版を3.38.0と記載している。

## 著者の主張

- advisory投稿者は、プロジェクトのwrite権限を持つ利用者がWebhookテンプレートと通知ルールを登録すると、該当イベント発生時にワーカー上で任意コードが実行され得ると説明。識別子のスコープ判定、許可メソッド名への関数再割り当て、vmコンテキストのホスト側constructor連鎖を原因として挙げ、隔離コンテナで検証コードを実行し、2回再現したと報告している。対策案として実際のスコープ解析、関数値の呼び出し制限、null-prototypeコンテキストと別の非特権UIDによる隔離を示す。これらはadvisory投稿者の説明・提案であり、独立実測ではない。

## 裏取り・注意点

- 公式READMEではOpenPanelをオープンソースのWeb・プロダクト分析基盤と説明し、セルフホストとDocker/Docker Compose等の開発前提を記載。advisoryのWebhookテンプレート脆弱性の詳細やセキュリティ条件はREADMEには見当たらず、advisory本文を根拠として扱った。再現手順は依存パッケージの追加、コードとケースファイルの作成、コンテナ内実行を含むが、掲載された攻撃ペイロードはここでは省略。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenPanel公式GitHub Security Advisory: https://github.com/Openpanel-dev/openpanel/security/advisories/GHSA-8vg5-8rxw-wx38
OpenPanel公式README: https://github.com/Openpanel-dev/openpanel/blob/main/README.md

## 変更履歴

- 2026-12-22: 初回登録
