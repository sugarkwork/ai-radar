---
name: "Claude 3D Buildsでアイデアから3Dモデルを作成・試験・出力する"
genre: "article"
url: "https://claude.com/blog/claude-3d-builds"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/masahirochaen/status/2135549395680784734"]
fetched_at: "2026-12-23T02:17:48.758109+00:00"
---

# Claude 3D Buildsでアイデアから3Dモデルを作成・試験・出力する

## テーマ

- Claude 3D Buildsを使い、会話や画像・スケッチ・CADファイルから3Dモデルを作成し、編集・シミュレーション・製作に進む方法。記事はAnthropicによる機能紹介で、記事内の説明や例は独立した実機検証結果ではない。

## 著者の主張

- Anthropicの記事は、チャットで3D Buildsの利用を依頼して作りたい物、寸法、製作方法を伝え、生成後にチャットやモデル上で修正できると説明する。シミュレーションで挙動を確認し、応力テストで部品が曲がる・壊れる可能性を推定し、部品や組立手順を得て製作へ進む流れを紹介。Claude公式ヘルプによれば、3DプリントではBuild itを開き、必要ならParts > View bedを選び、プリンターを選択してDownload 3MFを押す。出力をスライサーで開き、設定と必要なサポート材を確認する。Share > ExportからSTL、3MF、STEPを選べる。公式ヘルプは、STLは形状のみ、3MFは色・印刷設定を含む3Dプリント向け、STEPは他のCADソフト向けと説明する。

## 裏取り・注意点

- Anthropic公式ヘルプで、ベータ提供プランがPro、Max、Ultraであること、デザインにCloud code execution and file creation（設定画面更新後はCreate and edit files）が必要なことを確認。WebまたはClaude Desktopでの利用が推奨され、iOS・Androidにも対応する。iPhone、iPad、SafariはiOSまたはSafari 26.2以降が必要。ボタン・メニューは英語だが、チャットは他言語でも利用できるとヘルプに記載。デザインは通常のチャットより利用枠を多く使う。シミュレーションと応力テストは推定で、合格しても破損し得る。応力テストは一度に1部品を調べ、接合部、転倒、急な衝撃を考慮せず、充填率も十分反映しない場合があるため、安全に関わる用途では有資格者の確認が必要。ここでは実機での生成・印刷を独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic公式記事（2026-12-21）: https://claude.com/blog/claude-3d-builds
Anthropic公式ヘルプ「Get started with Claude 3D Builds」: https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds
Anthropic公式リリースノート: https://claude.com/changelog/design-3d-parts-in-claude

## 変更履歴

- 2026-12-23: 初回登録
