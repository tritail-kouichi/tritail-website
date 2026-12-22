# TriTail Design System

**Version:** 1.0.0  
**Owner:** TriTail LLC  
**Status:** Initial standard  
**Primary language:** Japanese

TriTail Design System は、TriTail が企画・開発・運用するすべてのシステム、Webサイト、管理画面、社内ツール、提案資料等のデザイン品質を標準化するための共通規約です。

## 方針
- 適用範囲：TriTail の全プロジェクト
- 品質方向：Premium — 信頼感、先進性、洗練、明快さ
- Claude Code の判断権限：Review — 規約を基準に改善案を提示し、非破壊的な改善を実装する。ブランド方針や重大な仕様変更は事前確認する。

## 最初に読むファイル
1. `DESIGN_MASTER.md`
2. `BRAND_GUIDELINES.md`
3. `UI_GUIDELINES.md`
4. `UX_GUIDELINES.md`
5. `TYPOGRAPHY.md`
6. `RESPONSIVE.md`
7. `DESIGN_QA.md`
8. `COMPONENT_LIBRARY.md`

## 導入方法
1. このフォルダをリポジトリの `docs/design-system/` 等に配置する。
2. `CLAUDE.md` の内容を既存の `CLAUDE.md` に統合する。既存指示を上書きしない。
3. `tokens/design-tokens.css` をプロジェクトのスタイル入口から読み込む。
4. 既存の技術スタック、デザイントークン、コンポーネントを調査してから適用する。
5. `DESIGN_QA.md` に沿って画面確認を行う。

## 重要
この規約は「全プロジェクトで同一の見た目を強制する」ものではありません。共通の品質原則を統一し、各製品の対象ユーザー・用途・ブランドに合わせた表現を許可します。製品独自のブランド要件がある場合は、本規約の品質原則を守ったうえで、プロジェクト別ガイドラインを追加してください。
