# Project Design Profile — TriTail コーポレートサイト

共通の規約（v1.0.0）に対する、この製品の決まり。2026-12-22 に社長の承認で「今の見た目を優先する形」で導入。

## Project
- Product / service name: TriTail コーポレートサイト
- Target users: 企業・自治体・団体の防災担当、取引先
- Main user tasks: 事業と商品を知る、資料を受け取る、BCP 診断をする、問い合わせる
- Primary devices: PC とスマートフォン
- Accessibility / regulatory constraints: 文字と背景の明るさの差は 4.5:1 以上をめやすにする

## Brand profile
- Desired impression: 信頼できる・温かい（ロゴの金・橙・茶）
- Product-specific colors: 金 #D6A33A（主なボタン。文字は茶 #4A2618）、橙 #D96E28、茶 #4A2618・#2D1710
- Logo / imagery rules: ロゴの色と形を変えない
- Tone of voice: わかりやすい日本語。専門用語は避ける

## UI profile
- Information density: medium
- Main screens: トップ、防災（/disaster/ ほか）、IP、会社案内、コラム、問い合わせ
- Existing component library: `assets/css/style.css`（全ページ）と `assets/css/disaster.css`（防災のページ）
- Technical constraints: 静的な HTML / CSS / JS。`docs/` は `.assetsignore` で公開の対象外。CSS は 1 年間キャッシュされるので、`design-tokens.css` を変えたら読み込みの `?v=` も変える

## Exceptions to TriTail standard
- 色：共通の青（#2563EB）は使わず、ロゴに合わせた今の色を使う。理由＝既存のブランド。範囲＝サイト全体。見直し＝ブランドを変える時
- 共通の `tokens/design-tokens.css` にある `html` と `:focus-visible` の指定は入れていない。理由＝今の見た目が変わるため

## 規約に届いていない所（2026-12-22 時点。直す時は先に承認を取る）
- 11px 前後の小さい文字の指定が 24 か所（目安は 12px 以上）
- 白地に金色の文字（明るさの差 約 2.3。目安は 4.5 以上）
