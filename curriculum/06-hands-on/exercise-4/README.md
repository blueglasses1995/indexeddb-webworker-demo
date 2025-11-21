# 演習4: 超高性能Reactアプリの実装

## 🎯 学習目標

この演習では、IndexedDBとWeb Workerを活用した、10万件のデータを扱える超高性能なReactアプリケーションを構築します。

### 習得スキル

- React + TypeScript + Viteのセットアップ
- カスタムフックでのIndexedDB管理
- Comlinkを使ったWorker通信の簡素化
- 仮想スクロールによる大量データの表示
- Web Workerでの重い処理のオフロード
- パフォーマンス計測とプロファイリング

## 📦 成果物

**タスク管理アプリ "TaskMaster Pro"**

特徴:
- ✅ 10万件のタスクをスムーズに表示
- ✅ 高速フィルタリング（Worker処理）
- ✅ 瞬時の検索（IndexedDBインデックス）
- ✅ 60FPS維持
- ✅ オフライン対応

## 🏗️ アーキテクチャ

```
┌─────────────────────────────────────────────┐
│              React UI Layer                 │
│  (App.tsx, TaskList.tsx, etc.)             │
└───────────────┬─────────────────────────────┘
                │
        ┌───────┴───────┐
        │               │
┌───────▼──────┐ ┌──────▼────────┐
│  useTaskDB   │ │  useTaskWorker│
│  (Hook)      │ │  (Hook)       │
└───────┬──────┘ └──────┬────────┘
        │               │
        │         ┌─────▼─────┐
        │         │  Comlink  │
        │         └─────┬─────┘
        │               │
┌───────▼───────────────▼─────┐
│        IndexedDB             │
│   (Single Source of Truth)   │
└──────────────────────────────┘
        ↑
        │
┌───────┴──────┐
│ Task Worker  │
│ (heavy ops)  │
└──────────────┘
```

## 📁 プロジェクト構造

```
exercise-4/
├── package.json
├── tsconfig.json
├── vite.config.ts
├── index.html
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── types.ts
    ├── db/
    │   ├── db.ts              # IndexedDB初期化
    │   └── seed.ts            # テストデータ生成
    ├── workers/
    │   └── task-worker.ts     # Web Worker
    ├── hooks/
    │   ├── useTaskDB.ts       # IndexedDB操作フック
    │   └── useTaskWorker.ts   # Worker通信フック
    ├── components/
    │   ├── TaskList.tsx       # タスク一覧（仮想スクロール）
    │   ├── TaskItem.tsx       # タスク項目
    │   ├── FilterBar.tsx      # フィルター
    │   └── Stats.tsx          # パフォーマンス統計
    └── utils/
        └── performance.ts     # パフォーマンス計測
```

## 🚀 セットアップ

### 1. プロジェクト作成

```bash
cd curriculum/06-hands-on/exercise-4
npm create vite@latest . -- --template react-ts
npm install
```

### 2. 依存関係追加

```bash
npm install idb comlink react-window
npm install -D @types/react-window
```

### 3. 開発サーバー起動

```bash
npm run dev
```

## 📝 実装ステップ

### Step 1: 型定義

**src/types.ts**
```typescript
export interface Task {
  id: number;
  title: string;
  description: string;
  priority: 'low' | 'medium' | 'high';
  status: 'pending' | 'in-progress' | 'completed';
  createdAt: number;
  updatedAt: number;
  tags: string[];
}

export interface TaskFilter {
  status?: Task['status'];
  priority?: Task['priority'];
  searchText?: string;
  tags?: string[];
}

export interface PerformanceMetrics {
  renderTime: number;
  filterTime: number;
  searchTime: number;
  fps: number;
}
```

### Step 2: IndexedDB初期化

