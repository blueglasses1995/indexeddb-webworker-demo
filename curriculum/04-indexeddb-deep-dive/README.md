# 第4章: IndexedDB 深掘り

## 📋 目次

1. [IndexedDBの設計思想](#indexeddbの設計思想)
2. [アーキテクチャと内部構造](#アーキテクチャと内部構造)
3. [基本概念](#基本概念)
4. [詳細API解説](#詳細api解説)
5. [実践的なパターン](#実践的なパターン)
6. [パフォーマンス最適化](#パフォーマンス最適化)

## IndexedDBの設計思想

### なぜIndexedDBが作られたか？

#### 既存技術の限界

```javascript
// localStorage の限界
localStorage.setItem('data', JSON.stringify(hugeArray)); // 同期的、遅い
const data = JSON.parse(localStorage.getItem('data')); // パースも遅い
// → 5MBで限界、UIがブロックされる
```

#### IndexedDBが解決すること

1. **大容量**: 数百MB〜数GB
2. **非同期**: UIをブロックしない
3. **構造化データ**: オブジェクトをそのまま保存
4. **高速検索**: インデックスによるO(log n)検索
5. **トランザクション**: データ整合性の保証
6. **マルチスレッド**: Web Workerからアクセス可能

### NoSQLとしてのIndexedDB

```
SQL Database              IndexedDB
  ├─ Table          →       Object Store
  ├─ Row            →       Object (JavaScript Object)
  ├─ Column         →       Property
  ├─ Primary Key    →       Key / Key Path
  └─ Index          →       Index
```

**重要な違い**:
- SQLクエリ言語はない
- JOIN操作はない
- スキーマは柔軟（NoSQL的）

## アーキテクチャと内部構造

### 階層構造

```
IndexedDB API
  │
  ├─ Database (MyApp v1)
  │   │
  │   ├─ Object Store: users
  │   │   ├─ Index: email
  │   │   ├─ Index: age
  │   │   └─ Objects: { id: 1, name: "John", ... }
  │   │
  │   ├─ Object Store: posts
  │   │   ├─ Index: authorId
  │   │   └─ Objects: { id: 1, title: "...", ... }
  │   │
  │   └─ Transaction
  │       └─ 複数のObject Storeへの操作をグループ化
```

### トランザクションモデル

```
Transaction
  │
  ├─ readonly      : 読み取り専用（複数同時実行可能）
  ├─ readwrite     : 読み書き可能（排他的）
  └─ versionchange : スキーマ変更時（DB更新時のみ）
```

**ACID特性**:
- **Atomicity（原子性）**: トランザクション内の操作は全て成功 or 全て失敗
- **Consistency（一貫性）**: データベースは常に一貫した状態
- **Isolation（分離性）**: 複数のトランザクションは互いに影響しない
- **Durability（永続性）**: コミット後はディスクに永続化

## 基本概念

### 1. Database

データベース全体を表します。

```javascript
// データベースを開く（なければ作成）
const request = indexedDB.open('MyDatabase', 1);
//                             ↑ 名前      ↑ バージョン
```

**重要**: バージョン番号は整数のみ（小数不可）

### 2. Object Store

データを格納する「テーブル」のような存在。

```javascript
// Object Store作成（onupgradeneededイベント内でのみ可能）
const store = db.createObjectStore('users', {
  keyPath: 'id',      // プロパティをキーとして使用
  autoIncrement: true // 自動インクリメント
});
```

**キーの種類**:

```javascript
// 1. Key Path: オブジェクトのプロパティをキーとする
{ keyPath: 'id' }
// 保存するオブジェクト: { id: 1, name: 'John' }

// 2. Key Generator: 自動生成
{ autoIncrement: true }
// キーは自動で1, 2, 3...と採番

// 3. 両方
{ keyPath: 'id', autoIncrement: true }

// 4. Out-of-line key: キーを別途指定
{} // オプションなし
// 保存時: store.add({ name: 'John' }, 'user-1');
```

### 3. Index

高速検索のためのインデックス。

```javascript
// インデックス作成
store.createIndex('email', 'email', { unique: true });
store.createIndex('age', 'age', { unique: false });
store.createIndex('name_age', ['name', 'age']); // 複合インデックス

// インデックスを使った検索
const index = store.index('email');
const request = index.get('john@example.com');
```

**パフォーマンス**:
```
インデックスなし: O(n) - 全件スキャン
インデックスあり: O(log n) - B-Tree検索
```

### 4. Transaction

複数の操作をまとめる単位。

```javascript
// トランザクション開始
const transaction = db.transaction(['users', 'posts'], 'readwrite');

// Object Storeを取得
const userStore = transaction.objectStore('users');
const postStore = transaction.objectStore('posts');

// 操作実行
userStore.add({ name: 'John' });
postStore.add({ title: 'Hello' });

// トランザクション完了を監視
transaction.oncomplete = () => {
  console.log('All operations successful!');
};

transaction.onerror = () => {
  console.error('Transaction failed!');
};
```

### 5. Cursor

大量データを効率的に走査する仕組み。

```javascript
const request = store.openCursor();

request.onsuccess = (event) => {
  const cursor = event.target.result;

  if (cursor) {
    console.log('Key:', cursor.key);
    console.log('Value:', cursor.value);

    cursor.continue(); // 次のレコードへ
  } else {
    console.log('No more entries!');
  }
};
```

## 詳細API解説

### データベースのオープン

```javascript
const request = indexedDB.open('MyDatabase', 1);

// 初回作成 or バージョンアップ時
request.onupgradeneeded = (event) => {
  const db = event.target.result;
  const oldVersion = event.oldVersion;
  const newVersion = event.newVersion;

  console.log(`Upgrading from v${oldVersion} to v${newVersion}`);

  // Object Store作成
  if (!db.objectStoreNames.contains('users')) {
    const store = db.createObjectStore('users', {
      keyPath: 'id',
      autoIncrement: true
    });

    // インデックス作成
    store.createIndex('email', 'email', { unique: true });
    store.createIndex('age', 'age');
  }
};

// 成功時
request.onsuccess = (event) => {
  const db = event.target.result;
  console.log('Database opened successfully');

  // DBを使った操作...
};

// エラー時
request.onerror = (event) => {
  console.error('Error opening database:', event.target.error);
};

// ブロック時（他のタブでDBが開かれている場合）
request.onblocked = () => {
  console.warn('Database upgrade blocked. Close other tabs.');
};
```

### CRUD操作

#### Create (追加)

```javascript
const transaction = db.transaction(['users'], 'readwrite');
const store = transaction.objectStore('users');

// 1つ追加
const request = store.add({
  name: 'John Doe',
  email: 'john@example.com',
  age: 30
});

request.onsuccess = () => {
  console.log('User added with key:', request.result);
};

request.onerror = () => {
  console.error('Error adding user:', request.error);
};
```

#### Read (読み取り)

```javascript
const transaction = db.transaction(['users'], 'readonly');
const store = transaction.objectStore('users');

// キーで取得
const request = store.get(1);

request.onsuccess = () => {
  console.log('User:', request.result);
};

// インデックスで取得
const index = store.index('email');
const request2 = index.get('john@example.com');

// 全件取得
const request3 = store.getAll();

request3.onsuccess = () => {
  console.log('All users:', request3.result);
};

// 範囲指定で取得
const range = IDBKeyRange.bound(20, 30); // age: 20-30
const index2 = store.index('age');
const request4 = index2.getAll(range);
```

#### Update (更新)

```javascript
const transaction = db.transaction(['users'], 'readwrite');
const store = transaction.objectStore('users');

// put: キーが存在すれば更新、なければ追加
const request = store.put({
  id: 1,
  name: 'John Doe Updated',
  email: 'john.new@example.com',
  age: 31
});

request.onsuccess = () => {
  console.log('User updated');
};
```

#### Delete (削除)

```javascript
const transaction = db.transaction(['users'], 'readwrite');
const store = transaction.objectStore('users');

// キーで削除
const request = store.delete(1);

request.onsuccess = () => {
  console.log('User deleted');
};

// 全削除
const request2 = store.clear();
```

### 高度なクエリ

#### IDBKeyRange

```javascript
// 範囲指定
const range1 = IDBKeyRange.bound(10, 20); // 10 <= x <= 20
const range2 = IDBKeyRange.bound(10, 20, true, false); // 10 < x <= 20
const range3 = IDBKeyRange.lowerBound(10); // x >= 10
const range4 = IDBKeyRange.upperBound(20); // x <= 20
const range5 = IDBKeyRange.only(15); // x === 15

// 使用例
const index = store.index('age');
const request = index.getAll(range1);
```

#### Cursor で詳細制御

```javascript
const request = store.openCursor(null, 'next'); // 'next', 'prev', 'nextunique', 'prevunique'

request.onsuccess = (event) => {
  const cursor = event.target.result;

  if (cursor) {
    console.log('Key:', cursor.key, 'Value:', cursor.value);

    // 条件に応じて処理
    if (cursor.value.age > 25) {
      // 更新
      cursor.update({ ...cursor.value, status: 'senior' });
    }

    // 削除
    if (cursor.value.inactive) {
      cursor.delete();
    }

    cursor.continue(); // 次へ
  }
};
```

#### フィルタリングとソート

```javascript
// 年齢が25-35のユーザーを名前でソート
const transaction = db.transaction(['users'], 'readonly');
const store = transaction.objectStore('users');
const index = store.index('age');
const range = IDBKeyRange.bound(25, 35);

const results = [];
const request = index.openCursor(range);

request.onsuccess = (event) => {
  const cursor = event.target.result;
  if (cursor) {
    results.push(cursor.value);
    cursor.continue();
  } else {
    // ソート（IndexedDBではソート機能がないためJSで処理）
    results.sort((a, b) => a.name.localeCompare(b.name));
    console.log('Sorted results:', results);
  }
};
```

### バージョン管理とマイグレーション

```javascript
const request = indexedDB.open('MyDatabase', 2); // v1 → v2

request.onupgradeneeded = (event) => {
  const db = event.target.result;
  const transaction = event.target.transaction;
  const oldVersion = event.oldVersion;

  // バージョン別マイグレーション
  if (oldVersion < 1) {
    // v0 → v1: 初回作成
    const store = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    store.createIndex('email', 'email', { unique: true });
  }

  if (oldVersion < 2) {
    // v1 → v2: 新しいインデックス追加
    const store = transaction.objectStore('users');
    store.createIndex('createdAt', 'createdAt');

    // 既存データの更新
    const cursorRequest = store.openCursor();
    cursorRequest.onsuccess = (e) => {
      const cursor = e.target.result;
      if (cursor) {
        const user = cursor.value;
        user.createdAt = user.createdAt || new Date().toISOString();
        cursor.update(user);
        cursor.continue();
      }
    };
  }
};
```

## 実践的なパターン

### パターン1: Promise ラッパー

イベントベースのAPIをPromise化して使いやすくする。

```javascript
function openDB(name, version, upgrade) {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(name, version);

    request.onupgradeneeded = (event) => {
      upgrade(event.target.result, event);
    };

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

function getData(db, storeName, key) {
  return new Promise((resolve, reject) => {
    const transaction = db.transaction([storeName], 'readonly');
    const store = transaction.objectStore(storeName);
    const request = store.get(key);

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

// 使用例
const db = await openDB('MyDatabase', 1, (db) => {
  db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
});

const user = await getData(db, 'users', 1);
console.log(user);
```

### パターン2: ライブラリの活用（idb）

```bash
npm install idb
```

```javascript
import { openDB } from 'idb';

// データベースを開く
const db = await openDB('MyDatabase', 1, {
  upgrade(db) {
    const store = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    store.createIndex('email', 'email', { unique: true });
  }
});

// CRUD操作がシンプルに
await db.add('users', { name: 'John', email: 'john@example.com' });
const user = await db.get('users', 1);
await db.put('users', { id: 1, name: 'John Updated' });
await db.delete('users', 1);

// トランザクション
const tx = db.transaction('users', 'readwrite');
await tx.store.add({ name: 'Alice' });
await tx.store.add({ name: 'Bob' });
await tx.done;
```

### パターン3: リポジトリパターン

```javascript
class UserRepository {
  constructor(db) {
    this.db = db;
    this.storeName = 'users';
  }

  async add(user) {
    const tx = this.db.transaction([this.storeName], 'readwrite');
    const store = tx.objectStore(this.storeName);
    const id = await new Promise((resolve, reject) => {
      const request = store.add(user);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
    await tx.complete;
    return id;
  }

  async getById(id) {
    const tx = this.db.transaction([this.storeName], 'readonly');
    const store = tx.objectStore(this.storeName);
    return new Promise((resolve, reject) => {
      const request = store.get(id);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async getByEmail(email) {
    const tx = this.db.transaction([this.storeName], 'readonly');
    const store = tx.objectStore(this.storeName);
    const index = store.index('email');
    return new Promise((resolve, reject) => {
      const request = index.get(email);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async getAll() {
    const tx = this.db.transaction([this.storeName], 'readonly');
    const store = tx.objectStore(this.storeName);
    return new Promise((resolve, reject) => {
      const request = store.getAll();
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async update(user) {
    const tx = this.db.transaction([this.storeName], 'readwrite');
    const store = tx.objectStore(this.storeName);
    await new Promise((resolve, reject) => {
      const request = store.put(user);
      request.onsuccess = () => resolve();
      request.onerror = () => reject(request.error);
    });
    await tx.complete;
  }

  async delete(id) {
    const tx = this.db.transaction([this.storeName], 'readwrite');
    const store = tx.objectStore(this.storeName);
    await new Promise((resolve, reject) => {
      const request = store.delete(id);
      request.onsuccess = () => resolve();
      request.onerror = () => reject(request.error);
    });
    await tx.complete;
  }
}

// 使用例
const db = await openDB('MyDatabase', 1);
const userRepo = new UserRepository(db);

const id = await userRepo.add({ name: 'John', email: 'john@example.com' });
const user = await userRepo.getById(id);
const users = await userRepo.getAll();
```

## パフォーマンス最適化

### 1. バッチ処理

```javascript
// ❌ 悪い例: 1件ずつトランザクション
for (let i = 0; i < 1000; i++) {
  const tx = db.transaction(['users'], 'readwrite');
  await tx.store.add({ name: `User ${i}` });
  await tx.done;
}
// 時間: ~5000ms

// ✅ 良い例: 1つのトランザクションでバッチ処理
const tx = db.transaction(['users'], 'readwrite');
for (let i = 0; i < 1000; i++) {
  tx.store.add({ name: `User ${i}` });
}
await tx.done;
// 時間: ~500ms (10倍速い！)
```

### 2. インデックスの適切な使用

```javascript
// ❌ 悪い例: インデックスなしで検索
const all = await db.getAll('users');
const user = all.find(u => u.email === 'john@example.com');
// O(n) - 全件取得してJSでフィルタ

// ✅ 良い例: インデックスを使用
const user = await db.getFromIndex('users', 'email', 'john@example.com');
// O(log n) - インデックスで直接取得
```

### 3. Cursor vs getAll()

```javascript
// 小さなデータセット (< 1000件)
const users = await db.getAll('users');
// → 高速、シンプル

// 大きなデータセット (> 10000件)
const users = [];
let cursor = await db.transaction('users').store.openCursor();
while (cursor) {
  users.push(cursor.value);
  cursor = await cursor.continue();
}
// → メモリ効率的
```

### 4. トランザクションの範囲を最小化

```javascript
// ❌ 悪い例: 長時間のトランザクション
const tx = db.transaction(['users'], 'readwrite');
const users = await processDataFromAPI(); // 時間がかかる
for (const user of users) {
  await tx.store.add(user);
}
await tx.done;

// ✅ 良い例: 事前に処理してから短時間でトランザクション
const users = await processDataFromAPI(); // トランザクション外
const tx = db.transaction(['users'], 'readwrite');
for (const user of users) {
  tx.store.add(user); // awaitしない
}
await tx.done;
```

## まとめ

### IndexedDBの強み
- 大容量データの保存
- 非同期APIでUIをブロックしない
- インデックスによる高速検索
- トランザクションによるデータ整合性
- **Web Workerからアクセス可能** ← 次章の主題！

### 注意点
- APIが複雑（ラッパーライブラリの使用推奨）
- SQLのような柔軟なクエリはできない
- ブラウザごとに容量制限が異なる

**次章では、Web WorkerとIndexedDBの連携パターンを詳しく学びます。**

---

[← 第3章へ](../03-worker-comparison/README.md) | [第5章へ →](../05-worker-indexeddb-integration/README.md)
