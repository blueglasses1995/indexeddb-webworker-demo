# 第7章: パフォーマンス最適化

## 📋 目次

1. [パフォーマンス計測](#パフォーマンス計測)
2. [ボトルネックの特定](#ボトルネックの特定)
3. [IndexedDB最適化テクニック](#indexeddb最適化テクニック)
4. [Web Worker最適化テクニック](#web-worker最適化テクニック)
5. [React最適化テクニック](#react最適化テクニック)
6. [プロダクション環境での注意点](#プロダクション環境での注意点)

## パフォーマンス計測

### 基本的な計測ツール

#### 1. Performance API

```typescript
// 処理時間の計測
const start = performance.now();
await someOperation();
const end = performance.now();
console.log(`Operation took ${(end - start).toFixed(2)}ms`);

// マーク & メジャー
performance.mark('start-process');
await processData();
performance.mark('end-process');
performance.measure('process-duration', 'start-process', 'end-process');

const measures = performance.getEntriesByName('process-duration');
console.log('Duration:', measures[0].duration);
```

#### 2. Chrome DevTools Performance

**使い方**:
1. DevToolsを開く（F12）
2. Performanceタブを選択
3. 録画ボタンをクリック
4. 操作を実行
5. 停止ボタンをクリック

**確認ポイント**:
- FPS（60を維持できているか）
- メインスレッドのブロッキング（赤い部分がないか）
- Long Tasks（50ms以上のタスク）
- メモリ使用量

#### 3. User Timing API

```typescript
class PerformanceMonitor {
  private metrics: Map<string, number[]> = new Map();

  measure(name: string, fn: () => Promise<any>) {
    return async (...args: any[]) => {
      const start = performance.now();
      const result = await fn(...args);
      const duration = performance.now() - start;

      if (!this.metrics.has(name)) {
        this.metrics.set(name, []);
      }
      this.metrics.get(name)!.push(duration);

      return result;
    };
  }

  getStats(name: string) {
    const durations = this.metrics.get(name) || [];
    if (durations.length === 0) return null;

    const avg = durations.reduce((a, b) => a + b, 0) / durations.length;
    const min = Math.min(...durations);
    const max = Math.max(...durations);

    return { avg, min, max, count: durations.length };
  }

  report() {
    console.table(
      Array.from(this.metrics.keys()).map(name => ({
        operation: name,
        ...this.getStats(name)
      }))
    );
  }
}

// 使用例
const monitor = new PerformanceMonitor();

const measuredSave = monitor.measure('save', async (data) => {
  await db.add('users', data);
});

await measuredSave({ name: 'John' });
monitor.report();
```

#### 4. FPS計測

```typescript
class FPSMonitor {
  private frames = 0;
  private lastTime = performance.now();
  private fps = 0;

  constructor(private callback: (fps: number) => void) {
    this.tick();
  }

  private tick = () => {
    const now = performance.now();
    this.frames++;

    if (now >= this.lastTime + 1000) {
      this.fps = Math.round((this.frames * 1000) / (now - this.lastTime));
      this.callback(this.fps);

      this.frames = 0;
      this.lastTime = now;
    }

    requestAnimationFrame(this.tick);
  };
}

// 使用例
const fpsMonitor = new FPSMonitor((fps) => {
  console.log(`FPS: ${fps}`);
  if (fps < 30) {
    console.warn('⚠️ Low FPS detected!');
  }
});
```

## ボトルネックの特定

### 一般的なボトルネック

#### 1. メインスレッドのブロッキング

```javascript
// ❌ 悪い例
function processData(data) {
  const result = [];
  for (let i = 0; i < 100000; i++) {
    result.push(expensiveCalculation(data[i]));
  }
  return result;
}

// ✅ 良い例: Workerで処理
const worker = new Worker('processor.js');
worker.postMessage(data);
worker.onmessage = (e) => {
  displayResults(e.data);
};
```

#### 2. 非効率なIndexedDBクエリ

```javascript
// ❌ 悪い例: 全件取得してJSでフィルタ
const allUsers = await db.getAll('users');
const filtered = allUsers.filter(u => u.age > 25);

// ✅ 良い例: インデックスを使用
const index = db.transaction('users').store.index('age');
const range = IDBKeyRange.lowerBound(25);
const filtered = await index.getAll(range);
```

#### 3. 過度なDOM更新

```javascript
// ❌ 悪い例
users.forEach(user => {
  const div = document.createElement('div');
  div.textContent = user.name;
  container.appendChild(div); // 毎回レイアウト再計算
});

// ✅ 良い例: DocumentFragment使用
const fragment = document.createDocumentFragment();
users.forEach(user => {
  const div = document.createElement('div');
  div.textContent = user.name;
  fragment.appendChild(div);
});
container.appendChild(fragment); // 1回だけレイアウト再計算
```

### ボトルネック特定チェックリスト

- [ ] メインスレッドで50ms以上かかる処理はないか？
- [ ] IndexedDBで全件取得（getAll）を多用していないか？
- [ ] 1つのトランザクションで複数の操作をまとめているか？
- [ ] 不要なDOM更新をしていないか？
- [ ] メモリリークはないか？

## IndexedDB最適化テクニック

### 1. バッチ処理

```typescript
// ❌ 悪い例: 1件ずつ保存
async function saveUsers(users: User[]) {
  for (const user of users) {
    const tx = db.transaction('users', 'readwrite');
    await tx.store.add(user);
    await tx.done;
  }
}
// 時間: ~5000ms (1000件)

// ✅ 良い例: バッチで保存
async function saveUsersBatch(users: User[]) {
  const tx = db.transaction('users', 'readwrite');
  for (const user of users) {
    tx.store.add(user); // awaitしない
  }
  await tx.done;
}
// 時間: ~500ms (1000件) - 10倍速い！
```

### 2. インデックス戦略

```typescript
// Object Store作成時
const store = db.createObjectStore('products', { keyPath: 'id' });

// よく検索するプロパティにインデックス作成
store.createIndex('category', 'category'); // カテゴリ検索用
store.createIndex('price', 'price'); // 価格検索用
store.createIndex('createdAt', 'createdAt'); // 日付ソート用

// 複合インデックス（複数条件での検索）
store.createIndex('category_price', ['category', 'price']);

// 使用例
const index = store.index('category_price');
const range = IDBKeyRange.bound(['electronics', 100], ['electronics', 500]);
const products = await index.getAll(range);
// category='electronics' AND price BETWEEN 100 AND 500
```

### 3. Cursor の効率的な使用

```typescript
// ❌ 悪い例: getAll()で全件取得
const allUsers = await db.getAll('users'); // 100万件 → メモリ不足
processUsers(allUsers);

// ✅ 良い例: Cursorでストリーミング処理
async function processUsersStreaming() {
  const tx = db.transaction('users', 'readonly');
  const cursor = await tx.store.openCursor();

  while (cursor) {
    await processUser(cursor.value);
    cursor = await cursor.continue();
  }
}

// ✅ さらに良い例: Cursorでバッチ処理
async function processUsersBatch(batchSize = 1000) {
  const tx = db.transaction('users', 'readonly');
  let cursor = await tx.store.openCursor();
  let batch = [];

  while (cursor) {
    batch.push(cursor.value);

    if (batch.length >= batchSize) {
      await processBatch(batch);
      batch = [];
    }

    cursor = await cursor.continue();
  }

  if (batch.length > 0) {
    await processBatch(batch);
  }
}
```

### 4. トランザクションの最適化

```typescript
// ❌ 悪い例: readonly/readwriteの混在
const tx1 = db.transaction('users', 'readwrite'); // 排他ロック
const user = await tx1.store.get(1); // 読み取りだけなのに

// ✅ 良い例: readonlyを使用
const tx1 = db.transaction('users', 'readonly'); // 並列実行可能
const user = await tx1.store.get(1);

// 複数ストアへのアクセス
const tx2 = db.transaction(['users', 'posts'], 'readwrite');
const userStore = tx2.objectStore('users');
const postStore = tx2.objectStore('posts');

await userStore.add(user);
await postStore.add(post);
await tx2.done; // 一度にコミット
```

## Web Worker最適化テクニック

### 1. Transferable Objects の活用

```typescript
// ❌ 悪い例: データコピー
const imageData = new Uint8Array(1024 * 1024 * 10); // 10MB
worker.postMessage({ type: 'PROCESS', data: imageData });
// → 10MBがコピーされる（遅い）

// ✅ 良い例: 所有権転送
const imageData = new Uint8Array(1024 * 1024 * 10);
worker.postMessage(
  { type: 'PROCESS', data: imageData },
  [imageData.buffer] // Transferable
);
// → 所有権が移動（高速）
```

### 2. Worker Pool パターン

```typescript
class WorkerPool {
  private workers: Worker[] = [];
  private queue: Array<{ data: any; resolve: Function }> = [];

  constructor(workerScript: string, poolSize: number = navigator.hardwareConcurrency || 4) {
    for (let i = 0; i < poolSize; i++) {
      const worker = new Worker(workerScript);
      worker.onmessage = (e) => {
        this.onWorkerComplete(worker, e.data);
      };
      this.workers.push(worker);
    }
  }

  async execute(data: any): Promise<any> {
    return new Promise((resolve) => {
      const availableWorker = this.workers.find(w => !(w as any).busy);

      if (availableWorker) {
        this.runTask(availableWorker, data, resolve);
      } else {
        this.queue.push({ data, resolve });
      }
    });
  }

  private runTask(worker: Worker, data: any, resolve: Function) {
    (worker as any).busy = true;
    (worker as any).resolve = resolve;
    worker.postMessage(data);
  }

  private onWorkerComplete(worker: Worker, result: any) {
    const resolve = (worker as any).resolve;
    resolve(result);

    (worker as any).busy = false;

    if (this.queue.length > 0) {
      const { data, resolve } = this.queue.shift()!;
      this.runTask(worker, data, resolve);
    }
  }
}

// 使用例
const pool = new WorkerPool('processor.js', 4);

const tasks = Array.from({ length: 100 }, (_, i) => ({ id: i }));
const results = await Promise.all(
  tasks.map(task => pool.execute(task))
);
```

### 3. SharedArrayBuffer の活用（高度）

```typescript
// メインスレッド
const sharedBuffer = new SharedArrayBuffer(1024);
const sharedArray = new Int32Array(sharedBuffer);

worker.postMessage({ buffer: sharedBuffer });

// 共有メモリに書き込み
sharedArray[0] = 42;

// Worker側
self.onmessage = (e) => {
  const sharedArray = new Int32Array(e.data.buffer);

  // メインスレッドが書き込んだ値を読める
  console.log(sharedArray[0]); // 42

  // Workerから書き込み
  sharedArray[1] = 100;
};
```

## React最適化テクニック

### 1. メモ化

```typescript
// ❌ 悪い例: 毎回再レンダリング
function TaskList({ tasks }) {
  return (
    <div>
      {tasks.map(task => (
        <TaskItem key={task.id} task={task} />
      ))}
    </div>
  );
}

// ✅ 良い例: React.memo でメモ化
const TaskItem = React.memo(({ task }) => {
  return <div>{task.title}</div>;
}, (prevProps, nextProps) => {
  // trueを返すと再レンダリングをスキップ
  return prevProps.task.id === nextProps.task.id &&
         prevProps.task.title === nextProps.task.title;
});
```

### 2. useMemo と useCallback

```typescript
function TaskManager({ tasks }) {
  // ❌ 悪い例: 毎回フィルタリング
  const filteredTasks = tasks.filter(t => t.status === 'pending');

  // ✅ 良い例: useMemoでキャッシュ
  const filteredTasks = useMemo(() => {
    return tasks.filter(t => t.status === 'pending');
  }, [tasks]);

  // ❌ 悪い例: 毎回関数を生成
  const handleClick = () => console.log('clicked');

  // ✅ 良い例: useCallbackでキャッシュ
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);

  return <TaskList tasks={filteredTasks} onClick={handleClick} />;
}
```

### 3. 仮想スクロール

```typescript
import { FixedSizeList } from 'react-window';

function LargeList({ items }) {
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {({ index, style }) => (
        <div style={style}>
          {items[index].name}
        </div>
      )}
    </FixedSizeList>
  );
}
```

### 4. Suspense とデータフェッチの分離

```typescript
// Worker からのデータ取得を Suspense 対応に
function wrapPromise<T>(promise: Promise<T>) {
  let status = 'pending';
  let result: T;
  let error: any;

  const suspender = promise.then(
    (r) => {
      status = 'success';
      result = r;
    },
    (e) => {
      status = 'error';
      error = e;
    }
  );

  return {
    read() {
      if (status === 'pending') throw suspender;
      if (status === 'error') throw error;
      return result;
    }
  };
}

// 使用例
function TaskList() {
  const tasks = tasksResource.read(); // Suspense対応

  return (
    <ul>
      {tasks.map(task => <li key={task.id}>{task.title}</li>)}
    </ul>
  );
}

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <TaskList />
    </Suspense>
  );
}
```

## プロダクション環境での注意点

### 1. クォータ管理

```typescript
// ストレージの使用状況を確認
async function checkStorageQuota() {
  if ('storage' in navigator && 'estimate' in navigator.storage) {
    const estimate = await navigator.storage.estimate();
    const usage = estimate.usage!;
    const quota = estimate.quota!;
    const percentUsed = (usage / quota) * 100;

    console.log(`Storage: ${(usage / 1024 / 1024).toFixed(2)}MB / ${(quota / 1024 / 1024).toFixed(2)}MB`);
    console.log(`Used: ${percentUsed.toFixed(2)}%`);

    if (percentUsed > 80) {
      console.warn('⚠️ Storage is almost full!');
    }
  }
}

// 永続化ストレージをリクエスト
async function requestPersistentStorage() {
  if ('storage' in navigator && 'persist' in navigator.storage) {
    const isPersisted = await navigator.storage.persist();
    console.log(`Persistent storage: ${isPersisted ? 'granted' : 'denied'}`);
  }
}
```

### 2. エラーハンドリング

```typescript
class DBManager {
  private db: IDBPDatabase | null = null;

  async init() {
    try {
      this.db = await openDB('MyDB', 1, {
        upgrade(db) {
          // スキーマ作成
        },
        blocked() {
          console.warn('DB upgrade blocked. Close other tabs.');
        },
        blocking() {
          console.warn('This tab is blocking a DB upgrade.');
          // 自動的に閉じるか、ユーザーに通知
          this.db?.close();
        }
      });
    } catch (error) {
      if (error.name === 'QuotaExceededError') {
        console.error('Storage quota exceeded!');
        // 古いデータを削除
        await this.cleanup();
      } else {
        console.error('Failed to open database:', error);
      }
    }
  }

  async cleanup() {
    // 古いデータを削除
    const tx = this.db!.transaction('tasks', 'readwrite');
    const index = tx.store.index('createdAt');
    const oldDate = Date.now() - 30 * 24 * 60 * 60 * 1000; // 30日前

    let cursor = await index.openCursor(IDBKeyRange.upperBound(oldDate));
    while (cursor) {
      await cursor.delete();
      cursor = await cursor.continue();
    }
  }
}
```

### 3. バージョニング戦略

```typescript
const DB_VERSION_KEY = 'db_version';

async function migrateDatabase() {
  const currentVersion = localStorage.getItem(DB_VERSION_KEY);
  const targetVersion = '3';

  if (currentVersion === targetVersion) return;

  const db = await openDB('MyDB', parseInt(targetVersion), {
    upgrade(db, oldVersion, newVersion) {
      console.log(`Migrating from v${oldVersion} to v${newVersion}`);

      // v1 → v2
      if (oldVersion < 2) {
        const store = db.createObjectStore('users', { keyPath: 'id' });
        store.createIndex('email', 'email', { unique: true });
      }

      // v2 → v3
      if (oldVersion < 3) {
        const tx = (db as any).transaction;
        const store = tx.objectStore('users');
        store.createIndex('createdAt', 'createdAt');
      }
    }
  });

  localStorage.setItem(DB_VERSION_KEY, targetVersion);
}
```

### 4. モニタリング

```typescript
class PerformanceMonitor {
  private metrics: any[] = [];

  logOperation(operation: string, duration: number, metadata?: any) {
    const metric = {
      operation,
      duration,
      timestamp: Date.now(),
      ...metadata
    };

    this.metrics.push(metric);

    // 遅い操作を警告
    if (duration > 100) {
      console.warn(`⚠️ Slow operation: ${operation} took ${duration.toFixed(2)}ms`);
    }

    // 定期的にサーバーに送信
    if (this.metrics.length >= 100) {
      this.flush();
    }
  }

  async flush() {
    if (this.metrics.length === 0) return;

    try {
      await fetch('/api/metrics', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(this.metrics)
      });

      this.metrics = [];
    } catch (error) {
      console.error('Failed to send metrics:', error);
    }
  }
}
```

## パフォーマンスチェックリスト

### 開発時

- [ ] 50ms以上かかる処理をWorkerに移動
- [ ] IndexedDBのインデックスを適切に設定
- [ ] バッチ処理を使用
- [ ] 仮想スクロールを実装（1000件以上のリスト）
- [ ] React.memo, useMemo, useCallback を適切に使用

### デプロイ前

- [ ] Production buildを作成
- [ ] Bundle sizeを確認（<500KB推奨）
- [ ] Lighthouse スコア確認（Performance > 90）
- [ ] 低スペック端末でテスト
- [ ] ネットワーク遅延シミュレーション

### プロダクション

- [ ] ストレージクォータ監視
- [ ] エラー監視（Sentry等）
- [ ] パフォーマンス監視（Analytics）
- [ ] ユーザーフィードバック収集

## まとめ

### 重要な最適化ポイント

1. **メインスレッドを守る**
   - 重い処理は必ずWorkerへ
   - 60FPS維持を目標に

2. **IndexedDBを賢く使う**
   - インデックスを適切に設定
   - バッチ処理を活用
   - トランザクションを最小化

3. **Reactを最適化**
   - メモ化を活用
   - 仮想スクロールで大量データ表示
   - 不要な再レンダリングを防ぐ

4. **計測と改善のサイクル**
   - 常にパフォーマンスを計測
   - ボトルネックを特定
   - 改善して再計測

---

[← 第6章へ](../06-hands-on/README.md) | [トップページへ →](../../README.md)