**src/db/db.ts**
```typescript
import { openDB, DBSchema, IDBPDatabase } from 'idb';
import type { Task } from '../types';

interface TaskDB extends DBSchema {
  tasks: {
    key: number;
    value: Task;
    indexes: {
      'by-status': Task['status'];
      'by-priority': Task['priority'];
      'by-createdAt': number;
    };
  };
}

let dbInstance: IDBPDatabase<TaskDB> | null = null;

export async function getDB() {
  if (dbInstance) return dbInstance;

  dbInstance = await openDB<TaskDB>('TaskMasterDB', 1, {
    upgrade(db) {
      const store = db.createObjectStore('tasks', {
        keyPath: 'id',
        autoIncrement: true
      });

      store.createIndex('by-status', 'status');
      store.createIndex('by-priority', 'priority');
      store.createIndex('by-createdAt', 'createdAt');
    }
  });

  return dbInstance;
}

export async function seedDatabase(count: number = 100000) {
  const db = await getDB();
  const tx = db.transaction('tasks', 'readwrite');

  const priorities: Task['priority'][] = ['low', 'medium', 'high'];
  const statuses: Task['status'][] = ['pending', 'in-progress', 'completed'];
  const tags = ['work', 'personal', 'urgent', 'later', 'bug', 'feature'];

  console.time('Seed database');

  for (let i = 0; i < count; i++) {
    const task: Omit<Task, 'id'> = {
      title: `Task ${i + 1}`,
      description: `Description for task ${i + 1}`,
      priority: priorities[Math.floor(Math.random() * priorities.length)],
      status: statuses[Math.floor(Math.random() * statuses.length)],
      createdAt: Date.now() - Math.random() * 30 * 24 * 60 * 60 * 1000,
      updatedAt: Date.now(),
      tags: tags.slice(0, Math.floor(Math.random() * 3) + 1)
    };

    tx.store.add(task as Task);

    if (i % 10000 === 0) {
      console.log(`Seeded ${i} tasks...`);
    }
  }

  await tx.done;
  console.timeEnd('Seed database');
  console.log(`✅ Seeded ${count} tasks`);
}
```

### Step 3: Web Worker実装

**src/workers/task-worker.ts**
```typescript
import { openDB } from 'idb';
import { expose } from 'comlink';
import type { Task, TaskFilter } from '../types';

class TaskWorker {
  private db: any;

  async init() {
    this.db = await openDB('TaskMasterDB', 1);
  }

  async filterTasks(filter: TaskFilter): Promise<Task[]> {
    console.time('Worker: filterTasks');

    let tasks: Task[] = [];

    // インデックスを使った効率的な取得
    if (filter.status) {
      tasks = await this.db.getAllFromIndex('tasks', 'by-status', filter.status);
    } else if (filter.priority) {
      tasks = await this.db.getAllFromIndex('tasks', 'by-priority', filter.priority);
    } else {
      tasks = await this.db.getAll('tasks');
    }

    // テキスト検索フィルタ
    if (filter.searchText) {
      const searchLower = filter.searchText.toLowerCase();
      tasks = tasks.filter(task =>
        task.title.toLowerCase().includes(searchLower) ||
        task.description.toLowerCase().includes(searchLower)
      );
    }

    // タグフィルタ
    if (filter.tags && filter.tags.length > 0) {
      tasks = tasks.filter(task =>
        filter.tags!.some(tag => task.tags.includes(tag))
      );
    }

    console.timeEnd('Worker: filterTasks');
    return tasks;
  }

  async getTaskCount(): Promise<number> {
    return await this.db.count('tasks');
  }

  async deleteCompleted(): Promise<number> {
    const tasks = await this.db.getAllFromIndex('tasks', 'by-status', 'completed');
    const tx = this.db.transaction('tasks', 'readwrite');

    for (const task of tasks) {
      tx.store.delete(task.id);
    }

    await tx.done;
    return tasks.length;
  }

  async updateTask(id: number, updates: Partial<Task>): Promise<void> {
    const task = await this.db.get('tasks', id);
    await this.db.put('tasks', {
      ...task,
      ...updates,
      updatedAt: Date.now()
    });
  }

  async bulkUpdate(ids: number[], updates: Partial<Task>): Promise<void> {
    console.time('Worker: bulkUpdate');
    const tx = this.db.transaction('tasks', 'readwrite');

    for (const id of ids) {
      const task = await tx.store.get(id);
      await tx.store.put({
        ...task,
        ...updates,
        updatedAt: Date.now()
      });
    }

    await tx.done;
    console.timeEnd('Worker: bulkUpdate');
  }
}

const worker = new TaskWorker();
worker.init();

expose(worker);
```

