---
name: "Hy4.1-flash-Unbound-v1.0-Basalt"
genre: "other"
url: "https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt"
model: "nokeepai/Hy4.1-flash-Unbound-v1.0-Basalt"
license: "other"
downloads: 12599
likes: 10
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "配布者はこのモデルがセンシティブな要求や敵対的な指示にも応答すると説明し、エンドユーザーに直接公開する場合は独自のモデレーション層を追加するよう記載している。記載されたベンチマークと量子化検証は配布者の報告であり、独立した再現確認はしていない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136448805935472783"]
fetched_at: "2026-12-25T21:28:50+00:00"
---

# Hy4.1-flash-Unbound-v1.0-Basalt

## 出来ること

- Tencent Hy4.1-flashを基にした、画像入力対応のUnbound派生モデルをBasalt形式で利用できる。配布ページは、センシティブな要求への応答、推論、コーディング、ツール呼び出し、画像認識などを挙げている。これらの機能や性能に関する評価は配布者の説明・報告。

## 目的・背景

- nokeep labsがTencent Hy4.1-flashから作成したUnbound派生モデルを、Nokeep-QのNVFP4量子化を含むBasalt形式で配布。配布者はルーテッドエキスパートを独自のNKQ-NVFP4で圧縮し、dense層等はQ8_0、出力ヘッドと画像プロジェクターはBF16、EngramテーブルはE4M3で格納したと説明している。

## 収録ファイル

- 単一の `Hy4.1-flash-Unbound-v1.0-NKQ-NVFP4.basalt`（146.268 GiB）。配布ページにはSHA-256と、13セクションの検証結果が掲載されている。検証結果は配布者による報告。

## 実行条件

- 配布ページの例ではBasalt v0.11.0以降、NVIDIA Blackwell（sm_120 / sm_121）GPU 1基とシステムRAM 96–128 GBを推奨。Engramテーブルは既定設定でNVMe SSDから読み込むと説明されている。192 GB以上のRAMでは `--ple-io ram` を使う選択肢も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Basalt v0.11.0以降でモデルファイルを用意し、次のコマンドを実行する例が掲載されている。

```bash
basalt serve Hy4.1-flash-Unbound-v1.0-NKQ-NVFP4.basalt --vision dynamic
```

配布ページ記載の推奨サンプリング設定は `temperature=0.9`、`top_p=1.0`。

## 変更履歴

- 2026-12-25: 初回登録
