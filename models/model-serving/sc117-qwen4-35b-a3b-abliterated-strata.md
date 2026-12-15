---
name: "SC117 Qwen4-35B-A3B Abliterated Strata"
genre: "model-serving"
url: "https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata"
model: "SC117/Qwen4-35B-A3B-abliterated-Strata"
license: "apache-2.0"
downloads: 787547
likes: 709
created: "2026-12-04"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "実行結果や効果は独立検証していない。モデルカードはBalanced-v3の一部チェックを少数サンプルでの自己報告として示し、Vision・MTP・Loopはv3上でエンドツーエンド再検証していないと明記している。VRAM目安は長文脈の保証ではない。カードの英語・中国語タグだけでは日本語の対応可否は確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/crazyMLguy/status/2129071860096921943"]
fetched_at: "2026-12-15T07:53:17Z"
---

# SC117 Qwen4-35B-A3B Abliterated Strata

## 出来ること

- Qwen4-35B-A3Bを基にした、拒否応答の挙動を変更する研究・レッドチーム向けモデル。モデルカードには、Vision、MTP、Loopの任意コンパニオンが案内されている。作者の説明ではLoopは任意の2段階recurrent-depth adapter。カード記載の簡易チェックにはサンプル数や評価範囲の制限があり、一般的な能力や効果の保証ではない。

## 目的・背景

- 作者はabliterationによる拒否挙動の変更と、追加の推論パスを組み合わせた研究リリースとして説明している。カードは重要な回答の確認を推奨し、利用者向け展開では独立したモデレーションとアクセス制御を求めている。

## 収録ファイル

- モデル本体のほか、PLEファイル1つとtokenizerフォルダーが必要。PLEを本体モデルとして読み込まない。モデルカードにはCompact、Balanced-v3、旧Balanced、Ultraの各Strataパックと、任意のVision、MTP、Loopコンパニオンが掲載されている。

## 実行条件

- Strataエンジンを使うPlinth、またはStrata Desktopで利用する手順が案内されている。VRAMの目安はCompactが約12 GB、Balanced-v3は32 GB VRAMで検証、Ultraは約32 GB。これらは長文脈の動作保証ではなく、PLEのメモリは主にシステムRAMを使う。Vision/MTP/Loopのバージョン条件や併用制約はコンパニオンごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. VRAMや互換性に合わせてStrata本体パックを1つ選び、PLEファイルを1つとtokenizerフォルダーを用意する。
2. PlinthでStrataエンジンを選び、本体パックを開くか、Strata Desktopにローカルファイルを取り込む。
3. エンジンに対応するPLEファイルとtokenizerファイルを指定する。
4. まず短いコンテキストでロードし、正常に読み込めてからコンテキストを増やす。
5. 任意のVisionではエンジンの`vision=1`とControlの`--vision`を確認する。MTPはStrata/Controlの版に対応するファイルを選び、両方を同時に入れない。Standalone CUDA/HIP経路ではLoopとMTPは併用不可。

## 変更履歴

- 2026-12-15: 初回登録
