---
name: "AIチャット編集（YMM4プラグイン）"
genre: "coding-agent"
url: "https://github.com/karonyt/YMM4AIChatEdit"
repo: "karonyt/YMM4AIChatEdit"
license: "MIT"
stars: 1
language: "C#"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 760
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能とYMM4 v4.58.0.0での動作確認は作者の説明であり、独立した実機検証ではありません。バイパス権限では確認なしでファイル削除やコマンドが実行され、毎回確認する設定でもユーザーフォルダ内の読み取りとタイムライン編集は確認なしで行われるとREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ren_ai_coach/status/2137441202920173618"]
fetched_at: "2026-12-28T07:20:37.926555+00:00"
---

# AIチャット編集（YMM4プラグイン）

## 出来ること

- YMM4内のチャットパネルからClaude Codeを呼び出し、字幕や場面転換などの指示をタイムラインへ反映します。アイテムの追加・変更・一括変更、アニメーションやエフェクト、ゆっくり音声の作成、音声の文字起こしと字幕付け、無音や言い直しのカット、素材検索・配置、演出の保存、素材抜けの点検、変更の一括取り消し、作業中の追加指示や履歴保存に対応するとREADMEに記載されています。

## 目的・背景

- 動画編集ソフトYMM4のタイムラインを、Claude Codeとのチャットで編集するための非公式プラグインです。作者はYMM4作者、Anthropic、素材サイトの公認・提携ではないと明記しています。

## 依存関係

- Windows 10 / 11（64ビット）、YMM4、Claude Codeが必要です。Claudeの有料プラン（Proなど）またはAPIの契約も必要とREADMEに記載されています。文字起こしモデルは初回にHugging Faceから約574MBをダウンロードします。ビルドには.NET 11 SDKとYMM4が必要です。

## 実行条件

- READMEではYMM4 v4.58.0.0で動作確認したと作者が記載しています。Claude Codeは利用者自身のインストール、ログイン、契約で動作し、利用量や料金もその契約に紐づくと説明されています。権限は「毎回聞く」「おまかせ」「バイパス」から選択可能です。「毎回聞く」でもユーザーフォルダ内の読み取りとタイムライン編集は確認なしで行われるとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから`.ymme`ファイルを取得します。
2. YMM4を閉じて`.ymme`をダブルクリックします。
3. YMM4を開き、「ツール」メニューから「AIチャット編集」を起動します。
4. パネル上部の歯車で権限を選びます。初期設定は「毎回聞く」です。

## 変更履歴

- 2026-12-28: 初回登録
