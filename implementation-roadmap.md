# 新卒ポータルアプリ 実装手順

# Phase1 環境構築

-   Node.js
-   VSCode
-   Git
-   Xcode
-   Android Studio
-   Docker / Docker Compose

------------------------------------------------------------------------

# Phase2 リポジトリ構成（モノレポ）

-   GitHubリポジトリ作成（1リポジトリ）
-   ディレクトリ構成

``` text
portal-app/
├── apps/
│   ├── backend/    # Laravel API
│   └── frontend/   # Expo / React Native
├── README.md
└── .gitignore
```

-   `.gitignore`はbackend（PHP/Laravel）・frontend（Node/Expo）両方の生成物を除外するよう設定
-   CIはパスベースで分岐（`apps/backend/**`変更時のみバックエンドCI、`apps/frontend/**`変更時のみフロントエンドCIを実行）
-   デプロイフローはbackend/frontendで完全に分離したまま運用（モノレポ専用ビルドツールは導入しない）

------------------------------------------------------------------------

# Phase3 バックエンド構築（Laravel API + MySQL）

-   `apps/backend`配下にDocker環境構築（Laravel Sail、またはdocker-composeでPHP・MySQL・Nginxコンテナを用意）
-   Laravel プロジェクト作成
-   MySQL接続設定（.env）
-   Laravel Sanctumのインストール・設定（認証トークン発行）
-   ユーザーテーブル等の基本マイグレーション作成
-   APIルーティングの初期設計（認証・ユーザー情報・チャット・紹介ページ用エンドポイント）

------------------------------------------------------------------------

# Phase4 プロジェクト作成（フロントエンド）

``` bash
cd apps/frontend
npx create-expo-app . -t expo-template-blank-typescript
```

------------------------------------------------------------------------

# Phase5 ライブラリ導入

``` bash
npx expo install expo-router
npm install axios
npm install zustand
npm install @tanstack/react-query
npm install react-hook-form
npm install zod
npm install nativewind
npx expo install @react-native-async-storage/async-storage
npx expo install expo-notifications
```

------------------------------------------------------------------------

# Phase6 共通基盤

-   Router設定
-   APIクライアント作成（axios + Laravel Sanctum認証ヘッダー対応）
-   Repository層 / Service層の設計（MVVM構成に基づく）
-   Zustand Store作成
-   TanStack Query設定
-   Zod + React Hook Formによる入力検証基盤

------------------------------------------------------------------------

# Phase7 認証機能（Sanctum）

-   ログイン画面（Sanctumトークン発行）
-   ログアウト機能（トークン破棄）
-   認証トークン保存（AsyncStorage）
-   自動ログイン

------------------------------------------------------------------------

# Phase8 トップページ・チャット機能

-   ユーザーグループ一覧
-   グループチャット画面（メッセージ送受信）
-   メッセージ取得（TanStack Queryのポーリングで暫定対応。リアルタイム化はPhase13で対応）

------------------------------------------------------------------------

# Phase9 紹介ページ機能

-   新卒紹介ページ（ユーザーカード表示：画像＋ネーム＋一言（500文字制限））
-   社員紹介ページ（新卒紹介と同様＋配属先・ロールのカラム追加）
-   ※画像はアカウント発行時にadmin側が用意するため、アプリ側でのアップロード機能は不要。画像URLの表示のみ実装

------------------------------------------------------------------------

# Phase10 ユーザー機能

-   マイページ
-   プロフィール編集（ネーム、Eメール、パスワード）
-   ※アイコンはadmin提供画像を表示。アプリ側での変更機能は実装しない

------------------------------------------------------------------------

# Phase11 通知機能

-   Push通知許可設定（expo-notifications）
-   Expo Push Tokenの取得・サーバー登録
-   チャットへの新規メッセージ送信時、送信者以外の参加者全員にPush通知
-   ※この通知方式が実現できない場合、通知機能自体は実装しない（代替手段は設けない）

------------------------------------------------------------------------

# Phase12 品質向上

-   Error Handling
-   Loading
-   Empty View

------------------------------------------------------------------------

# Phase13 リアルタイム通信（保留分・最終対応）

-   リアルタイム配信サービスの選定（Pusher / Laravel Echo / Socket.io等）
-   チャットのリアルタイム受信実装
-   ポーリング処理の置き換え

------------------------------------------------------------------------

# Phase14 手動テスト

-   各画面の動作確認
-   チャット送受信・Push通知の動作確認
-   ログイン／ログアウト・自動ログインの確認
