---
name: "Pocket Avatar"
genre: "3d-motion"
url: "https://huggingface.co/darlow/pocket-avatar"
model: "darlow/pocket-avatar"
license: "cc-by-4.0"
flags: ["unverified"]
risk_notes: "Hugging Faceの対象モデルページ本文と配布ファイル一覧は取得できず、重みの実ファイル構成は未確認。31言語の音声機能はREADME記載。READMEでは自分の声の複製は現時点で英語のみとしている。"
downloads: 1
likes: 8
created: "2026-12-30"
updated: "2027-01-01"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ahab_developer/status/2138861470888923434"]
fetched_at: "2027-01-01T09:10:33Z"
---

# Pocket Avatar

## 出来ること

- 写真1枚から、ブラウザー上で話すアバターを描画するモデル。公式READMEは顔描画モデルを2.1 MBと説明し、録音音声へのリップシンク、会話、動画出力、頭部・半身・全身の表示、背景除去を挙げている。READMEの説明では31言語の音声を選べ、音声に合わせて会話・応答できる。

## 目的・背景

- 大きなネットワークで写真を一度処理して顔の特徴を作り、その後は小型のPainterで各フレームを描画する構成。公式READMEによるとWebGPU対応環境ではGPUを使い、利用可能なGPUがない場合はWebAssemblyでCPU描画する。これらは作者による説明で、独立した性能測定ではない。

## 収録ファイル

- モデルページの配布ファイル一覧は取得できなかった。公式READMEはHugging Faceから各モデルを読み込む構成とし、Painterを2.1 MBと記載。リポジトリREADMEはコードをApache-2.0、モデルとキャラクターをCC BY 4.0としている。

## 実行条件

- 公式READMEによると、比較的新しいブラウザーが必要。WebGPUと16-bit数値に対応する場合はChrome/Edge 121以降またはSafari 26以降でGPU描画し、それ以外はCPU描画にフォールバックする説明。ページ全体を自サイトで配信する場合は、README記載の手順でモデル資産を取得してビルドする。

対応言語: READMEは31言語の音声選択と会話・応答を説明し、Hindi、Indonesian、Japanese、Korean、Vietnamese、Arabic、Spanishを例示。自分の声の複製は英語のみと記載。（出典: https://github.com/kerpopule/pocket-avatar）
日本語対応: 日本語の音声出力・理解・応答に対応するとREADMEが明記。これはREADME記載の機能であり、実機では未検証。（出典: https://github.com/kerpopule/pocket-avatar）

## 使い方

- 公式READMEの埋め込み例: `<script type="module" src="https://cdn.jsdelivr.net/gh/kerpopule/pocket-avatar@1/dist/pocket-avatar.js"></script>` を読み込み、`<pocket-avatar character="violet"></pocket-avatar>` を配置する。録音音声の同期は `avatar.play(sound)`、テキスト読み上げは `avatar.speak(text)`、会話は `avatar.converse({ brain })`。独自写真を使う場合は `createAvatar(element, { photo: file, ... })` を使う。実機での再現確認はしていない。

## 変更履歴

- 2027-01-01: 初回登録
