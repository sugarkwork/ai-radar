---
name: "fable5_llm"
genre: "model-serving"
url: "https://github.com/coreyhahn/fable5_llm"
repo: "coreyhahn/fable5_llm"
flags: ["unverified"]
risk_notes: "READMEが「State moved to DDR」節の途中で終わっているため、セットアップ手順、必要な依存関係、実行条件の詳細は確認できない。速度・一致性などの数値はREADMEの表示ラベルに従い、silicon実測、sim、model予測、derivedを区別して記載する。"
stars: 14
forks: 6
open_issues: 0
size_kb: 157185
language: "Python"
created: "2026-08-12"
updated: "2026-10-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137054374040092883"]
fetched_at: "2026-12-27T23:27:17.719107+00:00"
---

# fable5_llm

## 出来ること

- READMEによると、このリポジトリはQwen3.5-9Bを単一のSQRL BCU-1525 FPGAボード（Xilinx xcvu9p）上でデコードする実装。カスタムSystemVerilog、命令セット、固定小数点参照モデルを用い、ホストPCからPCIe経由でチップ上のシーケンサ、レイヤーエンジン、4つの行列ベクトル演算チャネルを制御する。

## 目的・背景

- READMEは、モデルの重みがFPGA内のブロックRAM・UltraRAMに収まらないため、4枚のDDR4 DIMMからトークンごとにストリーミングすると説明している。浮動小数点を使わず、整数アルゴリズムの参照モデルとRTLのビット単位の一致を目指す構成。

## 依存関係

- READMEで確認できる構成要素は、SQRL BCU-1525（Xilinx xcvu9p）、4枚のDDR4 DIMM、ホストPC、PCIe Gen3 x8のXDMAブリッジ。開発・ビルドに必要なツールやソフトウェア依存関係は、入力されたREADME本文からは確認できない。

## 実行条件

- READMEはボード上の測定について、R2 build（build_045）を測定時にロードしたと記載。R3（build_046_r3_incr）はビルド・サインオフ済みだがボードにロードされておらず、予測値として区別されている。手元で再現するための環境・手順の詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の1トークン処理は、(1) ホストがDDR上のヘッダーをトークンIDと位置で更新してSTARTを書き込む、(2) シーケンサがDDRからプログラムを取得して検証する、(3) RMSNormとDYNQ8でベクトルを正規化・量子化する、(4) MOVXで各チャネルの入力バッファへコピーする、(5) MVGOで4つの演算エンジンを起動する、(6) FENCEで完了を待つ、(7) MOVYで結果を読み戻してシフト・丸めを行う、(8) DDR上のレイヤー状態を入れ替える、(9) 32層の処理後にLM headで語彙行を走査してトークンIDを得る、という流れ。3〜7は各projectionで繰り返すと説明されている。

## 変更履歴

- 2026-12-27: 初回登録
