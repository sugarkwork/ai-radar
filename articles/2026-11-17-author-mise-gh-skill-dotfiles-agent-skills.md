---
name: "mise + gh skill で、dotfiles から Agent Skills を管理する"
genre: "article"
url: "https://zenn.dev/dress_code/articles/30bd78e1a67f87"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "手順と22件から21件への減少、途中失敗時に配置先が保たれたという結果は著者の報告であり、独立した再現確認はしていない。記事はgh 2.104.0およびmise v2026.7.4以降を前提とし、gh skillはGitHub CLI公式マニュアルでもpreview・仕様変更の可能性ありとされる。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/__su888/status/2122812775651000521"]
fetched_at: "2026-12-23T06:55:23.729863+00:00"
---

# mise + gh skill で、dotfiles から Agent Skills を管理する

## テーマ

- 公開dotfilesに会社固有の規約を混ぜず、miseからgh skillを使ってAgent Skillsを管理する方法。

## 著者の主張

- 著者は、公開用skillsリポジトリとローカル専用skills-localを分け、gh skill install --dirで作業用ディレクトリにskillを集め、全件の導入後に~/.claude/skillsと入れ替えるmiseタスクを紹介している。著者によれば、元で削除・改名したskillも次回実行時に反映でき、試行時には22個から21個への削減と、途中失敗時に既存配置が維持されたことを確認したという。追加・更新・削除をmise.tomlの変更とskills:update実行にまとめる運用を提案している。

## 裏取り・注意点

- GitHub CLI公式マニュアルはgh skillをGitHubリポジトリからAgent Skillsをインストール・管理する機能と説明し、previewで予告なく変更される可能性を明記している。記事の実行例や著者が報告した結果は独立再現していない。gh skillの現行仕様が記事掲載時と同一か、記事中の40以上のエージェント対応が現在も同じかはここでは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文にある設定例・miseタスク・試行結果を出典として採録。GitHub CLI公式マニュアルでgh skillの用途とpreview表記を確認。

## 変更履歴

- 2026-12-23: 初回登録
