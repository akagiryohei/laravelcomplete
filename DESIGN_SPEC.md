# 健康の森 - UIデザイン設計書
## Design Specification for Claude Design / Figma

---

## 1. プロジェクト概要 (Project Overview)

| 項目 | 内容 |
|------|------|
| **サービス名** | 健康の森 (Kenko no Mori / Health Forest) |
| **種別** | ECサイト（オンラインショッピング） |
| **対象ユーザー** | ゲスト / 一般ユーザー / 管理者（事業者） |
| **言語** | 日本語メイン |
| **現行技術** | Laravel 6, Bootstrap 5, Vue.js 2, jQuery |

### ユーザーロール
| ロール | 説明 |
|--------|------|
| **ゲスト** | 未ログイン。商品閲覧のみ可能 |
| **一般ユーザー (role=1)** | ショッピング・レビュー・いいね・プロフィール管理 |
| **管理者 (role=0)** | 商品管理・ユーザー一覧閲覧 |

---

## 2. デザイントークン (Design Tokens)

### カラーパレット

```
Primary Colors:
  --color-primary:     #3490dc   (Blue  - primary actions)
  --color-success:     #38c172   (Green - success / headers)
  --color-danger:      #e3342f   (Red   - destructive actions / liked hearts)
  --color-warning:     #f6993f   (Orange)
  --color-purple:      #9561e2
  --color-yellow:      #ffed4a
  --color-teal:        #4dc0b5
  --color-cyan:        #6cb2eb

Neutral Colors:
  --color-bg:          #f8fafc   (Body background - light gray)
  --color-white:       #ffffff
  --color-text:        #212529   (Bootstrap default dark)
  --color-muted:       #6c757d

Header Variants:
  --header-green:      #38c172   (健康の森 green banner)
  --header-blue:       #3490dc   (Laravel blue banner - auth pages)
```

### タイポグラフィ

```
Font Family: 'Nunito', sans-serif (Google Fonts)
Base Size:   0.9rem
Line Height: 1.6

Scale:
  h4 (page titles):   1.5rem, font-weight: 700
  h5 (card titles):   1.25rem, font-weight: 600
  body:               0.9rem
  small/muted:        0.8rem
```

### スペーシング (Bootstrap 5 based)

```
Base unit: 4px (0.25rem)
Spacing scale: 0, 4, 8, 12, 16, 24, 32, 48px
Container max-width: 1140px (Bootstrap lg)
Card width (product): 18rem (288px) fixed
```

### ボーダー・シャドウ

```
Border radius: 0.25rem (cards, inputs, buttons)
Card shadow:   0 1px 3px rgba(0,0,0,0.1)
Navbar shadow: 0 2px 4px rgba(0,0,0,0.04)
```

---

## 3. コンポーネントライブラリ (Component Library)

### 3-1. ナビゲーションバー (Navbar)

```
Layout: Fixed top, white background (#ffffff), md breakpoint collapse
Height: 56px

Left:
  - Brand logo text "Laravel" (link)
    - Guest: → /welcome
    - Auth:  → /loginindex

Right (Guest):
  - "Login" text link
  - "Register" text link

Right (Authenticated):
  - Username dropdown trigger
    Dropdown items:
      - "Logout" (POST /logout)
      - "◆プロフィール" (→ /userprofiles)
      - "◆カート情報" (→ /purchases)
      - "◆購入履歴" (→ /purchaseplus)

Mobile: Hamburger toggle, collapsible menu
```

### 3-2. プロダクトカード (Product Card)