### Step 4: カスタムフック

**src/hooks/useTaskDB.ts**
```typescript
import { useState, useEffect } from 'react';
import { getDB } from '../db/db';
import type { Task } from '../types';

export function useTaskDB() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [loading, setLoading] = useState(true);
  const [count, setCount] = useState(0);

  useEffect(() => {
    loadTasks();
  }, []);

  async function loadTasks() {
    setLoading(true);
    const db = await getDB();
    const allTasks = await db.getAll('tasks');
    setTasks(allTasks);
    setCount(allTasks.length);
    setLoading(false);
  }

  async function addTask(task: Omit<Task, 'id'>) {
    const db = await getDB();
    const id = await db.add('tasks', task as Task);
    await loadTasks();
    return id;
  }

  async function updateTask(id: number, updates: Partial<Task>) {
    const db = await getDB();
    const task = await db.get('tasks', id);
    await db.put('tasks', { ...task!, ...updates, updatedAt: Date.now() });
    await loadTasks();
  }

  async function deleteTask(id: number) {
    const db = await getDB();
    await db.delete('tasks', id);
    await loadTasks();
  }

  return {
    tasks,
    loading,
    count,
    addTask,
    updateTask,
    deleteTask,
    reload: loadTasks
  };
}
```

**src/hooks/useTaskWorker.ts**
```typescript
import { useEffect, useState, useRef } from 'react';
import { wrap, Remote } from 'comlink';
import type { Task, TaskFilter } from '../types';

export function useTaskWorker() {
  const workerRef = useRef<Remote<any>>();
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const worker = new Worker(
      new URL('../workers/task-worker.ts', import.meta.url),
      { type: 'module' }
    );
    workerRef.current = wrap(worker);

    return () => worker.terminate();
  }, []);

  async function filterTasks(filter: TaskFilter): Promise<Task[]> {
    if (!workerRef.current) return [];

    setLoading(true);
    const start = performance.now();

    const tasks = await workerRef.current.filterTasks(filter);

    const end = performance.now();
    console.log(`Filter took ${(end - start).toFixed(2)}ms`);

    setLoading(false);
    return tasks;
  }

  async function bulkUpdate(ids: number[], updates: Partial<Task>) {
    if (!workerRef.current) return;

    setLoading(true);
    await workerRef.current.bulkUpdate(ids, updates);
    setLoading(false);
  }

  async function deleteCompleted() {
    if (!workerRef.current) return 0;

    setLoading(true);
    const count = await workerRef.current.deleteCompleted();
    setLoading(false);
    return count;
  }

  return {
    filterTasks,
    bulkUpdate,
    deleteCompleted,
    loading
  };
}
```

### Step 5: 仮想スクロールコンポーネント

**src/components/TaskList.tsx**
```typescript
import { FixedSizeList as List } from 'react-window';
import type { Task } from '../types';
import { TaskItem } from './TaskItem';

interface TaskListProps {
  tasks: Task[];
  onUpdate: (id: number, updates: Partial<Task>) => void;
  onDelete: (id: number) => void;
}

export function TaskList({ tasks, onUpdate, onDelete }: TaskListProps) {
  return (
    <List
      height={600}
      itemCount={tasks.length}
      itemSize={80}
      width="100%"
    >
      {({ index, style }) => (
        <div style={style}>
          <TaskItem
            task={tasks[index]}
            onUpdate={onUpdate}
            onDelete={onDelete}
          />
        </div>
      )}
    </List>
  );
}
```

