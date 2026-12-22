---
name: "Gemini Helium Benchmark Results for Data Analysis"
genre: "article"
url: "https://plotly.com/blog/gemini-helium-plotly-data-analytics-bench/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。非公開の試験を各モデル1回ずつ実施した結果であり、独立した再現性や実用環境での費用は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134125662009258489"]
fetched_at: "2026-12-22T14:28:27.594824+00:00"
---

# Gemini Helium Benchmark Results for Data Analysis

## テーマ

- Plotly Studio Embeddedを使った43問のデータ分析評価で、Gemini Heliumと他モデルの正答数、処理時間、トークン使用量、費用を比較する。単価とタスク完了までの総費用を分けて評価する事例。

## 著者の主張

- Plotlyの報告ではHeliumとGemini 4 Hydrogenはともに43/43問に正答。Heliumは中央値24秒、全体$8.53、2,550万トークン。Hydrogenは32秒、$6.36、1,800万トークン。GPT-6.1 Solは43/43、18秒、$2.61、790万トークンだった。Heliumの799回のツール呼び出しのうち7回は次のSQLで修正されたという。入力の88%はキャッシュ経由だったと報告している。

## 裏取り・注意点

- Plotlyはプロバイダー既定設定でOpenRouter経由の評価を行い、全43回答を手動確認したと説明する。各モデル1回の測定で、問題と答えは非公開。データは実在の設備を模した合成データである。Googleの「40%超の出力トークン削減」は既定の思考設定で知能スコアを比較した際の説明であり、この評価の総トークン削減を保証するものではない。Googleの発表でも入力$1.50、出力$7.50／100万トークンを確認できる。Plotlyの報告費用を他のワークロードへ一般化できるかは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Plotlyの対象記事、評価設計を説明するIntroducing DataAnalyticsBench、GoogleのGemini Helium発表を参照。

## 変更履歴

- 2026-12-22: 初回登録
