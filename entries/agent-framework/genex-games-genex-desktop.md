---
name: "Genex"
genre: "agent-framework"
url: "https://github.com/genex-games/genex-desktop"
repo: "genex-games/genex-desktop"
license: "MIT"
stars: 991
language: "TypeScript"
created: "2026-10-02"
updated: "2026-12-26"
forks: 124
open_issues: 106
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 166622
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Genex is early: expect rough edges」と説明。Windows版はプレビューで、README記載時点では未署名。LinuxのArch/Omarchy向け手順ではbubblewrap、socat、ripgrep、npmのインストールが必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/HoodieFade_/status/2136593568273772985"]
fetched_at: "2026-12-26T11:00:54.976899+00:00"
---

# Genex

## 出来ること

- Unreal Engine、Unity、Godot、Roblox Studio、Three.jsでのゲーム制作を掲げるデスクトップアプリ。Claude Code、Codex、Antigravity、Cursor、Grok、OpenCode、OpenRouterや、Ollama、LM Studio、llama.cppのローカルモデルを利用できるとREADMEに記載。複数エージェントでモデルを組み合わせる機能、ゲームのプレイテスト、Web・Mac・Windows・Linux向けの公開も説明されている。内蔵ツールとして、3Dモデル生成（Tripo、Meshy）、リギング（Meshy）、アニメーション（Uthana）、音声関連（ElevenLabs）、画像・テクスチャ・動画（GPT Image、Gemini、MiniMax、fal）、Blenderによるローカル3D編集を挙げている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- AIエージェントがゲームエンジンのセットアップ、ゲーム制作、プレイテストを行うためのオープンソースデスクトップアプリとして紹介されている。

## 依存関係

- Arch/Omarchy向けのREADME手順では、エージェントのサンドボックス用にbubblewrap、socat、ripgrepを、Webゲーム用にnpmをインストールする。開発手順ではGitとNode 24が必要とされる。

## 実行条件

- README記載の配布対象はmacOS（Apple Silicon）、Linux（x64）、Windows（x64、プレビュー）。Arch/OmarchyではLinux x64のzipを展開してinstall.shを実行する手順がある。開発時はmacOS（Apple Silicon）、Git、Node 24が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するOS向けの最新リリースをダウンロードして起動する。Arch/Omarchyでは `sudo pacman -S bubblewrap socat ripgrep npm`、zipの展開、`install.sh`の実行がREADMEに示されている。プラグイン開発はチェックアウト後に `npm run plugin:new -- my-plugin --out ~/studio-plugins` でひな形を作り、`npm run plugin:doctor -- ~/studio-plugins/my-plugin` で検査する。

## 変更履歴

- 2026-12-26: 初回登録
