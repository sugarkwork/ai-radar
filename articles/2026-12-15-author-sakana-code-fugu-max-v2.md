---
name: "Sakana Code と Fugu Max v2：進化するエージェントのループを閉じる"
genre: "article"
url: "https://sakana.ai/sakana-code-release/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "実用性・再現性は未確認（unverified）。ベンチマーク値、費用、比較結果はSakana AIの報告であり、記事記載の条件では他モデルの比較値は各提供元の評価に基づく。独立した再測定ではない。"
type: "article"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SakanaAILabs/status/2132653434994331760"]
fetched_at: "2026-12-15T15:49:28.068956+00:00"
---

# Sakana Code と Fugu Max v2：進化するエージェントのループを閉じる

## テーマ

- Sakana CodeとFugu Max v2を公開したSakana AIによる技術紹介記事。コーディングエージェントの機能・拡張性と、モデルとハーネスの共同進化構想、モデル単体およびハーネス込みのベンチマーク結果を説明する。

## 著者の主張

- 著者は、Sakana Codeがコードや参照ファイルを分析し、変更案を提示して、利用者の許可後にコマンドを実行すると説明する。文書・データセット・表計算ファイルから出典付きレポートやグラフを作成でき、Google Driveでは個別ファイルを選択できるという。コアエンジンとCLIはApache 2.0で公開され、プラグインによる制御ループ・ツール・ミドルウェア・UIの交換、設定画面からのシステムプロンプト確認・書き換え、WebAssemblyミドルウェアの利用に対応すると記載。Fugu Max v2は複数のモデルをタスクに応じて使い分け、障害や端末側の失敗時には応答途中で再ルーティングすると説明する。記事記載のモデル単体評価では、Terminal-Bench 4.0 72.2%、DeepSWE 85.0%、SWE-Atlas-QnA 76.9%など。ハーネス込みの評価ではSakana Code + Fugu Max v2の平均値をxhighで75.4%、highで72.1%と報告している。いずれも著者による説明・評価結果として扱う。

## 裏取り・注意点

- 公式記事はCLIの導入コマンドとして `curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh` を掲載し、CLIはmacOS・Linux、デスクトップアプリはmacOS向けと説明する。記事によれば開始にはSakana AIアカウントへのログインまたはAPI Platformへの登録が必要。APIのFugu Max v2料金は100万トークンあたり入力$1.00、出力$4.50、キャッシュ入力$0.10と記載されている。公式リポジトリREADMEも確認し、macOS・Linux向けCLI、CLI導入コマンド、Apache-2.0ライセンス、実験的ソフトウェアとの説明を照合した。READMEはCLIの実行要件としてcurl、tar、gzip、mktemp、sha256sumまたはshasumを挙げ、ログインまたはAPIキーによる認証を案内している。READMEの範囲では記事の説明と明確な矛盾は確認できなかった。ベンチマークの比較対象には第三者評価値を含み、記事自身も評価条件が各出典で異なると説明する。実用性・再現性および記事記載の性能・費用は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式記事: https://sakana.ai/sakana-code-release/\n公式リポジトリREADME: https://github.com/SakanaAI/SakanaCode

## 変更履歴

- 2026-12-15: 初回登録
