---
name: "Chili3D"
genre: "other"
url: "https://github.com/xiangechen/chili3d"
flags: ["unverified"]
risk_notes: "AIアシスタントは利用者自身のAPIキーでLLM endpointを直接呼び出すとREADMEにある。AI機能を使う場合のAPI利用料金や各プロバイダーの条件は、このREADMEでは確認できない。"
repo: "xiangechen/chili3d"
stars: 5136
forks: 523
open_issues: 46
size_kb: 238446
language: "TypeScript"
created: "2022-12-31"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 1
commits_90d: 86
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137867726399967620"]
fetched_at: "2027-01-01T11:36:12.713985+00:00"
---

# Chili3D

## 出来ること

- ブラウザー上で3D形状を作成・編集するCAD。READMEには、押し出し、回転、ロフト、スイープ、穴、フィレット、面取り、ブーリアン演算などのパラメトリック機能と、読み込んだ形状の直接編集が記載されている。STEP、IGES、BREP、STLのインポート・エクスポートにも対応すると説明されている。AIアシスタント機能もあるが、CADの基本機能とは区別して扱う。

## 目的・背景

- AI、パラメトリック、ダイレクトモデリングを同じドキュメント、ビューポート、undo stackで扱うブラウザーCADとしてREADMEで紹介されている。形状作成と編集に使える公開プロジェクト。

## 依存関係

- READMEの説明では、OpenCascade（OCCT）をWebAssemblyにコンパイルして使用し、Three.jsでレンダリングする。プロジェクトはTypeScript製のnpm workspace monorepo。AIアシスタントを使う場合は、Anthropic APIまたはOpenAI Completions API／Responses APIと利用者自身のAPIキーが必要とされている。

## 実行条件

- ブラウザー上で動作するアプリとして説明されている。AIアシスタントのAPIキーはセッション内で保持されるとREADMEに記載。具体的な対応ブラウザー、OS、必要なハードウェア条件はREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の公式サイト https://chili3d.com を開く。新しい形状を作る場合はパラメトリック機能またはダイレクトモデリング機能を使い、既存形状を扱う場合は対応形式のファイルを開く。README抜粋には、初回起動から保存までの詳しい操作手順はない。

## 変更履歴

- 2027-01-01: 初回登録
