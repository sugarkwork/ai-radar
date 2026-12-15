---
name: "Edge0-145B · Q3_K"
genre: "model-serving"
url: "https://huggingface.co/Edge0/Edge0-145B-q3k"
model: "Edge0/Edge0-145B-q3k"
license: "other"
downloads: 207693
likes: 112
created: "2026-11-11"
updated: "2026-11-21"
flags: ["unverified"]
risk_notes: "速度・ベンチマーク値は配布者の報告です。ライセンスの適用範囲と商用利用条件は、Edge0およびQwen由来部分それぞれのライセンス本文で確認してください。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121439241724916063"]
fetched_at: "2026-12-15T07:00:40Z"
---

# Edge0-145B · Q3_K

## 出来ること

- 配布ページと公式READMEによると、Edge0-145B Q3_Kはedge0-strataエンジン上でローカル推論でき、edge0-inferのserveコマンドでローカルAPIサーバー、chatコマンドで対話を起動できます。配布者はRTX 5090 D 24 GBでの速度値とベンチマーク結果を掲載しています。

## 目的・背景

- Edge0は、コンシューマー向けハードウェアで疎なMoEモデルを動かす推論フレームワークとして公式READMEで説明されています。対象の配布ページはEdge0-145BのQ3_Kモデルを案内しています。

## 収録ファイル

- 公式のモデル手順では、モデルフォルダにmodel.json、experts.bin、labels.bin、dense.bin、index.txt、native_experts.txt、model-skeleton.ggufなどを置く構成が示されています。Q3_Kフォルダではscales/も必要とされています。ファイルの具体的な内容と条件は公式モデル手順を参照してください。

## 実行条件

- 公式READMEによると、145B/120BモデルはLinuxまたはWindows上のNVIDIA GPU（CUDA 13）、またはApple Silicon搭載macOS上のMetalに対応します。対応状況はモデルとエンジンに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順では、Edge0リポジトリのビルド後、モデルフォルダを指定して`edge0-infer serve --model /path/to/Edge0-145B-q3k`を実行するとローカルサーバーを起動できます。対話には`edge0-infer chat --model /path/to/Edge0-145B-q3k`を使います。Windowsでは公式手順にあるWindows用実行ファイルとPowerShellでのパス設定を参照してください。ここでは手順の実行確認はしていません。

## 変更履歴

- 2026-12-15: 初回登録