**src/components/TaskItem.tsx**
```typescript
import type { Task } from '../types';

interface TaskItemProps {
  task: Task;
  onUpdate: (id: number, updates: Partial<Task>) => void;
  onDelete: (id: number) => void;
}

export function TaskItem({ task, onUpdate, onDelete }: TaskItemProps) {
  const priorityColors = {
    low: '#4caf50',
    medium: '#ff9800',
    high: '#f44336'
  };

  const statusColors = {
    pending: '#9e9e9e',
    'in-progress': '#2196f3',
    completed: '#4caf50'
  };

  return (
    <div style={{
      padding: '12px',
      margin: '4px',
      border: '1px solid #ddd',
      borderRadius: '4px',
      display: 'flex',
      justifyContent: 'space-between',
      alignItems: 'center',
      backgroundColor: '#fff'
    }}>
      <div style={{ flex: 1 }}>
        <h3 style={{ margin: 0, fontSize: '14px' }}>{task.title}</h3>
        <p style={{ margin: '4px 0', fontSize: '12px', color: '#666' }}>
          {task.description}
        </p>
        <div style={{ display: 'flex', gap: '8px', marginTop: '4px' }}>
          <span style={{
            padding: '2px 8px',
            borderRadius: '12px',
            fontSize: '10px',
            backgroundColor: priorityColors[task.priority],
            color: '#fff'
          }}>
            {task.priority}
          </span>
          <span style={{
            padding: '2px 8px',
            borderRadius: '12px',
            fontSize: '10px',
            backgroundColor: statusColors[task.status],
            color: '#fff'
          }}>
            {task.status}
          </span>
        </div>
      </div>

      <div style={{ display: 'flex', gap: '8px' }}>
        <button onClick={() => onUpdate(task.id, {
          status: task.status === 'completed' ? 'pending' : 'completed'
        })}>
          {task.status === 'completed' ? 'Undo' : 'Complete'}
        </button>
        <button onClick={() => onDelete(task.id)}>Delete</button>
      </div>
    </div>
  );
}
```

### Step 6: メインApp

