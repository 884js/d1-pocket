# D1 Pocket - Cloudflare D1 Mobile Viewer

## 概要

Cloudflare D1データベースをスマートフォンから閲覧できるモバイルアプリ。
Expo (React Native) で開発し、iOS/Android両対応。

## 背景・課題

- Cloudflare D1はダッシュボードからしか確認できず、モバイルでの操作性が悪い
- 外出先やスマホからサッと確認したいニーズがある
- CloudflareにはサードパーティOAuthがないため、SaaS型での提供は困難

## 解決策

- ユーザー自身のAPIトークンをデバイスのセキュアストレージに保存
- Cloudflare D1 REST APIを直接叩く構成
- サーバー不要、トークンは外部に送信されない

---

## 機能要件

### Phase 1（MVP）

| 機能 | 説明 |
|------|------|
| 認証情報登録 | API Token, Account ID をセキュアに保存 |
| データベース一覧 | アカウント内のD1データベースを一覧表示 |
| テーブル一覧 | 選択したDBのテーブル一覧を表示 |
| データ閲覧 | テーブル内のデータをページネーション付きで表示 |
| テーブル構造表示 | カラム名・型の確認 |

### Phase 2（将来）

| 機能 | 説明 |
|------|------|
| SQLクエリ実行 | SELECT文の実行（読み取り専用） |
| 複数アカウント対応 | 複数のCloudflareアカウントを切り替え |
| お気に入りDB | よく使うDBをピン留め |
| データ検索・フィルタ | カラムで絞り込み |
| ダークモード | テーマ切り替え |

---

## 非機能要件

| 項目 | 要件 |
|------|------|
| 対応OS | iOS 14+, Android 10+ |
| セキュリティ | APIトークンはSecureStoreに暗号化保存 |
| オフライン | オフライン時はエラー表示（キャッシュは将来検討） |
| パフォーマンス | 1000行程度のデータは快適に表示 |

---

## 技術スタック

| カテゴリ | 技術 |
|----------|------|
| フレームワーク | Expo SDK 52+ |
| 言語 | TypeScript |
| ルーティング | Expo Router v4 |
| 状態管理 | Zustand |
| セキュア保存 | expo-secure-store |
| HTTP通信 | fetch (ネイティブ) |
| UI | React Native標準 + カスタムコンポーネント |

---

## 画面構成

```
┌─────────────────────────────────────────────────────────┐
│                        App                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  (未設定時)           (設定済み)                         │
│      │                    │                             │
│      ▼                    ▼                             │
│  ┌────────┐         ┌──────────┐                       │
│  │ Setup  │         │  Tabs    │                       │
│  │ Screen │         │          │                       │
│  └────────┘         ├──────────┤                       │
│                     │ - DBs    │ データベース一覧        │
│                     │ - Tables │ テーブル一覧           │
│                     │ - Settings│ 設定                 │
│                     └──────────┘                       │
│                           │                             │
│                           ▼                             │
│                     ┌──────────┐                       │
│                     │ Table    │ テーブル詳細           │
│                     │ Detail   │ (モーダル or 画面)     │
│                     └──────────┘                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 画面詳細

#### 1. セットアップ画面 (`/setup`)
- API Token入力フィールド
- Account ID入力フィールド
- 保存ボタン
- トークン作成方法へのリンク

#### 2. データベース一覧 (`/databases`)
- D1データベースの一覧
- 各DBの名前、作成日時、サイズを表示
- タップで選択 → テーブル一覧へ

#### 3. テーブル一覧 (`/tables`)
- 選択したDBのテーブル一覧
- 各テーブルの行数を表示
- タップでデータ閲覧へ

#### 4. テーブル詳細 (`/table/[name]`)
- カラム情報（名前、型）
- データ一覧（横スクロール対応）
- ページネーション（50件ずつ）

#### 5. 設定 (`/settings`)
- 登録済みの認証情報表示（トークンはマスク）
- 認証情報の編集・削除
- アプリ情報

---

## API設計

### Cloudflare D1 REST API

#### ベースURL
```
https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database
```

#### 認証ヘッダー
```
Authorization: Bearer {api_token}
Content-Type: application/json
```

#### 使用エンドポイント

| メソッド | パス | 用途 |
|----------|------|------|
| GET | `/` | データベース一覧取得 |
| GET | `/{database_id}` | データベース詳細取得 |
| POST | `/{database_id}/query` | SQLクエリ実行 |

#### クエリ例

```typescript
// テーブル一覧取得
{
  "sql": "SELECT name FROM sqlite_master WHERE type='table'"
}

// テーブル構造取得
{
  "sql": "PRAGMA table_info('table_name')"
}

// データ取得（ページネーション）
{
  "sql": "SELECT * FROM table_name LIMIT 50 OFFSET 0"
}

// 行数取得
{
  "sql": "SELECT COUNT(*) as count FROM table_name"
}
```

---

## ディレクトリ構成

```
d1-pocket/
├── app/
│   ├── _layout.tsx           # ルートレイアウト
│   ├── index.tsx             # エントリー（リダイレクト）
│   ├── setup.tsx             # セットアップ画面
│   ├── (tabs)/
│   │   ├── _layout.tsx       # タブレイアウト
│   │   ├── databases.tsx     # DB一覧
│   │   ├── tables.tsx        # テーブル一覧
│   │   └── settings.tsx      # 設定
│   └── table/
│       └── [name].tsx        # テーブル詳細
├── components/
│   ├── DataTable.tsx         # データテーブル表示
│   ├── EmptyState.tsx        # 空状態表示
│   └── LoadingSpinner.tsx    # ローディング
├── lib/
│   ├── cloudflare.ts         # Cloudflare API クライアント
│   ├── storage.ts            # SecureStore ラッパー
│   └── types.ts              # 型定義
├── stores/
│   └── appStore.ts           # Zustand ストア
├── app.json                  # Expo設定
├── package.json
├── tsconfig.json
└── README.md
```

---

## セキュリティ考慮事項

1. **トークン保存**
   - `expo-secure-store` を使用（iOS: Keychain, Android: Keystore）
   - アプリ削除時に自動消去

2. **通信**
   - HTTPS必須（Cloudflare APIはHTTPSのみ）
   - トークンはAuthorizationヘッダーでのみ送信

3. **権限**
   - 推奨トークン権限: `D1:Read` のみ
   - 書き込み権限は不要（閲覧専用のため）

---

## 開発ロードマップ

### Week 1
- [ ] プロジェクト初期化
- [ ] Cloudflare APIクライアント実装
- [ ] セットアップ画面
- [ ] セキュアストレージ連携

### Week 2
- [ ] データベース一覧画面
- [ ] テーブル一覧画面
- [ ] テーブル詳細画面

### Week 3
- [ ] ページネーション実装
- [ ] エラーハンドリング
- [ ] UI/UX改善

### Week 4
- [ ] テスト
- [ ] README整備
- [ ] ストア公開準備

---

## 配布方法

1. **GitHub公開（OSS）**
   - ソースコード公開
   - 自分でビルドして使いたい人向け

2. **App Store / Google Play**
   - ビルド済みアプリを配布
   - 審査を通す必要あり

3. **Expo Go（開発中）**
   - 開発者向けのテスト配布

---

## ライセンス

MIT License

---

## 参考リンク

- [Cloudflare D1 Documentation](https://developers.cloudflare.com/d1/)
- [Cloudflare API - D1](https://developers.cloudflare.com/api/resources/d1/)
- [Expo Documentation](https://docs.expo.dev/)
- [expo-secure-store](https://docs.expo.dev/versions/latest/sdk/securestore/)