```
Width: 18rem (288px) fixed
Structure:
  ┌─────────────────────┐
  │  [Product Image]    │  ← img, 100% width, auto height
  │  card-body          │
  │    Product Name     │  ← card-title h5
  │    ¥Price           │  ← card-text
  │    [Action Button]  │  ← btn btn-primary or btn-success
  │    [Like Button]    │  ← AJAX toggle (authenticated only)
  │    [❤ Count]        │  ← goodsCount span
  └─────────────────────┘

States:
  - Default: heart icon, gray
  - Liked (.loved): heart icon, color: red
  - Hover: card slight elevation

Variants:
  A. Guest view:    Image + Name + Price + "商品詳細" button
  B. User view:     Image + Name + Price + "商品詳細" + Like toggle
  C. Admin view:    Image + Name + Price + "非表示/表示" + "商品編集"
  D. Cart view:     Image + Name + Price + Quantity + "−" "＋" "削除"
  E. Purchase view: Image + Name + Price + Quantity + Date (read-only)
  F. Likes view:    Image + Name + Price (read-only)
```

### 3-3. 検索・フィルターバー (Search & Filter Bar)

```
Layout: inline form, horizontal
Fields:
  - Text input: placeholder "検索" (keyword search)
  - Select "最低金額": options [1000, 3000, 5000, 10000] (¥)
  - Select "最高金額": options [1000, 3000, 5000, 10000] (¥)
  - Button "検索" (btn-primary)

GET method → /generals or /welcome
```

### 3-4. フォームグループ (Form Group)

```
Layout: Bootstrap row
  col-md-4: label (text-md-right, col-form-label)
  col-md-6: input (form-control)
  col-md-2: error message (invalid-feedback, text-danger)

States:
  - Default: neutral border
  - Error:   red border + error message below
  - Focus:   blue border glow

Validation display:
  @error directive → span.invalid-feedback
```

### 3-5. ボタン (Buttons)

```
Primary:     btn btn-primary   (#3490dc) - メイン操作
Success:     btn btn-success   (#38c172) - 確定・完了
Danger:      btn btn-danger    (#e3342f) - 削除・退会
Secondary:   btn btn-secondary (#6c757d) - 戻るボタン
Link-style:  btn btn-link              - テキストリンク

Sizes used: default, w-25 (purchase form)

Destructive actions: onclick="return confirm('確認メッセージ')"
```

### 3-6. アラート (Alert)

```
Success: .alert.alert-success (green) - セッションステータス
Error:   .alert.alert-danger  (red)  - バリデーションエラー

Error display pattern:
  <div class="alert alert-danger">
    <ul>
      <li>エラーメッセージ1</li>
      <li>エラーメッセージ2</li>
    </ul>
  </div>
```

### 3-7. ページヘッダーバナー (Page Header Banner)

```
Pattern A - Green (一般ユーザー向け):
  Background: #38c172
  Text: "健康の森" white, centered, padding 16px

Pattern B - Blue (認証ページ):
  Background: #3490dc
  Text: "Laravel" white, centered, padding 16px
```

---

## 4. ページ仕様 (Page Specifications)

---

### PAGE 01: ウェルカムページ (Welcome / Guest Landing)
**Route:** `GET /` or `GET /welcome`
**Access:** Guest (ログイン不要)

```
┌─────────────────────────────────────┐
│  [Navbar] Logo | Login | Register   │
├─────────────────────────────────────┤
│  ┌─────────────────────────────────┐│
│  │  🌿 健康の森  (green banner)    ││
│  └─────────────────────────────────┘│
│                                     │
│  [Search Bar]                       │
│  [商品名検索___] [最低¥▼] [最高¥▼] [検索]│
│                                     │
│  Product Grid (flex wrap)           │
│  ┌──────┐ ┌──────┐ ┌──────┐        │
│  │Card A│ │Card B│ │Card C│  ...   │
│  └──────┘ └──────┘ └──────┘        │
└─────────────────────────────────────┘

Product Card content (Guest):
  - Image
  - Product Name
  - Price
  - [商品詳細] button → /generalnon/{id}/edit
```

---

### PAGE 02: 商品一覧（一般ユーザー）
**Route:** `GET /generals`
**Access:** 一般ユーザー (role=1)

