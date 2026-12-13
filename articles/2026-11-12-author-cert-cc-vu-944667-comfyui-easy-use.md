---
name: "CERT/CC VU#944667：ComfyUI-Easy-Useの未認証パストラバーサル脆弱性"
genre: "article"
url: "https://www.kb.cert.org/vuls/id/944667"
published: "2026-11-12"
flags: []
type: "article"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/sep_is_heim/status/2121486093204050158"]
fetched_at: "2026-12-13T21:19:50.395520+00:00"
---

# CERT/CC VU#944667：ComfyUI-Easy-Useの未認証パストラバーサル脆弱性

## テーマ

- ComfyUI-Easy-Useの`save_preview()`にある未認証パストラバーサル脆弱性（CVE-2026-123790）。CERT/CCは、外部から到達可能なComfyUIでの影響と対処方法を説明している。

## 著者の主張

- CERT/CCによると、影響を受ける環境では、攻撃者が入力ディレクトリに置いたPythonファイルを、`save_preview()`経由でカスタムノードの`__init__.py`に上書きできる。ComfyUI再起動時にそのコードが読み込まれ、ComfyUIプロセスの権限で実行される可能性がある。記事は、ComfyUI-Easy-Use 1.4.1以前を対象として示し、拡張機能の削除または信頼できる利用者へのネットワークアクセス制限を緩和策として挙げている。また、修正はmainのコミット`8a0f2fc412`で公開されたとしている。

## 裏取り・注意点

- CERT/CCの記録には、報告者が1.4.1までのバージョンで脆弱性を確認したとある。公式リポジトリの該当コミットを確認すると、プレビュー経路を含む変更が記録されている。CERT/CCは固定版のリリース番号を示していないため、特定のリリースが修正済みかはこの資料だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- CERT/CC VU#944667（2026-11-12公開）: https://www.kb.cert.org/vuls/id/944667
公式リポジトリの修正コミット: https://github.com/yolain/ComfyUI-Easy-Use/commit/8a0f2fc412c1c6f9109e9392064800a87a706775

## 変更履歴

- 2026-12-13: 初回登録
