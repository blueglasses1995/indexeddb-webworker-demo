# 第2章: ブラウザストレージ技術の比較

## 📋 目次

1. [概要](#概要)
2. [ブラウザストレージの進化](#ブラウザストレージの進化)
3. [各技術の詳細比較](#各技術の詳細比較)
4. [性能比較](#性能比較)
5. [使い分けガイド](#使い分けガイド)

## 概要

モダンブラウザには複数のデータ永続化技術が存在します。それぞれ異なる目的と特性を持ち、適切な技術選択がアプリケーションのパフォーマンスとユーザー体験に大きく影響します。

## ブラウザストレージの進化

```
Cookie (1994)
  ↓
Web Storage (2009)
  ├─ localStorage
  └─ sessionStorage
  ↓
Web SQL Database (2009) → 廃止
  ↓
IndexedDB (2015)
  ↓
Cache API (2015)
  ↓
Storage API (2017) - クォータ管理
```

### 各時代の課題と解決策

- **Cookie時代の課題**: サイズ制限（4KB）、全リクエストに付与されるオーバーヘッド
- **Web Storage登場**: シンプルなKey-Value型、同期API、5-10MB制限
- **Web SQL廃止理由**: SQLiteの実装に依存、標準化困難
- **IndexedDB誕生**: NoSQL型、大容量、非同期、トランザクション対応

## 各技術の詳細比較

### 1. Cookie

#### 技術原理
- HTTPヘッダーでサーバーとやり取り
- ドメインごとに保存
- 有効期限設定可能

#### 特徴
```javascript
// 設定例
document.cookie = "username=John; expires=Fri, 31 Dec 2024 23:59:59 GMT; path=/";

// 読み取り
const cookies = document.cookie;
```

**長所**:
- サーバーとの自動連携
- 古いブラウザでも動作
- 有効期限の細かい制御

**短所**:
- 容量制限が厳しい（4KB）
- 全HTTPリクエストに付与されパフォーマンス低下
- APIが使いにくい
- セキュリティリスク（XSS、CSRF）

**ユースケース**:
- 認証トークン
- セッション管理
- サーバー側で必要な小さなデータ

---

### 2. localStorage

#### 技術原理
- Key-Value型の同期ストレージ
- オリジンごとに分離
- 永続的に保存（ユーザーが削除するまで）

#### 特徴
```javascript
// 保存
localStorage.setItem('key', 'value');

// 取得
const value = localStorage.getItem('key');

// 削除
localStorage.removeItem('key');

// 全削除
localStorage.clear();

// イベント監視（別タブでの変更を検知）
window.addEventListener('storage', (e) => {
  console.log('Changed:', e.key, e.oldValue, e.newValue);
});
```

**長所**:
- シンプルで使いやすいAPI
- タブ間でデータ共有可能
- storageイベントで同期可能

**短所**:
- 同期APIのためメインスレッドをブロック
- 文字列しか保存できない（JSON.stringify必要）
- 容量制限（5-10MB、ブラウザ依存）
- 構造化データの扱いが不便

**ユースケース**:
- ユーザー設定
- UIの状態保存
- 小さな設定データ
- トークンやフラグ

---

### 3. sessionStorage

#### 技術原理
- localStorageと同じAPI
- タブ/ウィンドウごとに分離
- タブを閉じると削除

#### 特徴
```javascript
// localStorageと同じAPI
sessionStorage.setItem('temporaryData', 'value');
```

**長所**:
- localStorageと同じシンプルさ
- タブごとに独立したストレージ
- 自動クリーンアップ

**短所**:
- localStorageと同じ制限
- タブ間でデータ共有不可
- ページリロードでは保持されるが、タブを閉じると消える

**ユースケース**:
- フォーム入力の一時保存
- ウィザード形式の画面間データ受け渡し
- 一時的なセッションデータ

---

### 4. IndexedDB ⭐ 本カリキュラムの主役

#### 技術原理
- NoSQL型オブジェクトデータベース
- 非同期API（Promise/Event-based）
- トランザクション管理
- インデックスによる高速検索

#### 特徴
```javascript
// データベースを開く
const request = indexedDB.open('MyDatabase', 1);

request.onupgradeneeded = (event) => {
  const db = event.target.result;

  // オブジェクトストア作成
  const store = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });

  // インデックス作成
  store.createIndex('email', 'email', { unique: true });
  store.createIndex('age', 'age', { unique: false });
};

request.onsuccess = (event) => {
  const db = event.target.result;

  // トランザクション開始
  const transaction = db.transaction(['users'], 'readwrite');
  const store = transaction.objectStore('users');

  // データ追加
  store.add({ name: 'John', email: 'john@example.com', age: 30 });
};
```

**長所**:
- 大容量データ対応（数百MB〜数GB、ブラウザ依存）
- 非同期APIでメインスレッドをブロックしない
- 複雑なデータ構造を保存可能
- インデックスによる高速検索
- トランザクションによるデータ整合性
- Web Workerからアクセス可能 ✨
- バイナリデータ（Blob、File）も保存可能

**短所**:
- APIが複雑（学習コスト高い）
- イベントベースのAPIが扱いにくい
- クエリ言語がない（SQLのような柔軟性なし）
- デバッグが難しい

**ユースケース**:
- 大量データのキャッシュ
- オフラインアプリ
- 複雑な構造のアプリケーションデータ
- 画像や動画などのバイナリデータ
- プログレッシブWebアプリ（PWA）

---

### 5. Cache API

#### 技術原理
- HTTPリクエスト/レスポンスをキャッシュ
- Service Workerと連携
- Promise-based API

#### 特徴
```javascript
// キャッシュに保存
caches.open('v1').then(cache => {
  cache.addAll([
    '/index.html',
    '/styles.css',
    '/script.js'
  ]);
});

// キャッシュから取得
caches.match('/index.html').then(response => {
  if (response) {
    return response;
  }
  return fetch('/index.html');
});
```

**長所**:
- HTTPリクエスト/レスポンス専用に最適化
- Service Workerとの統合
- オフライン対応に最適
- ネットワーク戦略の実装が容易

**短所**:
- 用途が限定的（HTTP通信のキャッシュ）
- アプリケーションデータには不向き
- Service Workerの理解が必要

**ユースケース**:
- 静的アセットのキャッシュ
- オフライン対応
- APIレスポンスのキャッシュ
- ネットワーク最適化

---

### 6. Web SQL Database ⚠️ 廃止

#### 廃止理由
- SQLiteの実装に依存
- ブラウザ間で動作が異なる
- 標準化が困難
- セキュリティ懸念

**現状**: 一部のブラウザでは動作するが、新規使用は非推奨。IndexedDBへの移行が推奨されます。

---

## 詳細比較表

| 特徴 | Cookie | localStorage | sessionStorage | IndexedDB | Cache API |
|------|--------|--------------|----------------|-----------|-----------|
| **容量** | 4KB | 5-10MB | 5-10MB | 50MB-数GB | ディスク容量による |
| **永続性** | 期限設定可 | 永続 | タブ閉じるまで | 永続 | 永続 |
| **API型** | 同期 | 同期 | 同期 | 非同期 | 非同期 |
| **データ型** | 文字列 | 文字列 | 文字列 | オブジェクト、Blob | Request/Response |
| **インデックス** | ✗ | ✗ | ✗ | ✓ | URL-based |
| **トランザクション** | ✗ | ✗ | ✗ | ✓ | ✗ |
| **Worker対応** | ✗ | ✗ | ✗ | ✓ | ✓ |
| **サーバー送信** | 自動 | ✗ | ✗ | ✗ | ✗ |
| **複雑度** | 低 | 低 | 低 | 高 | 中 |
| **検索性能** | ✗ | O(n) | O(n) | O(log n) | O(1) |

## 性能比較

### 読み書き速度（10,000レコード）

```
localStorage:    書込: ~2000ms  読込: ~1500ms  ⚠️ UIブロック
sessionStorage:  書込: ~2000ms  読込: ~1500ms  ⚠️ UIブロック
IndexedDB:       書込: ~500ms   読込: ~300ms   ✅ 非同期
```

### メモリ使用量

```
localStorage:    低（文字列のみ）
IndexedDB:       中（構造化データ + インデックス）
Cache API:       高（完全なHTTPレスポンス）
```

### 検索性能（100,000レコードから検索）

```
localStorage:    O(n) ~500ms    （線形探索）
IndexedDB:       O(log n) ~5ms  （インデックス使用）
```

## 使い分けガイド

### フローチャート

```
データを保存したい
  │
  ├─ サーバーに送る必要がある？
  │   └─ YES → Cookie
  │
  ├─ 5MB以下の小さなデータ？
  │   ├─ タブ間で共有？
  │   │   ├─ YES → localStorage
  │   │   └─ NO → sessionStorage
  │   └─ 構造化データ or 大量データ？
  │       └─ YES → 次へ
  │
  ├─ HTTPリクエスト/レスポンスをキャッシュ？
  │   └─ YES → Cache API
  │
  └─ 複雑なデータ or 大容量 or 高速検索必要？
      └─ YES → IndexedDB ⭐
```

### 具体的な判断基準

#### localStorage を選ぶとき
- データサイズ < 5MB
- 単純なKey-Value型で十分
- タブ間でデータ共有したい
- APIのシンプルさを優先

**例**: テーマ設定、言語設定、UIの状態

#### IndexedDB を選ぶとき ⭐
- データサイズ > 5MB
- 構造化された複雑なデータ
- 高速な検索が必要
- Web Workerで処理したい
- オフライン機能が必要
- トランザクションが必要

**例**:
- チャットアプリのメッセージ履歴
- オフラインで編集可能なドキュメント
- 大量の商品カタログ
- 画像や動画のローカルキャッシュ

#### Cache API を選ぶとき
- 静的アセットのキャッシュ
- APIレスポンスのキャッシュ
- オフライン対応（PWA）
- ネットワーク最適化

**例**:
- アプリケーションシェル
- 画像・CSS・JSファイル
- APIレスポンスのキャッシュ

## 実践的な組み合わせパターン

### パターン1: トリプルストレージ戦略

```javascript
// 1. 小さな設定: localStorage
localStorage.setItem('theme', 'dark');

// 2. 大量データ: IndexedDB
await saveToIndexedDB('messages', messagesArray);

// 3. 静的アセット: Cache API
await caches.open('v1').then(cache => cache.addAll(['/app.js']));
```

### パターン2: IndexedDB + Web Worker（本カリキュラムの核心）

```javascript
// メインスレッド: UIの更新に集中
const worker = new Worker('db-worker.js');

worker.postMessage({ type: 'SAVE_DATA', data: hugeDataset });

worker.onmessage = (e) => {
  if (e.data.type === 'SAVE_COMPLETE') {
    updateUI(); // UIをブロックせずに更新
  }
};

// db-worker.js: データベース操作を実行
self.onmessage = async (e) => {
  if (e.data.type === 'SAVE_DATA') {
    await saveToIndexedDB(e.data.data);
    self.postMessage({ type: 'SAVE_COMPLETE' });
  }
};
```

## まとめ

| 技術 | 一言で言うと | 推奨度 |
|------|------------|--------|
| Cookie | サーバー連携用の小容量ストレージ | ★★☆☆☆ |
| localStorage | シンプルな永続Key-Value | ★★★☆☆ |
| sessionStorage | タブ限定の一時Key-Value | ★★☆☆☆ |
| **IndexedDB** | **高性能な構造化データベース** | **★★★★★** |
| Cache API | HTTP専用キャッシュ | ★★★★☆ |

**次章では、Web Workerの各種類と特徴を詳しく学びます。**

---

[← 第1章へ](../01-theory/README.md) | [第3章へ →](../03-worker-comparison/README.md)
