# TriTail コーポレートサイト 作業ルール

## このプロジェクトについて
- TriTail合同会社（従業員3名）のコーポレート／防災事業サイト
- 多ページ構成（/disaster/ /ip/ /company/ /articles/ など）＋SEO記事
- 静的サイト（HTML / CSS / JS）。フレームワークは未使用
- 本番配信は Cloudflare（_worker.js / wrangler.toml / _redirects / _headers を使用）

## 会社情報
- 経営理念：全てのお客様と物心両面豊かになる
- 所在地：東京都大田区西六郷3-17-4（確定。3-17-14は誤りなので使用しない）
- 4事業：①防災用品EC（基盤）②推し活グッズ製造/OEM・越境EC（成長）③有機肥料EC ④ミネラルウォーター代理店

## 作業ルール（重要）
- 編集はこのフォルダ（my-first-project）内のローカルファイルにのみ行う
- tritail-website フォルダには絶対に触れない
- Cloudflareへのデプロイ（wrangler deploy 等）やGitHubへのpushは、Claudeが実行してよい。
  ただし実行前に必ず「何を・どこへ公開するか」を説明し、ユーザーの承認を得ること。
  無断での公開・反映は禁止。実行後は結果（デプロイURL・反映確認）を必ず報告する
- パスワード・APIトークン・サーバー認証情報を求めたり保存したりしない
- 既存のデザイン・配色・レイアウトは勝手に変えず、指示された箇所だけ修正する
- 大きな変更の前は、必ず変更内容を説明して承認を取る

## 確認方法
- 修正後はローカルでブラウザ表示を確認してからデプロイ手順に進む

## セキュリティ制約
次のファイルは、いかなる場合も読み込まないこと：
- `.env`、`.env.*`（例：`.env.local`、`.env.production`）
- `secrets/` または `secret/` ディレクトリ内のすべて
- 名前に `password`、`credential`、`token`、`api_key` を含むファイル
- 証明書・鍵ファイル：`*.pem`、`*.key`、`*.p12`、`*.pfx`

これらのファイルへのアクセスが必要と思われる場合は、理由を説明し、先にユーザーへ確認を取ること。

## デザイン規約（TriTail Design System v1.0.0）

画面・見た目に関わる作業の前に、`docs/design-system/PROJECT_PROFILE.md`（この製品の決まり）と `docs/design-system/DESIGN_MASTER.md` を読む。続いて、作業に関わる規約だけを同じフォルダから読む（色：BRAND_GUIDELINES、部品：UI_GUIDELINES・COMPONENT_LIBRARY、操作：UX_GUIDELINES、文字：TYPOGRAPHY、画面幅：RESPONSIVE）。

- 優先順位：この CLAUDE.md の今までのルール → PROJECT_PROFILE.md → 共通の規約。ぶつかる時は、変更前に影響と選択肢を示して確認する
- してよい：余白・整列・読みやすさ・状態の表示・画面幅への対応の改善（機能・API・データ・認証・権限・URL は変えない）。ただし、上の「既存のデザイン・配色・レイアウトは勝手に変えず」を守り、頼まれた範囲の中だけで行う
- 先に承認を取る：ブランドの色・ロゴ・画面構成や操作の流れの大きな変更、新しいライブラリや有料サービス
- しない：動かないボタン・ダミーのリンク、色だけで状態を伝えること、見ていない画面を「確認済み」と報告すること、規約を黙って変えること
- 色や余白：`assets/css/design-tokens.css` の `--tt-…` を優先する。新しいページでも `style.css` の前に読み込む
- 終わったら `docs/design-system/DESIGN_QA.md` で点検し、評価・確認した画面幅・未確認のことを報告する
- スライド・PDF・Word は、スキル `tritail-design` の決まりに従う
