---
name: "qwen4-35B-lang-output"
genre: "model-serving"
url: "https://github.com/Burntgogi/qwen4-35B-lang-output"
repo: "Burntgogi/qwen4-35B-lang-output"
flags: ["unverified"]
risk_notes: "README掲載の性能値と漏出抑制率は作者の報告で、独立した再現確認はありません。"
stars: 30
forks: 5
open_issues: 0
size_kb: 3282
language: "Python"
created: "2026-12-06"
updated: "2026-12-09"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/Multi_Serio_Ai/status/2129681538501722582"]
fetched_at: "2026-12-09T21:36:21.812619+00:00"
---

# qwen4-35B-lang-output

## 出来ること

- READMEによると、Qwen4-35B-A3BをStrata 0.1.75.1–0.1.77で使う際、16の言語プロファイルで異なる文字体系の混入を制御するアドオンです。重みの変更なしで動作し、Strataのツール呼び出し出力を通過させる設計も説明されています。これらはREADMEの機能説明です。

## 目的・背景

- READMEは、韓国語などの出力に別の文字体系が混入する問題への対策として、UTF-8バイト単位のDFA、GPU L2 bitset、MTHR等を使う構成を説明しています。効果や性能値は作者の報告であり、独立検証済みとは扱いません。

## 依存関係

- README記載の必要物はLinux、CUDA（nvcc 12.x/13.x）、CMake、NinjaまたはMake、Git、Python 3.12以降、Strata 0.1.75.1–0.1.77のチェックアウト、およびQwen4 packです。

## 実行条件

- READMEのQuick Startでは、既存のStrataチェックアウトを変更せず専用runtimeを準備し、release.pyでテーブルを生成、CUDA設定を指定してStrataバイナリをビルドし、環境変数を設定してsmoke.pyを実行後、release.py enableで有効化します。無効化はrelease.py disableで行う手順です。READMEはCUDAアーキテクチャ例としてRTX 30系=86、RTX 40系=89、RTX 50系=120を示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語プロファイル`ja`が記載され、許可文字体系は漢字・ひらがな・カタカナ・ラテン文字。（出典: https://github.com/Burntgogi/qwen4-35B-lang-output）

## 最短手順

- README記載の手順概要：1) `python3 release.py prepare --strata /path/to/Strata --pack /path/to/qwen4-pack --runtime "$RUNTIME" --profiles ko,ko-cjk,en,ru,ja,zh-Hans,zh-Hant`でruntimeとテーブルを準備。2) runtime内のengineをCUDA有効でCMakeビルド。3) `STRATA_LANG_POLICY_STATE`、`STRATA_Q4LP_DIR`、`STRATA_Q4LP_MTHR`、`STRATA_Q4LP_MARGIN`、`PYTHONPATH`を設定し、smoke.pyで確認して`python3 release.py enable --runtime "$RUNTIME"`を実行。無効化は`python3 release.py disable --runtime "$RUNTIME"`。詳細なコマンドと値はREADMEを参照してください。

## 変更履歴

- 2026-12-09: 初回登録