```
┌─────────────────────────────────────┐
│  [Navbar] ...ドロップダウン          │
├─────────────────────────────────────┤
│  🌿 健康の森  (green banner)        │
│                                     │
│  [Search Bar] 同上                  │
│                                     │
│  Product Grid (flex wrap)           │
│  ┌──────────────┐                   │
│  │ [Image]      │                   │
│  │ Name         │                   │
│  │ ¥Price       │                   │
│  │ [商品詳細]   │                   │
│  │ [♡ N件]      │ ← AJAX like      │
│  └──────────────┘                   │
└─────────────────────────────────────┘

AJAX Like Behavior:
  - Click ♡ → POST /ajaxgood {product_id}
  - Toggle .loved class (red color)
  - Update count display
```

---

### PAGE 03: 商品詳細（ゲスト）
**Route:** `GET /generalnon/{id}/edit`
**Access:** Guest

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐    │
│  │ Product Card (detail view)  │    │
│  │  [Image]                    │    │
│  │  商品名                      │    │
│  │  説明文                      │    │
│  │  ¥Price                    │    │
│  └─────────────────────────────┘    │
│                                     │
│  ┌─────────────────────────────┐    │
│  │ Menu                        │    │
│  │  [商品購入へ] → /login      │    │
│  │  [トップページへ戻る]        │    │
│  └─────────────────────────────┘    │
│                                     │
│  Reviews                            │
│  ─────────────────────────          │
│  レビュータイトル                    │
│  コメント内容                        │
│  ─────────────────────────          │
└─────────────────────────────────────┘
```

---

### PAGE 04: 商品詳細（ログイン済み）
**Route:** `GET /generals` → detail (via purchases/edit or general form)
**Access:** 一般ユーザー (role=1)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐    │
│  │ [Image] 商品名 説明 ¥Price  │    │
│  └─────────────────────────────┘    │
│                                     │
│  カートへ追加                        │
│  個数 [___] [カートへ追加]           │
│                                     │
│  レビュー投稿                        │
│  タイトル [___________]             │
│  レビュー [___________]             │
│           [レビュー投稿]             │
│                                     │
│  ─── レビュー一覧 ───               │
│  タイトル: ...                       │
│  コメント: ...                       │
│  ────────────────                   │
│                                     │
│  [トップページへ戻る]                │
└─────────────────────────────────────┘
```

---

### PAGE 05: ログイン
**Route:** `GET /login`
**Access:** Guest

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│        ┌───────────────────┐        │
│        │  🔵 Laravel       │        │ ← blue banner
│        ├───────────────────┤        │
│        │  Email Address    │        │
│        │  [_____________]  │        │
│        │  Password         │        │
│        │  [_____________]  │        │
│        │  □ 記録しますか？  │        │
│        │                   │        │
│        │  [ログイン]       │        │
│        │  パスワードを忘れ  │        │
│        │  [新規登録へ]     │        │
│        └───────────────────┘        │
└─────────────────────────────────────┘
```

---

### PAGE 06: 新規ユーザー登録
**Route:** `GET /register`
**Access:** Guest

```
Fields:
  - ユーザー名 (text, required)
  - メールアドレス (email, required)
  - パスワード (password, required)
  - パスワード再入力 (password, required)

Actions:
  - [登録] → POST /register
  
Error display: alert-danger with list of errors
```

---

### PAGE 07: パスワードリセット
**Route:** `GET /password/reset`
**Access:** Guest

```
Fields:
  - メールアドレス (email)
Actions:
  - [Send Password Reset Link]
```

---

### PAGE 08: ホーム / ダッシュボード
**Route:** `GET /home`
**Access:** 認証済みユーザー (全ロール)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│     ┌───────────────────────┐       │
│     │ Dashboard             │       │
│     │                       │       │
│     │ You are logged in!    │       │
│     │                       │       │
│     │ [トップ画面]           │       │ → /generals
│     │ [事業者専用画面トップ]  │       │ → /admins (admin only)
│     │                       │       │
│     │ [退会ボタン]           │       │ ← DELETE /users/{id}
│     └───────────────────────┘       │
└─────────────────────────────────────┘
```

---

