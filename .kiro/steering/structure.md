# プロジェクト構造

## ルートレベル
```
cc-icon/
├── src/                    # Angularフロントエンドソース
├── src-tauri/             # Tauri/Rustバックエンドソース
├── package.json           # Node.js依存関係とスクリプト
├── angular.json           # Angular CLI設定
├── tsconfig.json          # TypeScript設定
└── tsconfig.app.json      # アプリ固有のTypeScript設定
```

## フロントエンド構造 (`src/`)
```
src/
├── app/                   # Angularアプリケーションコード
│   ├── app.component.*    # ルートコンポーネント（HTML、CSS、TS）
│   ├── app.config.ts      # アプリケーション設定
│   └── app.routes.ts      # ルーティング設定
├── assets/                # 静的アセット（画像、アイコン）
├── index.html             # メインHTMLテンプレート
├── main.ts                # Angularブートストラップエントリーポイント
└── styles.css             # グローバルスタイル
```

## バックエンド構造 (`src-tauri/`)
```
src-tauri/
├── src/
│   ├── main.rs            # Rustアプリケーションエントリーポイント
│   └── lib.rs             # Tauriコマンドを含むメインライブラリ
├── icons/                 # 各プラットフォーム用アプリケーションアイコン
├── capabilities/          # Tauriセキュリティ機能
├── gen/                   # 生成されたスキーマとマニフェスト
├── target/                # Rustビルド成果物（gitignore対象）
├── Cargo.toml             # Rust依存関係とメタデータ
├── Cargo.lock             # ロックされた依存関係バージョン
├── tauri.conf.json        # Tauri設定
└── build.rs               # ビルドスクリプト
```

## 規約

### Angularコンポーネント
- コンポーネントセレクターには `app-` プレフィックスを使用
- コンポーネントファイルは `component-name.component.{ts,html,css}` パターンに従う
- コンポーネントは `src/app/` ディレクトリに配置

### Tauriコマンド
- Rustコマンドは `src-tauri/src/lib.rs` で定義
- `#[tauri::command]` 属性を使用
- `run()` 関数内の `invoke_handler` でコマンドを登録
- Angularから `@tauri-apps/api/core` の `invoke()` を使用して呼び出し

### ファイル命名
- **Angular**: ファイルはkebab-case（`my-component.component.ts`）
- **Rust**: ファイルはsnake_case（`my_module.rs`）
- **TypeScript**: 変数はcamelCase、クラスはPascalCase

### アセット
- 静的アセットは `src/assets/` に配置
- アプリアイコンは `src-tauri/icons/` に配置
- アイコンはクロスプラットフォーム対応のため複数サイズ・形式を含める