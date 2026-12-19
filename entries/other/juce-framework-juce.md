---
name: "JUCE"
genre: "other"
url: "https://github.com/juce-framework/JUCE"
repo: "juce-framework/JUCE"
license: "unknown"
stars: 9262
language: "C++"
created: "2012-03-31"
updated: "2026-12-18"
forks: 2268
open_issues: 318
commits_30d: 94
commit_cadence: "daily"
commits_90d: 100
size_kb: 293372
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのlicense値はunknownです。READMEはAGPLv3と商用ライセンスの両方を案内していますが、適用条件はLICENSE.mdの確認が必要です。投稿抜粋が途中で切れているため、投稿内でのJUCEの位置づけや紹介内容は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2133979103867064342"]
fetched_at: "2026-12-19T02:25:44.482829+00:00"
---

# JUCE

## 出来ること

- JUCEは、デスクトップ・モバイルアプリ、VST、VST3、AU、AUv3、AAX、LV2のオーディオプラグインとプラグインホストを作成するためのクロスプラットフォームC++アプリケーションフレームワークです。

## 目的・背景

- 既存プロジェクトへのCMake統合、またはProjucerを使ったプロジェクト生成に対応します。

## 依存関係

- CMakeを使う場合はCMake 3.22以上が必要です。プラットフォーム別のビルド要件は実行条件を参照してください。

## 実行条件

- README記載のビルド要件は、C++17（JUCE_USE_WINDOWS_MIDI_SERVICES有効時はC++20）、macOS/iOSではXcode 12.4、WindowsではVisual Studio 2019、Linuxではg++ 7.0またはClang 6.0です。AndroidではAndroid Studio Narwhal 3 (2025.1.3)、Android Gradle plugin 8.13.2、NDK 28が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、JUCEリポジトリをcloneし、リポジトリ内で次を実行してDemoRunnerをビルドします（対象を別ターゲットに置き換え可能です）。

```sh
cmake . -B cmake-build -DJUCE_BUILD_EXAMPLES=ON -DJUCE_BUILD_EXTRAS=ON
cmake --build cmake-build --target DemoRunner
```

## 変更履歴

- 2026-12-19: 初回登録