### PAGE 09: カート一覧
**Route:** `GET /purchases`
**Access:** 一般ユーザー (role=1)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ★カート一覧★  (h4, centered)       │
│                                     │
│  [購入ページへ]  [お客様情報に戻る]  │
│                                     │
│  Product Grid (flex wrap)           │
│  ┌──────────────────┐               │
│  │ [Image]          │               │
│  │ 商品名            │               │
│  │ ¥Price           │               │
│  │ 数量: N          │               │
│  │ [削除] [−] [＋]  │               │
│  └──────────────────┘               │
└─────────────────────────────────────┘

Quantity controls:
  PATCH /purchases/{id}  name="minus" or name="plus"
Delete:
  DELETE /purchases/{id}  (confirm dialog)
```

---

### PAGE 10: 購入フォーム（配送先入力）
**Route:** `GET /users/{id}/edit`
**Access:** 一般ユーザー (role=1)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ★購入ページ★  (card header)        │
│                                     │
│  氏名        [_______________]      │
│  電話番号    [_______________]      │
│  郵便番号    [_______________]      │
│  住所        [_______________]      │
│                                     │
│  [購入完了]   [カートへ戻る]         │
│                                     │
│  [トップページへ戻る]                │
└─────────────────────────────────────┘

Action: PATCH /users/{id} → purchase completion
```

---

### PAGE 11: 購入完了
**Route:** (POST result)
**Access:** 一般ユーザー (role=1)

```
★購入完了★  (h4, centered)

[ホーム画面へ]

Note: Currently minimal - placeholder for product display
```

---

### PAGE 12: 購入履歴
**Route:** `GET /purchaseplus`
**Access:** 一般ユーザー (role=1)

```
★購入一覧★  (h4, centered)

[お客様情報に戻る]

Product Grid (read-only):
  - Image, Name, Price, Quantity, 購入日 (created_at)
```

---

### PAGE 13: ユーザープロフィール
**Route:** `GET /userprofiles`
**Access:** 一般ユーザー (role=1)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ お客様情報   │ │ メニュー     │  │
│  │              │ │              │  │
│  │ 名前: ○○     │ │ ◆いいね一覧  │  │
│  │ Mail: ○○     │ │ ◆カート情報  │  │
│  │ TEL:  ○○     │ │ ◆購入履歴   │  │
│  │ 〒:   ○○     │ │              │  │
│  │ 住所: ○○     │ │ [退会]       │  │
│  │              │ │              │  │
│  │ [情報編集]   │ │              │  │
│  └──────────────┘ └──────────────┘  │
└─────────────────────────────────────┘

Layout: 2-column flex (equal width)
```

---

### PAGE 14: ユーザー情報編集
**Route:** `GET /userplus/{id}/edit`
**Access:** 一般ユーザー (role=1)

```
★お客様情報更新★  (card header)

Fields (col-md-4 label | col-md-6 input):
  - ユーザー名
  - メールアドレス
  - 電話番号
  - 郵便番号
  - 住所（都道府県ID）

Actions:
  - [お客様情報更新] (confirm dialog) → PATCH /userplus/{id}
  - [お客様情報に戻る] → /userprofiles
```

---

### PAGE 15: いいね一覧
**Route:** `GET /goodindexs`
**Access:** 一般ユーザー (role=1)

```
★いいね一覧★  (h4, centered)

[お客様情報に戻る]

Product Grid (read-only):
  - Image, Name, Price
```

---

### PAGE 16: 管理者ホーム
**Route:** `GET /admins`
**Access:** 管理者 (role=0)

```
┌─────────────────────────────────────┐
│  [Navbar]                           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐    │
│  │ 商品情報                    │    │
│  │  ◆商品登録                  │    │ → /products/create
│  │  ◆商品編集・一覧・非表示設定 │    │ → /products
│  └─────────────────────────────┘    │
│                                     │
│  ┌─────────────────────────────┐    │
│  │ お客様情報                  │    │
│  │  ◆お客様一覧                │    │ → /useradmins
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

---

### PAGE 17: 商品登録（管理者）
**Route:** `GET /products/create`
**Access:** 管理者 (role=0)

