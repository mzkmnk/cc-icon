# 技術スタック

## フロントエンド
- **Angular 20** - モダンなTypeScriptフレームワーク
- **TypeScript 5.8** - フロントエンドの主要言語
- **CSS** - スタイリング（angular.jsonの設定に関わらず、コンポーネントスタイルはCSSを使用）
- **RxJS 7.8** - リアクティブプログラミング
- **Zone.js** - 変更検知

## バックエンド
- **Rust** - ネイティブバックエンド言語
- **Tauri 2** - デスクトップアプリフレームワーク
- **Serde** - JSONシリアライゼーション/デシリアライゼーション

## ビルドシステム
- **Angular CLI** - フロントエンドビルドシステム
- **Cargo** - Rustパッケージマネージャー・ビルドツール
- **Tauri CLI** - デスクトップアプリバンドリング

## パッケージ管理
- **pnpm** - Node.jsパッケージマネージャー（tauri.conf.jsonで設定）
- **Cargo** - Rust依存関係管理

## よく使用するコマンド

### 開発
```bash
# 開発サーバー起動（Angular + Tauri）
npm run tauri dev
# または
pnpm tauri dev

# Angularの開発サーバーのみ起動
npm start
# または 
pnpm start
```

### ビルド
```bash
# プロダクション用ビルド
npm run tauri build
# または
pnpm tauri build

# Angularのみビルド
npm run build
# または
pnpm build
```

### Angular固有
```bash
# コンポーネント、サービスなどの生成
ng generate component my-component
ng generate service my-service

# ウォッチモードで実行
npm run watch
```

## 開発サーバー
- Angular開発サーバーはポート **1420** で動作
- 開発時、Tauriは `http://localhost:1420` に接続