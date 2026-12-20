---
name: "Hermes Voice"
genre: "agent-framework"
url: "https://github.com/majorminorlabs/hermes-voice"
repo: "majorminorlabs/hermes-voice"
license: "MIT"
stars: 952
language: "Python"
created: "2026-11-05"
updated: "2026-12-11"
forks: 74
open_issues: 21
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 48
size_kb: 808
archived: false
flags: ["unverified"]
risk_notes: "Echoの対応可否は型番と現在のFire OSビルドに依存します。READMEは、中古端末の更新済みファームウェアがアンロックを妨げる場合があるとして、購入前の確認を求めています。記載された構成や機能の実機での動作は独立検証していません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2122177873049997543"]
fetched_at: "2026-12-20T19:13:35.718302+00:00"
---

# Hermes Voice

## 出来ること

- 公式READMEによると、Home Assistant Assistを介して、旧Amazon Echo上のecho-dot-assistからHermes Agentのプロフィールと音声で会話できます。Echo Showでは、認識された発話、回答の生成状況、使用中のツール、待機中のバックグラウンドタスクを画面に表示する構成です。カメラ連携やレシピ表示などの追加機能もREADMEで説明されています。

## 目的・背景

- READMEでは、Echoの音声入出力とHome Assistant Assistを使い、Hermesプロフィールへ会話を中継する仕組みとして説明されています。Hermes VoiceはHome Assistant側とHermes側で動作し、会話履歴はHermes側で保持する設計です。

## 依存関係

- READMEに記載された構成要素は、対応するFire OS端末上のecho-dot-assist、Home Assistant Assist、およびHermes Agentプロフィールです。Assistパイプラインでは音声認識にWhisper等、音声合成にPiper等を使う構成例が示されています。個別の導入手順や全依存バージョンは、確認できたREADME本文の範囲では不明です。

## 実行条件

- READMEはEcho Dot第2・第3世代、Echo第2世代、Echo Input、Echo Show 5第1・第2世代、Echo Show 8第1・第2世代について型番と対象Fire OSビルドを掲載しています。型番だけでなく現在インストール済みのビルド確認が必要で、Echo Dot第3世代のC78MP8と36EBT3は非対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿った構成の概要は、対応型番と現在のFire OSビルドを確認し、該当するecho-dot-assistの機種別ガイドに従ってEchoをAssist satelliteとして設定したうえで、Home AssistantとHermesプロフィールを接続する流れです。確認できたREADME本文には、この一連の設定を完了する詳細手順は含まれていません。

## 変更履歴

- 2026-12-20: 初回登録
