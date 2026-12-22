# Component Library Governance

## 1. 原則
- 既存コンポーネントを調査してから新規作成する。
- 同じ役割のコンポーネントを重複実装しない。
- 見た目だけでなく、状態・アクセシビリティ・レスポンシブ挙動を共通化する。
- プロジェクトの技術スタックや既存ライブラリを、事前確認なく置き換えない。

## 2. 標準コンポーネント候補
Button, IconButton, TextField, Select, Checkbox, Radio, Switch, Textarea, Badge, Tooltip, Tabs, Breadcrumb, Card, Table, Pagination, Dialog, Drawer, Toast, Alert, Skeleton, EmptyState, LoadingState, ErrorState.

## 3. コンポーネント仕様に含めるもの
- 目的と使用場面
- Props / API
- バリエーション
- サイズ
- 状態一覧
- キーボード操作
- モバイル時の挙動
- 使用例
- 禁止・非推奨パターン

## 4. 変更管理
共通コンポーネントの破壊的変更は、影響範囲と移行方法を示して承認を得る。