```
商品登録ページ  (card header)

Fields:
  - 商品名 (text, required)
  - 金額 (number, required)
  - 画像 (file input, required)
  - 商品説明文 (textarea, required)

Actions:
  - [入力確定] → POST /products (multipart/form-data)
  - [事業者専用画面トップ画面] → /admins
```

---

### PAGE 18: 商品一覧・管理（管理者）
**Route:** `GET /products`
**Access:** 管理者 (role=0)

```
商品編集  (h4, centered)

[事業者専用画面トップ画面]

Product Grid:
  Active (del_flg=0):
    - Image, Name, Price
    - [非表示] button (DELETE → soft-delete)
    - [商品編集] button → /products/{id}/edit

  Hidden (del_flg=1):
    - Image, Name, Price (grayed out / muted)
    - [表示] button (DELETE → restore)
```

---

### PAGE 19: 商品編集（管理者）
**Route:** `GET /products/{id}/edit`
**Access:** 管理者 (role=0)

```
Fields (pre-filled):
  - 商品名
  - 金額
  - 画像 (shows current + file input for new)
  - 商品説明文 (textarea)

Actions:
  - [編集登録] → PATCH /products/{id}
```

---

### PAGE 20: お客様一覧（管理者）
**Route:** `GET /useradmins`
**Access:** 管理者 (role=0)

```
ユーザー一覧  (card header)

[事業者専用画面トップ画面]

List:
  - Username (per user, paragraph)
```

---

## 5. 画面遷移フロー (User Flows)

### 5-1. ゲスト → 購入フロー

```
/ (Welcome)
  └→ [商品詳細] → /generalnon/{id}/edit
        └→ [商品購入へ] → /login
              └→ [ログイン成功] → /loginindex
                    └→ /generals (商品一覧)
```

### 5-2. 一般ユーザー ショッピングフロー

```
/generals (商品一覧)
  └→ [商品詳細] → detail view
        └→ [カートへ追加] → PATCH /purchaseupdateplus/{id}
              ↓
/purchases (カート一覧)
  ├→ [−][＋] 数量変更
  ├→ [削除] カートから削除
  └→ [購入ページへ] → /users/{id}/edit
        └→ [購入完了] → PATCH /users/{id}
              └→ 購入完了画面 → /home
```

### 5-3. 一般ユーザー いいねフロー

```
/generals (商品一覧)
  └→ [♡] AJAX POST /ajaxgood
       → heart turns red, count updates (no page reload)

/goodindexs (いいね一覧)
  └→ liked products displayed (read-only)
```

### 5-4. 管理者 商品管理フロー

```
/admins (管理者ホーム)
  ├→ [商品登録] → /products/create → POST /products
  └→ [商品一覧] → /products
        ├→ [商品編集] → /products/{id}/edit → PATCH /products/{id}
        ├→ [非表示] → DELETE /products/{id} (del_flg=1)
        └→ [表示]   → DELETE /products/{id} (del_flg=0 restore)
```

---

## 6. レスポンシブ対応 (Responsive Behavior)

| Breakpoint | Width    | 挙動 |
|------------|----------|------|
| xs         | <576px   | 1列 product grid, stacked forms |
| sm         | ≥576px   | 1-2列 product grid |
| md         | ≥768px   | 2-3列 product grid, side-by-side forms |
| lg         | ≥992px   | 3-4列 product grid |
| xl         | ≥1200px  | コンテナ max-width 1140px |

### Navbar
- md以上: 横並びメニュー
- md未満: ハンバーガーメニュー → トグルで展開

### Product Grid
- Flexbox wrap: `d-flex justify-content-between flex-sm-wrap`
- カード幅: 18rem fixed (カード数に応じて折り返し)

---

## 7. インタラクション仕様 (Interaction Specs)

### 7-1. いいね (AJAX Like)

```
Trigger: Click .js-good-toggle
State change:
  - Add .loved class → color: red
  - Remove .loved class → color: default
Request: POST /ajaxgood { product_id: N, _token: CSRF }
Response: updated count (integer)
UI update: .goodsCount.textContent = response
Error: console.error (silent fail)
```

