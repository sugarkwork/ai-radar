---
name: "MiniMax-H3-Looped (Looped-H3 v2.1)"
genre: "video-gen"
url: "https://github.com/ModelsLab/MiniMax-H3-Looped"
repo: "ModelsLab/MiniMax-H3-Looped"
license: "unknown"
stars: 3
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 35
archived: false
flags: ["unverified"]
risk_notes: "READMEの推論時間・音声品質・Whisper評価・画質等の数値は開発者の報告で、独立した再現確認はない。READMEにライセンスの記載がなく、コードおよびモデル重みの利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136641074026496350"]
fetched_at: "2026-12-26T10:10:12.688300+00:00"
---

# MiniMax-H3-Looped (Looped-H3 v2.1)

## 出来ること

- READMEでは、MiniMax-H3を基盤にした動画と32 kHzステレオ音声の生成を説明し、テキストからの生成と静止画を使った動画生成のCLI例、Python API例を掲載している。ループ回数や先頭フレーム固定などの設定例もある。

## 目的・背景

- READMEの説明では、推論ステップの一部でTransformer層を再利用する構成により、少ないステップ数を保ちながら動画・音声品質を改善することを目指す。速度や品質の数値は開発者がREADMEで報告した値で、独立検証はされていない。

## 依存関係

- READMEの導入手順は `requirements.txt` のインストールに加え、`Lakonik/LakonLab` のGitリポジトリをpipでインストールする。個別の依存パッケージやバージョンはREADME本文に列挙されていない。

## 実行条件

- READMEはBlackwell SM100のB200でのベンチマークを記載し、統合チェックポイントをHugging Faceから取得する構成としている。一般的なGPU要件、必要VRAM、対応OSや各依存関係のバージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/ModelsLab/MiniMax-H3-Looped.git` で取得し、リポジトリ内で `pip install -r requirements.txt` と `pip install git+https://github.com/Lakonik/LakonLab.git` を実行する。続いて `python infer.py --prompt "..." --loops 3 --out outputs/result.mp4` の形式で動画を生成する。実行環境での動作は未確認。

## 変更履歴

- 2026-12-26: 初回登録
