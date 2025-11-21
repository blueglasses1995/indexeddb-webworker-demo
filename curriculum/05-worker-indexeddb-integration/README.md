# 第5章: Web Worker × IndexedDB 連携

## 📋 目次

1. [核心的な質問への回答](#核心的な質問への回答)
2. [IndexedDBのマルチスレッド特性](#indexeddbのマルチスレッド特性)
3. [連携パターンの設計](#連携パターンの設計)
4. [実装パターン](#実装パターン)
5. [データ共有の戦略](#データ共有の戦略)
6. [パフォーマンス最適化](#パフォーマンス最適化)
7. [実践的な設計パターン](#実践的な設計パターン)

## 核心的な質問への回答

### ❓ メインスレッドとWeb Worker間でIndexedDB経由でデータの受け渡しができるのか？

**回答: YES! しかも、これが推奨パターンです。** ✅

#### 3つのデータ共有方法

```
方法1: postMessage でデータを直接転送
  Main Thread ─[postMessage]→ Worker
  ↓ データコピー（遅い）
  ↓ 大きなデータだと性能低下

方法2: Transferable Objects で所有権転送
  Main Thread ─[transfer]→ Worker
  ↓ 高速だが元のスレッドでは使えない
  ↓ 双方向通信が複雑

方法3: IndexedDB を共有ストレージとして使用 ⭐推奨
  Main Thread ──┐
                ├→ IndexedDB (共有)
  Worker ───────┘
  ↓ データは共有、コピー不要
  ↓ 双方向通信が簡単
  ✅ これが最も効率的！
```

### 重要な特性

1. **同じIndexedDBに両方からアクセス可能**
   - メインスレッドとWorkerは同じデータベースを開ける
   - 同じオリジンであれば同じデータにアクセス

2. **トランザクション分離により安全**
   - 複数スレッドから同時アクセスしても大丈夫
   - ACIDトランザクションで整合性保証

3. **イベント通知は不要**
   - 片方が書き込んだデータを、もう片方がすぐ読める
   - ただし、リアルタイム通知が必要ならpostMessageと併用

## IndexedDBのマルチスレッド特性

### 内部アーキテクチャ

```
┌─────────────────────────────────────────┐
│         Browser Process                 │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │   IndexedDB Backend              │  │
│  │   (SQLite / LevelDB)             │  │
│  └──────────────────────────────────┘  │
│              ↑           ↑              │
└──────────────┼───────────┼──────────────┘
               │           │
       ┌───────┘           └───────┐
       │                           │
┌──────┴──────┐           ┌────────┴──────┐
│ Main Thread │           │  Web Worker   │
│             │           │               │
│ IndexedDB   │           │  IndexedDB    │
│ API         │           │  API          │
└─────────────┘           └───────────────┘
```

**重要**: IndexedDBの実体は1つ。両スレッドは同じデータベースにアクセスしている。

### トランザクション分離レベル

```javascript
// メインスレッド
const tx1 = db.transaction(['users'], 'readwrite');
tx1.objectStore('users').add({ id: 1, name: 'Alice' });

// 同時に Worker で
const tx2 = db.transaction(['users'], 'readwrite');
tx2.objectStore('users').add({ id: 2, name: 'Bob' });

// → 両方とも成功！
// IndexedDBが内部で適切にシリアライズ
```

#### トランザクションの競合処理

```
Timeline:

Main Thread:  [TX1-Start]────[TX1-Commit]
                    │            │
Worker:             └[TX2-Wait]──[TX2-Start]────[TX2-Commit]
                         ↑
                    TX1終了まで待機
```

**重要な特性**:
- `readwrite`トランザクションは排他的（1つずつ実行）
- `readonly`トランザクションは並行実行可能
- 自動的にデッドロックを防ぐ

### 実験: 同時アクセスの挙動

**main.js**
```javascript
const db = await openDB('TestDB', 1);

// メインスレッドで書き込み
await db.add('users', { id: 1, name: 'Alice' });

// Workerで読み込み
worker.postMessage({ type: 'READ', id: 1 });

worker.onmessage = (e) => {
  console.log('Worker got:', e.data);
  // → { id: 1, name: 'Alice' } ✅ 読める！
};
```

**worker.js**
```javascript
self.onmessage = async (e) => {
  if (e.data.type === 'READ') {
    const db = await openDB('TestDB', 1);
    const user = await db.get('users', e.data.id);
    self.postMessage(user);
  }
};
```

## 連携パターンの設計

### パターン1: Worker が書き込み、Main が読み取り

**ユースケース**: 重いデータ処理をWorkerで実行し、結果をUIに表示

```
User Action (Main)
  │
  ├→ Worker に処理依頼 (postMessage)
  │
  Worker: 重い処理実行
  │
  ├→ IndexedDB に結果を保存
  │
  ├→ Main に完了通知 (postMessage)
  │
Main: IndexedDB から読み取り
  │
  └→ UI更新
```

**実装例**:

```javascript
// main.js
const worker = new Worker('processor.js');

async function processLargeDataset(data) {
  // 1. Workerに処理依頼
  worker.postMessage({ type: 'PROCESS', data });

  // 2. 完了を待つ
  await new Promise(resolve => {
    worker.onmessage = (e) => {
      if (e.data.type === 'COMPLETE') resolve();
    };
  });

  // 3. IndexedDBから結果を読み取り
  const db = await openDB('MyDB', 1);
  const result = await db.get('results', 'latest');

  // 4. UI更新
  displayResults(result);
}
```

```javascript
// processor.js
import { openDB } from 'idb';

self.onmessage = async (e) => {
  if (e.data.type === 'PROCESS') {
    // 1. 重い処理実行（メインスレッドをブロックしない）
    const processed = await heavyProcessing(e.data.data);

    // 2. IndexedDBに保存
    const db = await openDB('MyDB', 1);
    await db.put('results', processed, 'latest');

    // 3. 完了通知
    self.postMessage({ type: 'COMPLETE' });
  }
};

async function heavyProcessing(data) {
  // 複雑な処理...
  return processedData;
}
```

### パターン2: Main が書き込み、Worker が読み取り

**ユースケース**: ユーザー入力を即座にUIに反映し、バックグラウンドで処理

```
User Input (Main)
  │
  ├→ IndexedDB に保存
  │
  ├→ UI即座に更新
  │
  ├→ Worker に通知 (postMessage)
  │
  Worker: バックグラウンド処理
  │
  └→ IndexedDB から読み取り & 追加処理
```

**実装例**:

```javascript
// main.js
const worker = new Worker('background.js');

async function handleUserInput(input) {
  const db = await openDB('MyDB', 1);

  // 1. IndexedDBに保存
  const id = await db.add('tasks', {
    text: input,
    status: 'pending',
    createdAt: Date.now()
  });

  // 2. UI即座に更新
  addTaskToUI({ id, text: input, status: 'pending' });

  // 3. Workerに通知
  worker.postMessage({ type: 'PROCESS_TASK', id });
}
```

```javascript
// background.js
self.onmessage = async (e) => {
  if (e.data.type === 'PROCESS_TASK') {
    const db = await openDB('MyDB', 1);

    // 1. IndexedDBから読み取り
    const task = await db.get('tasks', e.data.id);

    // 2. バックグラウンド処理
    await processTask(task);

    // 3. 状態更新
    await db.put('tasks', {
      ...task,
      status: 'completed',
      completedAt: Date.now()
    });

    // 4. 完了通知
    self.postMessage({ type: 'TASK_COMPLETE', id: e.data.id });
  }
};
```

### パターン3: 双方向リアルタイム同期

**ユースケース**: 複雑な状態管理、オフライン対応アプリ

```
Main Thread          IndexedDB          Worker
    │                    │                  │
    ├─[write]──────────→ │                  │
    │                    │ ←────[read]──────┤
    │                    │                  │
    │                    │ ←────[write]─────┤
    │←─[notification]────┼──────────────────┤
    │                    │                  │
    ├─[read]───────────→ │                  │
```

**実装例**:

```javascript
// main.js
class DataSync {
  constructor() {
    this.worker = new Worker('sync-worker.js');
    this.listeners = new Set();

    this.worker.onmessage = (e) => {
      if (e.data.type === 'DATA_CHANGED') {
        this.notifyListeners(e.data.storeName, e.data.key);
      }
    };
  }

  async write(storeName, data) {
    const db = await openDB('SyncDB', 1);
    const key = await db.put(storeName, data);

    // Workerに通知
    this.worker.postMessage({
      type: 'DATA_CHANGED',
      storeName,
      key
    });

    return key;
  }

  async read(storeName, key) {
    const db = await openDB('SyncDB', 1);
    return await db.get(storeName, key);
  }

  onChange(callback) {
    this.listeners.add(callback);
  }

  notifyListeners(storeName, key) {
    this.listeners.forEach(cb => cb({ storeName, key }));
  }
}

// 使用例
const sync = new DataSync();

sync.onChange(async ({ storeName, key }) => {
  const data = await sync.read(storeName, key);
  updateUI(data);
});

await sync.write('users', { id: 1, name: 'Alice' });
```

```javascript
// sync-worker.js
self.onmessage = async (e) => {
  if (e.data.type === 'DATA_CHANGED') {
    const db = await openDB('SyncDB', 1);
    const data = await db.get(e.data.storeName, e.data.key);

    // バックグラウンド処理（例: サーバーと同期）
    await syncToServer(data);

    // 処理完了を通知
    self.postMessage({
      type: 'SYNC_COMPLETE',
      storeName: e.data.storeName,
      key: e.data.key
    });
  }
};
```

## 実装パターン

### パターンA: シンプルな読み書き分離

```typescript
// types.ts
export interface Message {
  type: 'READ' | 'WRITE' | 'DELETE';
  storeName: string;
  data?: any;
  key?: any;
}

// db-worker.ts
import { openDB, IDBPDatabase } from 'idb';

let db: IDBPDatabase;

async function initDB() {
  if (!db) {
    db = await openDB('MyDB', 1, {
      upgrade(db) {
        db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
        db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
      }
    });
  }
  return db;
}

self.onmessage = async (e: MessageEvent<Message>) => {
  const { type, storeName, data, key } = e.data;
  const db = await initDB();

  switch (type) {
    case 'WRITE':
      const id = await db.put(storeName, data);
      self.postMessage({ type: 'WRITE_SUCCESS', id });
      break;

    case 'READ':
      const result = key ? await db.get(storeName, key) : await db.getAll(storeName);
      self.postMessage({ type: 'READ_SUCCESS', data: result });
      break;

    case 'DELETE':
      await db.delete(storeName, key);
      self.postMessage({ type: 'DELETE_SUCCESS' });
      break;
  }
};
```

### パターンB: Comlink を使った透過的な通信

Comlink は postMessage を抽象化し、Worker内の関数を直接呼べるようにします。

```bash
npm install comlink
```

```typescript
// db-service.ts (Worker側)
import { openDB } from 'idb';
import { expose } from 'comlink';

class DBService {
  private db: any;

  async init() {
    this.db = await openDB('MyDB', 1, {
      upgrade(db) {
        db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
      }
    });
  }

  async getUser(id: number) {
    return await this.db.get('users', id);
  }

  async getAllUsers() {
    return await this.db.getAll('users');
  }

  async addUser(user: any) {
    return await this.db.add('users', user);
  }

  async updateUser(user: any) {
    return await this.db.put('users', user);
  }

  async deleteUser(id: number) {
    return await this.db.delete('users', id);
  }
}

const dbService = new DBService();
dbService.init();

expose(dbService);
```

```typescript
// main.ts (メインスレッド側)
import { wrap } from 'comlink';

const worker = new Worker(new URL('./db-service.ts', import.meta.url));
const dbService = wrap<DBService>(worker);

// Workerの関数を直接呼べる！
async function example() {
  const users = await dbService.getAllUsers();
  console.log(users);

  const id = await dbService.addUser({ name: 'Alice', email: 'alice@example.com' });
  console.log('Added user:', id);

  const user = await dbService.getUser(id);
  console.log('Got user:', user);
}
```

**利点**:
- postMessageの煩雑さを隠蔽
- 型安全（TypeScript完全対応）
- コードが読みやすい

### パターンC: Worker Pool パターン

複数のWorkerを使って並列処理。

```typescript
// worker-pool.ts
import { wrap } from 'comlink';

export class WorkerPool {
  private workers: any[] = [];
  private currentIndex = 0;

  constructor(workerUrl: string, size: number = 4) {
    for (let i = 0; i < size; i++) {
      const worker = new Worker(workerUrl);
      this.workers.push(wrap(worker));
    }
  }

  getWorker() {
    const worker = this.workers[this.currentIndex];
    this.currentIndex = (this.currentIndex + 1) % this.workers.length;
    return worker;
  }

  async execute<T>(fn: (worker: any) => Promise<T>): Promise<T> {
    const worker = this.getWorker();
    return await fn(worker);
  }

  terminate() {
    this.workers.forEach(w => w[Symbol.dispose]());
  }
}

// 使用例
const pool = new WorkerPool('./db-worker.js', 4);

// 100件のデータを並列処理
const promises = [];
for (let i = 0; i < 100; i++) {
  promises.push(
    pool.execute(worker => worker.processData(data[i]))
  );
}

const results = await Promise.all(promises);
```

## データ共有の戦略

### 戦略1: IndexedDB を Single Source of Truth に

```
┌─────────────────────────────────────┐
│         IndexedDB                   │
│    (Single Source of Truth)         │
└──────────┬──────────────────────────┘
           │
    ┌──────┴──────┐
    │             │
┌───▼────┐   ┌────▼───┐
│ Main   │   │ Worker │
│ Thread │   │        │
│        │   │        │
│ (UI    │   │ (Heavy │
│ State) │   │ Logic) │
└────────┘   └────────┘
```

**原則**:
1. 全てのデータはIndexedDBに保存
2. メインスレッドはUIのみ管理（ローカル状態最小限）
3. Workerはロジック処理のみ
4. データが必要な時は常にIndexedDBから取得

**実装例**:

```typescript
// main.tsx (React)
function App() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    // IndexedDBから読み込み
    loadUsers();

    // Workerからの更新通知を監視
    worker.addEventListener('message', (e) => {
      if (e.data.type === 'DATA_UPDATED') {
        loadUsers(); // 再読み込み
      }
    });
  }, []);

  async function loadUsers() {
    const db = await openDB('MyDB', 1);
    const users = await db.getAll('users');
    setUsers(users); // UIに反映
  }

  async function addUser(user: User) {
    const db = await openDB('MyDB', 1);
    await db.add('users', user);
    loadUsers(); // 再読み込み

    // Workerに通知（バックグラウンド処理用）
    worker.postMessage({ type: 'USER_ADDED', user });
  }

  return <UserList users={users} onAdd={addUser} />;
}
```

### 戦略2: イベント駆動アーキテクチャ

```typescript
// event-bus.ts
export class EventBus {
  private worker: Worker;
  private listeners = new Map<string, Set<Function>>();

  constructor(worker: Worker) {
    this.worker = worker;

    worker.onmessage = (e) => {
      const { event, data } = e.data;
      this.emit(event, data);
    };
  }

  on(event: string, callback: Function) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);
  }

  off(event: string, callback: Function) {
    this.listeners.get(event)?.delete(callback);
  }

  emit(event: string, data: any) {
    this.listeners.get(event)?.forEach(cb => cb(data));
  }

  send(event: string, data: any) {
    this.worker.postMessage({ event, data });
  }
}

// 使用例
const bus = new EventBus(new Worker('./worker.js'));

bus.on('user:created', async (user) => {
  console.log('User created:', user);
  // IndexedDBから最新データを取得
  const db = await openDB('MyDB', 1);
  const users = await db.getAll('users');
  updateUI(users);
});

bus.send('user:create', { name: 'Alice' });
```

## パフォーマンス最適化

### 最適化1: バッチ処理

```javascript
// ❌ 悪い例: 1件ずつWorkerに送信
for (let i = 0; i < 1000; i++) {
  worker.postMessage({ type: 'SAVE', data: items[i] });
}

// ✅ 良い例: バッチでWorkerに送信
worker.postMessage({ type: 'SAVE_BATCH', data: items });

// worker.js
self.onmessage = async (e) => {
  if (e.data.type === 'SAVE_BATCH') {
    const db = await openDB('MyDB', 1);
    const tx = db.transaction('items', 'readwrite');

    // 1つのトランザクションで一括保存
    for (const item of e.data.data) {
      tx.store.add(item);
    }

    await tx.done;
    self.postMessage({ type: 'SAVE_COMPLETE', count: e.data.data.length });
  }
};
```

### 最適化2: Transferable Objects の活用

```javascript
// 大きなバイナリデータを扱う場合
const imageData = await fetch('/large-image.jpg').then(r => r.arrayBuffer());

// ❌ 悪い例: データをコピー
worker.postMessage({ type: 'PROCESS_IMAGE', data: imageData });
// → データがコピーされる（遅い）

// ✅ 良い例: 所有権を転送
worker.postMessage(
  { type: 'PROCESS_IMAGE', data: imageData },
  [imageData] // Transferable
);
// → 所有権が移動（高速）、ただしmainでは使えなくなる
```

### 最適化3: IndexedDB への書き込みを遅延

```typescript
// debounced-writer.ts
export class DebouncedWriter {
  private queue: any[] = [];
  private timer: any = null;
  private worker: Worker;

  constructor(worker: Worker, delay = 1000) {
    this.worker = worker;
  }

  add(data: any) {
    this.queue.push(data);

    clearTimeout(this.timer);
    this.timer = setTimeout(() => {
      this.flush();
    }, 1000);
  }

  flush() {
    if (this.queue.length === 0) return;

    this.worker.postMessage({
      type: 'SAVE_BATCH',
      data: this.queue
    });

    this.queue = [];
  }
}

// 使用例
const writer = new DebouncedWriter(worker);

// ユーザーが高速に入力しても、1秒ごとにまとめて保存
input.addEventListener('input', (e) => {
  writer.add({ text: e.target.value, timestamp: Date.now() });
});
```

## 実践的な設計パターン

### 完全な例: タスク管理アプリ

**アーキテクチャ**:
```
React UI (Main Thread)
    ↓ Commands
TaskManager
    ↓ Read/Write
IndexedDB ←→ TaskWorker (Background Processing)
```

**実装**:

```typescript
// task-worker.ts
import { openDB } from 'idb';
import { expose } from 'comlink';

class TaskWorker {
  private db: any;

  async init() {
    this.db = await openDB('TaskDB', 1, {
      upgrade(db) {
        const store = db.createObjectStore('tasks', {
          keyPath: 'id',
          autoIncrement: true
        });
        store.createIndex('status', 'status');
        store.createIndex('priority', 'priority');
      }
    });
  }

  async addTask(task: Omit<Task, 'id'>) {
    const id = await this.db.add('tasks', {
      ...task,
      createdAt: Date.now(),
      status: 'pending'
    });
    return id;
  }

  async getTasks(filter?: { status?: string }) {
    if (filter?.status) {
      return await this.db.getAllFromIndex('tasks', 'status', filter.status);
    }
    return await this.db.getAll('tasks');
  }

  async updateTask(id: number, updates: Partial<Task>) {
    const task = await this.db.get('tasks', id);
    await this.db.put('tasks', { ...task, ...updates });
  }

  async deleteTask(id: number) {
    await this.db.delete('tasks', id);
  }

  // バックグラウンド処理
  async processTask(id: number) {
    const task = await this.db.get('tasks', id);

    // 重い処理をシミュレート
    await new Promise(resolve => setTimeout(resolve, 2000));

    await this.updateTask(id, {
      status: 'completed',
      completedAt: Date.now()
    });

    return { success: true };
  }
}

const worker = new TaskWorker();
worker.init();

expose(worker);
```

```tsx
// TaskManager.tsx
import { wrap } from 'comlink';
import { useEffect, useState } from 'react';

const worker = new Worker(new URL('./task-worker.ts', import.meta.url));
const taskWorker = wrap<TaskWorker>(worker);

export function TaskManager() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    loadTasks();
  }, []);

  async function loadTasks() {
    setLoading(true);
    const tasks = await taskWorker.getTasks();
    setTasks(tasks);
    setLoading(false);
  }

  async function addTask(title: string) {
    const id = await taskWorker.addTask({ title, priority: 'normal' });
    await loadTasks(); // 再読み込み

    // バックグラウンドで処理開始
    taskWorker.processTask(id).then(() => {
      loadTasks(); // 完了後に再読み込み
    });
  }

  async function deleteTask(id: number) {
    await taskWorker.deleteTask(id);
    await loadTasks();
  }

  if (loading) return <div>Loading...</div>;

  return (
    <div>
      <TaskForm onSubmit={addTask} />
      <TaskList tasks={tasks} onDelete={deleteTask} />
    </div>
  );
}
```

## まとめ

### ✅ できること

1. **メインスレッドとWorkerで同じIndexedDBにアクセス**
   - データを共有ストレージとして使用
   - postMessageでのデータコピー不要

2. **トランザクション分離により安全な並行アクセス**
   - 自動的に競合解決
   - デッドロック防止

3. **効率的なアーキテクチャ**
   - UI処理（Main）とロジック（Worker）の完全分離
   - 大量データ処理でもUIが固まらない

### ⚠️ 注意点

1. **リアルタイム通知はない**
   - 片方が書き込んでも、もう片方に自動通知されない
   - 通知が必要なら postMessage を併用

2. **トランザクションは排他的**
   - readwriteトランザクションは1つずつ実行される
   - 大量の書き込みは適切にバッチ処理

3. **デバッグの複雑さ**
   - 2つのスレッドを同時にデバッグする必要がある
   - ログとエラーハンドリングを徹底

**次章では、これらの知識を使って実際にハンズオン演習を行います！**

---

[← 第4章へ](../04-indexeddb-deep-dive/README.md) | [第6章へ →](../06-hands-on/README.md)