### 7-2. 削除確認ダイアログ

```
Trigger: onclick="return confirm('メッセージ')"
Applies to:
  - カートアイテム削除: "削除しますか？"
  - 商品非表示: "非表示にしますか？"
  - 退会: "退会しますか？"
  - ユーザー情報更新: "更新しますか？"
Behavior: キャンセルで送信中止
```

### 7-3. フォームバリデーション

```
Server-side only (Laravel validation)
Display: .invalid-feedback, .alert.alert-danger
Old values preserved via old() helper on error
```

---

## 8. 画像・アセット仕様 (Assets)

### 商品画像
```
Storage: /public/ (directly)
Reference: <img src="{{ asset($product->img) }}">
Format: any (no restriction currently)
Recommended: WebP/JPEG, max 800x600px
```

### アイコン
```
Current: Unicode characters (♡, ★, ◆)
Recommended upgrade: Font Awesome or Heroicons
```

---

## 9. アクセシビリティ考慮事項 (Accessibility Notes)

| 項目 | 現状 | 推奨 |
|------|------|------|
| フォームラベル | 部分的に実装 | 全inputにfor/id対応 |
| 画像 alt テキスト | 未実装 | 商品名をaltに設定 |
| カラーコントラスト | Bootstrap標準 | WCAG AA準拠確認 |
| キーボード操作 | Bootstrap基本のみ | カスタム要素に追加対応 |
| ARIA属性 | 未実装 | ドロップダウン等に追加 |

---

## 10. 改善提案 (Design Improvement Suggestions)

以下はClaude Designでの再設計時に検討すべき改善点です：

### UX改善
1. **商品一覧のページネーション** - 商品が増えた際のスクロール対策
2. **カートバッジ** - Navbarにカート件数バッジを表示
3. **購入完了ページ** - 現在ほぼ空。購入内容サマリーを表示
4. **在庫表示** - 商品の在庫状態の可視化
5. **価格表示の統一** - ¥記号 + カンマ区切りフォーマット

### UI改善
1. **ヒーローイメージ** - ウェルカムページのビジュアル強化
2. **ローディング状態** - AJAX処理中のスピナー
3. **空状態デザイン** - カート空/いいね0時の表示
4. **Toast通知** - 操作完了時のフィードバック（現在はページリロード）
5. **商品画像の統一サイズ** - アスペクト比固定でレイアウト崩れ防止

### レイアウト改善
1. **管理者ダッシュボード** - 統計情報・KPIの追加
2. **ユーザープロフィール** - アバター画像対応
3. **レビュー表示** - 星評価UIの追加

---

## 11. ページ一覧サマリー (Page Inventory)

| No | ページ名 | Route | Access |
|----|----------|-------|--------|
| 01 | ウェルカム（商品一覧） | GET / | Guest |
| 02 | 商品一覧（ログイン済み） | GET /generals | User |
| 03 | 商品詳細（ゲスト） | GET /generalnon/{id}/edit | Guest |
| 04 | 商品詳細（ログイン済み） | GET /generals | User |
| 05 | ログイン | GET /login | Guest |
| 06 | 新規登録 | GET /register | Guest |
| 07 | パスワードリセット | GET /password/reset | Guest |
| 08 | ホーム/ダッシュボード | GET /home | Auth |
| 09 | カート一覧 | GET /purchases | User |
| 10 | 購入フォーム | GET /users/{id}/edit | User |
| 11 | 購入完了 | - | User |
| 12 | 購入履歴 | GET /purchaseplus | User |
| 13 | プロフィール | GET /userprofiles | User |
| 14 | プロフィール編集 | GET /userplus/{id}/edit | User |
| 15 | いいね一覧 | GET /goodindexs | User |
| 16 | 管理者ホーム | GET /admins | Admin |
| 17 | 商品登録 | GET /products/create | Admin |
| 18 | 商品一覧・管理 | GET /products | Admin |
| 19 | 商品編集 | GET /products/{id}/edit | Admin |
| 20 | お客様一覧 | GET /useradmins | Admin |

**合計: 20ページ**
