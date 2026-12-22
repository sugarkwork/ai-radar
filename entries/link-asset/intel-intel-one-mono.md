---
name: "Intel One Mono"
genre: "link-asset"
url: "https://github.com/intel/intel-one-mono"
repo: "intel/intel-one-mono"
license: "OFL-1.1"
stars: 11601
language: "unknown"
created: "2023-04-11"
updated: "2026-11-04"
forks: 361
open_issues: 14
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 25915
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135120876731572603"]
fetched_at: "2026-12-22T01:29:45.540708+00:00"
---

# Intel One Mono

## 出来ること

- Intel One Monoは開発者向けの等幅フォントファミリーです。READMEによると、Light、Regular、Medium、Boldの4ウェイトと対応するイタリック体があり、OTF、TTF、WOFF、WOFF2形式の用途別推奨も記載されています。プログラミング用合字などのOpenType機能も利用できます。

## 目的・背景

- READMEでは、読みやすさを意識して設計され、低視力や法的盲の開発者パネルから設計各段階でフィードバックを受けたと説明されています。疲労や眼精疲労、コーディングエラーへの対処を設計目的として述べています。これらはREADMEの説明であり、独立した効果測定結果ではありません。

## 依存関係

- フォントの利用に必要な依存関係はREADMEに明記されていません。編集可能なUFOソースの編集にはRoboFont 4.4が推奨されています。

## 実行条件

- インストール用フォントは公式Releasesのビルドを使うようREADMEが案内しています。デスクトップにはOTFまたはTTF、モバイルアプリにはTTF、WebにはWOFFまたはWOFF2を推奨。画面表示では9ピクセル以上、印刷では7ポイント以上を推奨しています。

対応言語: Latin scriptを使う200超の言語をカバーするとREADMEに記載。（出典: https://github.com/intel/intel-one-mono）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式Releasesからビルド済みフォントを取得してインストールします。2. エディターでフォントを指定します。VS Codeは設定でFont Familyを検索して`Intel One Mono`を指定、Sublime Textは設定の`font_face`を`Intel One Mono`に、IntelliJ PlatformはFile → Settings → Editor → Fontで同フォントを選びます。3. プログラミング用合字を使う場合は、エディター側で有効化します。VS Codeでは設定に`"editor.fontLigatures": "'ss01'"`、Sublime Textでは`"font_options": ["ss01"]`を追加する例がREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