**src/App.tsx**
```typescript
import { useState, useEffect } from 'react';
import { getDB, seedDatabase } from './db/db';
import { useTaskDB } from './hooks/useTaskDB';
import { useTaskWorker } from './hooks/useTaskWorker';
import { TaskList } from './components/TaskList';
import type { Task, TaskFilter } from './types';

function App() {
  const { tasks: allTasks, loading: dbLoading, count, reload } = useTaskDB();
  const { filterTasks, deleteCompleted, loading: workerLoading } = useTaskWorker();

  const [displayTasks, setDisplayTasks] = useState<Task[]>([]);
  const [filter, setFilter] = useState<TaskFilter>({});
  const [searchText, setSearchText] = useState('');
  const [dbInitialized, setDbInitialized] = useState(false);

  // Initialize DB
  useEffect(() => {
    checkAndSeedDB();
  }, []);

  async function checkAndSeedDB() {
    const db = await getDB();
    const count = await db.count('tasks');

    if (count === 0) {
      console.log('Seeding database with 100,000 tasks...');
      await seedDatabase(100000);
      await reload();
    }

    setDbInitialized(true);
  }

  // Apply filters
  useEffect(() => {
    applyFilter();
  }, [filter, allTasks]);

  async function applyFilter() {
    const start = performance.now();

    if (Object.keys(filter).length === 0) {
      setDisplayTasks(allTasks);
    } else {
      const filtered = await filterTasks(filter);
      setDisplayTasks(filtered);
    }

    const end = performance.now();
    console.log(`Total filter time: ${(end - start).toFixed(2)}ms`);
  }

  async function handleDeleteCompleted() {
    const deleted = await deleteCompleted();
    alert(`Deleted ${deleted} completed tasks`);
    await reload();
  }

  function handleUpdateTask(id: number, updates: Partial<Task>) {
    // Optimistic update
    setDisplayTasks(prev =>
      prev.map(task =>
        task.id === id ? { ...task, ...updates } : task
      )
    );
  }

  if (!dbInitialized) {
    return <div>Initializing database...</div>;
  }

  return (
    <div style={{ padding: '20px', maxWidth: '1200px', margin: '0 auto' }}>
      <h1>TaskMaster Pro</h1>

      <div style={{ marginBottom: '20px', display: 'flex', gap: '10px', flexWrap: 'wrap' }}>
        <div>
          <label>Search: </label>
          <input
            type="text"
            value={searchText}
            onChange={(e) => {
              setSearchText(e.target.value);
              setFilter(prev => ({ ...prev, searchText: e.target.value || undefined }));
            }}
            placeholder="Search tasks..."
            style={{ padding: '8px', width: '300px' }}
          />
        </div>

        <div>
          <label>Status: </label>
          <select
            value={filter.status || ''}
            onChange={(e) => setFilter(prev => ({
              ...prev,
              status: e.target.value as Task['status'] | undefined || undefined
            }))}
            style={{ padding: '8px' }}
          >
            <option value="">All</option>
            <option value="pending">Pending</option>
            <option value="in-progress">In Progress</option>
            <option value="completed">Completed</option>
          </select>
        </div>

        <div>
          <label>Priority: </label>
          <select
            value={filter.priority || ''}
            onChange={(e) => setFilter(prev => ({
              ...prev,
              priority: e.target.value as Task['priority'] | undefined || undefined
            }))}
            style={{ padding: '8px' }}
          >
            <option value="">All</option>
            <option value="low">Low</option>
            <option value="medium">Medium</option>
            <option value="high">High</option>
          </select>
        </div>

        <button onClick={() => setFilter({})}>Clear Filters</button>
        <button onClick={handleDeleteCompleted} disabled={workerLoading}>
          Delete Completed
        </button>
      </div>

      <div style={{ marginBottom: '20px' }}>
        <strong>Total: {count} tasks</strong> | <strong>Displayed: {displayTasks.length} tasks</strong>
        {(dbLoading || workerLoading) && <span> | Loading...</span>}
      </div>

      <TaskList
        tasks={displayTasks}
        onUpdate={handleUpdateTask}
        onDelete={(id) => {
          setDisplayTasks(prev => prev.filter(t => t.id !== id));
        }}
      />
    </div>
  );
}

export default App;
```

## 🧪 動作確認

1. アプリを起動
2. 自動的に10万件のタスクが生成される
3. スクロールがスムーズか確認
4. フィルターが高速に動作するか確認
5. 検索が瞬時に完了するか確認

## 📊 パフォーマンス計測

Chrome DevToolsを開いて：

1. **Performance タブ**でレコーディング
2. スクロール、フィルター操作を実行
3. FPSが60を維持しているか確認
4. メインスレッドのブロッキングがないか確認

## 🎓 学んだこと

- ✅ IndexedDBとWeb Workerの実践的な統合
- ✅ Reactでの大量データ処理
- ✅ 仮想スクロールによるパフォーマンス最適化
- ✅ Comlinkを使った型安全なWorker通信
- ✅ カスタムフックによるロジックの分離

## 💪 チャレンジ課題

1. **ソート機能を追加**
   - Worker内で高速ソート実装

2. **バッチ編集機能を追加**
   - 複数選択してまとめて編集

3. **エクスポート/インポート機能**
   - CSVやJSONでデータを出力/入力

4. **リアルタイム統計ダッシュボード**
   - 優先度別、ステータス別のグラフ表示

---

[← ハンズオン目次へ](../README.md) | [第7章: パフォーマンス最適化 →](../../07-performance/README.md)
