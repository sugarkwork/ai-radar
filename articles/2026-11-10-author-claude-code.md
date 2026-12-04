---
name: "Claude Codeで作業ディレクトリ外のファイルアクセスを制限する設定"
genre: "article"
url: "https://x.com/RoundtableSpace/status/2120045855109509406"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "公式資料によると、この設定が制限するのはClaude Codeのファイルツールで、シェルコマンド、MCPツール、フックが実行するプログラムには適用されません。投稿にあるdenyパターン「Read(//**/.env)」「Read(~/.ssh/**)」「Read(~/.aws/**)」の個別のマッチ範囲は公式資料で確認できていません。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RoundtableSpace/status/2120045855109509406"]
fetched_at: "2026-11-27T17:15:35.445799+00:00"
---

# Claude Codeで作業ディレクトリ外のファイルアクセスを制限する設定

## テーマ

- Claude Codeの設定で、作業ディレクトリ外のファイル読み取り・書き込みを制限する方法。

## 著者の主張

- 投稿者は、ユーザー設定ファイル「~/.claude/settings.json」のpermissionsにblockReadsOutsideWorkingDirectoriesとblockWritesOutsideWorkingDirectoriesを設定し、さらにdenyルールで.env、SSH、AWS関連のパスを指定する手順を紹介しています。投稿では、外部ディレクトリを利用する場合は「/add-dir」で追加でき、書き込み制限にはClaude Code 2.1.314以上が必要と述べています。

## 裏取り・注意点

- Anthropicの公式資料では、両設定を有効にすると、bypassPermissionsを含む各permission modeで、Claude Codeのファイルツールによる作業ディレクトリ外への読み取り・書き込みを拒否すると説明されています。書き込み設定は2.1.314以上が必要で、外部ディレクトリはworking directoryとして追加できます。制限対象はファイルツールであり、シェルコマンド、MCPツール、フックが実行するプログラムには適用されません。そのため、投稿の「外部への読み書きを防ぐ」という説明はツールの範囲に限って理解する必要があります。denyルールの具体的なパターンの動作は公式資料で確認できていません。実機での動作確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Anthropic公式：Configure permissions](https://code.claude.com/docs/en/permissions) — ファイルツールの作業ディレクトリ境界、バージョン条件、/add-dir、制限対象外のツールを確認。
[Anthropic公式：Settings files and precedence](https://code.claude.com/docs/en/settings) — ユーザー設定ファイルの場所と設定の適用範囲を確認。
[元投稿](https://x.com/RoundtableSpace/status/2120045855109509406) — 設定例とdenyパターンを確認。投稿ページは今回直接開けず、提示された投稿本文に基づいています。

## 変更履歴

- 2026-12-04: 初回登録
