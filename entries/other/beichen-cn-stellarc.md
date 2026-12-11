---
name: "Stellarc"
genre: "other"
url: "https://github.com/BeiChen-CN/Stellarc"
repo: "BeiChen-CN/Stellarc"
flags: ["unverified"]
risk_notes: "オフライン動作とデータがローカルに保存されるという説明はREADMEの記載。独立した動作確認はしていない。"
stars: 68
forks: 2
open_issues: 0
size_kb: 2158
language: "TypeScript"
created: "2026-02-13"
updated: "2026-12-04"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/fhwofjow51260/status/2121216728042701161"]
fetched_at: "2026-12-11T05:56:37.086442+00:00"
---

# Stellarc

## 出来ること

- 公式READMEによると、加重ランダム抽選、冷却による連続抽選の抑制、単独・複数人の抽選、ランダムグループ分けに対応する。沉浸模式では画面を悬浮球に縮小し、抽選結果を上部の灵动岛に表示すると説明されている。複数クラスの管理、学生情報・写真・重みの編集、抽選履歴や統計の表示、CSV・授業レポートの出力も記載されている。これらはプロジェクトの説明であり、独立した実機確認はしていない。

## 目的・背景

- 公式READMEは、プライバシーを重視し、アルゴリズムの公平性とカスタマイズ性を備えたオフライン授業用ランダム点呼ツールと説明している。

## 依存関係

- README記載の技術スタックは Electron 39、electron-vite、React 19、TypeScript 5.9、Zustand、Framer Motion、Recharts、Zod v4。

## 実行条件

- 利用者向けにはWindowsの.exe、macOSの.dmg、Linuxの.AppImage/.debをReleasesから取得する手順が記載されている。開発環境の要件はNode.js 18以上、npm 9以上。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版は公式GitHub Releasesから利用環境に合った配布形式を選ぶ。開発実行はREADME記載の手順に従い、`git clone https://github.com/BeiChen-CN/Stellarc.git`、`cd Stellarc`、`npm install`、`npm run dev`を実行する。

## 変更履歴

- 2026-12-11: 初回登録
