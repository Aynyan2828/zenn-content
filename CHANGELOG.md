# CHANGELOG

## 2026-09-27 — 初期セットアップ（Prompt253 P1）

- zenn-cli を導入（`npx zenn init`）
- 記事テンプレ `templates/article_template.md`・下書き作成 `npm run new`
- 公開ストッパー `.githooks/pre-push`（`published: true` の記事があると一覧を出して y 待ち・端末が無ければ止める）

## 2026-09-27 — 初記事の下書き（published: false）

- `articles/ayn-jarvis-voice-assistant-intro.md`：AYN Jarvis の紹介（自己紹介・できること・確認ゲート・Mac 操作・iPhone/Siri・Obsidian 連携・参考リポジトリ）。マスターの全文レビュー待ち

## 2026-09-27 — 初記事を公開（published: true）

- `articles/ayn-jarvis-voice-assistant-intro.md`：マスターが全文レビュー済み。公開の push はマスターが端末で y

## 2026-11-30 — zenn-cli を 0.5.17 に上げた（html-embed のプレビュー対応）

- `zenn-cli` を ^0.5.4 → ^0.5.17（`package.json`・`package-lock.json`）。`html-embed` を本物のプレビューで確かめるため
- 番人の記事の html-embed 版（下書き）を一時記事でプレビューし、radio・checkbox・details が iframe（embed.zenn.studio）の中で効くことを確かめた。一時記事は消した

## 2026-11-30 — faceid-guardian-ai-approval：5 章の流れ図と 6 章の穴 7 件を html-embed に（品質保証部検品済み・マスター OK）

- `articles/faceid-guardian-ai-approval.md`：5 章の `d_flow.png` と 6 章の `t6_findings.png` を、押して追える html-embed に差し替え。6 章本文の「（下の表の 1 行目）」→「（下の「登録」の 1 件）」。画像ファイルは残した
- `npx zenn preview` で 2 つの埋め込みが iframe（embed.zenn.studio）で出るのを確かめた。公開の push はマスターが y

## 2026-11-30 — 記事の雛形を html-embed 既定に合わせた

- `templates/article_template.md`：「## 作ったもの」の前に html-embed の使い所（手順・分岐・前後比較・長い一覧／文だけでも読める形）を書いたコメントを 1 行足した
- 同じ雛形の末尾の署名を、公開記事と同じ外向けの経歴「工場勤めをしながら副業で開発しとります。相棒は機関士 AI の「AYN」。」に直した（旧：元・二等機関士、今は焼却炉運転員〜 〜2026-11-30）
