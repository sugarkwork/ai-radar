---
name: "Magnitude Benchmarks"
genre: "model-serving"
url: "https://magnitude.dev/benchmarks"
pricing: "free"
pricing_detail: "公式READMEはMagnitudeをApache 2.0の無料・オープンソースと説明。"
signup_required: false
flags: ["unverified"]
risk_notes: "掲載値はMagnitude運営者による特定構成・4k-token BigCodeBench単一ストリーム等の条件での測定値であり、他の機器・モデル・プロンプトでの性能や実用性を保証しない。投稿のバージョン・一部モデル表記および機能説明は、確認した公式ベンチマークページとREADMEの記載に差があるため、投稿記載をそのまま公式仕様として採用しない。"
type: "link"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/OLDPANN/status/2136354883833835773"]
fetched_at: "2026-12-26T00:00:00Z"
---

# Magnitude Benchmarks

## 目的

- ローカルでオープンモデルを実行するMagnitudeの、モデル別・ハードウェア別ベンチマークを参照するページ。

## 何ができるか

- 公式ページにはMoEモデルの総パラメータ数・有効パラメータ数、量子化方式、ディスク上のサイズ、drafter、複数環境でのdecode速度が掲載されている。測定条件は4k-tokenのBigCodeBenchコーディングプロンプト、単一ストリーム、prompt cache無効、各モデル既定のdrafterによる投機的デコード。モデルがメモリに収まらない場合は未保持のexpertをSSDから読み込むため、SSD速度が影響すると説明されている。値は公式ページ掲載の測定結果で、個別環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式READMEはソフトウェアを無料、Apache 2.0と説明している。

## 登録の要否

- ベンチマークページの閲覧に登録は要求されていない。

## 変更履歴

- 2026-12-26: 初回登録
