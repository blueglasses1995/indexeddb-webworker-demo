# 第3章: Worker技術の比較

## 📋 目次

1. [Worker技術の必要性](#worker技術の必要性)
2. [JavaScriptのシングルスレッドモデル](#javascriptのシングルスレッドモデル)
3. [各Worker技術の詳細](#各worker技術の詳細)
4. [比較と使い分け](#比較と使い分け)
5. [パフォーマンスへの影響](#パフォーマンスへの影響)

## Worker技術の必要性

### 問題: メインスレッドのブロッキング

JavaScriptはシングルスレッドで動作します。重い処理を実行すると、UIがフリーズしてユーザー体験が損なわれます。

```javascript
// ❌ 悪い例: メインスレッドで重い処理
function processHugeData(data) {
  for (let i = 0; i < 10000000; i++) {
    // 複雑な計算...
  }
  // この間、UIは完全にフリーズ！
}

button.addEventListener('click', () => {
  processHugeData(hugeDataset); // クリックしても反応しない
});
```

### 解決策: Worker技術

Workerを使うと、メインスレッドとは別のスレッドで処理を実行できます。

```javascript
// ✅ 良い例: Workerで重い処理
const worker = new Worker('processor.js');

button.addEventListener('click', () => {
  worker.postMessage(hugeDataset);
  // すぐに制御が戻り、UIは応答し続ける
});

worker.onmessage = (e) => {
  // 処理完了後に結果を受け取る
  displayResults(e.data);
};
```

## JavaScriptのシングルスレッドモデル

### イベントループの仕組み

```
┌─────────────────────────────┐
│    Call Stack               │
│  (実行中のコード)              │
└──────────┬──────────────────┘
           │
┌──────────▼──────────────────┐
│    Web APIs                 │
│  (setTimeout, fetch, etc)   │
└──────────┬──────────────────┘
           │
┌──────────▼──────────────────┐
│    Callback Queue           │
│  (実行待ちのコールバック)       │
└──────────┬──────────────────┘
           │
        Event Loop
```

### 60FPSを維持するには

1フレームの時間 = 16.67ms（1000ms / 60fps）

```javascript
// 16ms以上かかる処理は60FPSを維持できない
function heavyTask() {
  const start = performance.now();
  // 複雑な処理...
  const end = performance.now();
  console.log(`処理時間: ${end - start}ms`);
  // 処理時間: 250ms ← UIがカクつく！
}
```

**Worker を使えば、メインスレッドを占有せずに重い処理を実行できます。**

## 各Worker技術の詳細

### 1. Web Worker（Dedicated Worker）⭐ 本カリキュラムの主役

#### 概要
- 1つのページに紐づく専用ワーカー
- バックグラウンドで計算処理を実行
- メインスレッドとメッセージングで通信

#### 技術原理

```
Main Thread                    Web Worker
    │                              │
    ├──postMessage(data)──────────>│
    │                              │ 処理実行
    │                              │
    │<─────postMessage(result)─────┤
    │                              │
```

#### 基本的な使い方

**メインスレッド (main.js)**
```javascript
// Workerを作成
const worker = new Worker('worker.js');

// メッセージを送信
worker.postMessage({ type: 'CALCULATE', data: [1, 2, 3, 4, 5] });

// メッセージを受信
worker.onmessage = (event) => {
  console.log('結果:', event.data);
};

// エラーハンドリング
worker.onerror = (error) => {
  console.error('Worker error:', error);
};

// Worker終了
worker.terminate();
```

**Workerスレッド (worker.js)**
```javascript
// メッセージを受信
self.onmessage = (event) => {
  const { type, data } = event.data;

  if (type === 'CALCULATE') {
    const result = data.reduce((sum, n) => sum + n, 0);

    // 結果を送信
    self.postMessage(result);
  }
};

// 自分自身を終了
self.close();
```

#### できること・できないこと

**✅ できること:**
- 計算処理、データ変換
- IndexedDBへのアクセス ⭐重要
- Fetch APIでのネットワーク通信
- WebSocketの使用
- タイマー（setTimeout, setInterval）
- importScripts()で他のスクリプト読み込み

**❌ できないこと:**
- DOMの操作（document, window）
- 親ページのJavaScript変数への直接アクセス
- 一部のWeb API（localStorage, sessionStorage）

#### データ転送の方法

**1. 構造化複製（デフォルト）**
```javascript
// データはコピーされる（遅いが安全）
worker.postMessage({ large: 'data' }); // コピーが発生
```

**2. Transferable Objects（高速）**
```javascript
// データの所有権を転送（速いがオリジナルは使えなくなる）
const buffer = new ArrayBuffer(1024);
worker.postMessage(buffer, [buffer]); // 所有権転送
// この後、bufferは使用不可
```

#### ユースケース
- 画像処理（フィルタ、リサイズ）
- 大量データの変換・集計
- 暗号化・復号化
- 複雑な計算（物理演算、AI推論）
- IndexedDBへの大量データ保存

---

### 2. Service Worker

#### 概要
- ネットワークリクエストをインターセプト
- オフライン対応、プッシュ通知
- PWA（Progressive Web App）の核心技術

#### 技術原理

```
Browser
  │
  ├─ Page ────────┐
  │               │
  └─ Service ─────┼─> Network
     Worker       │
                  └─> Cache
```

#### ライフサイクル

```
Installing → Installed → Activating → Activated → Redundant
    ↓           ↓            ↓            ↓
  register   waiting      activate     fetch
              skip         event       event
             waiting
```

#### 基本的な使い方

**登録 (main.js)**
```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(registration => {
      console.log('SW registered:', registration);
    })
    .catch(error => {
      console.error('SW registration failed:', error);
    });
}
```

**Service Worker (sw.js)**
```javascript
// インストール時
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('v1').then(cache => {
      return cache.addAll([
        '/',
        '/index.html',
        '/styles.css',
        '/script.js'
      ]);
    })
  );
});

// リクエストのインターセプト
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then(response => {
      // キャッシュがあれば返す、なければネットワークから取得
      return response || fetch(event.request);
    })
  );
});

// アクティベーション時（古いキャッシュ削除）
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then(keys => {
      return Promise.all(
        keys.filter(key => key !== 'v1')
          .map(key => caches.delete(key))
      );
    })
  );
});
```

#### できること
- ネットワークリクエストのプロキシ
- キャッシュ管理
- プッシュ通知
- バックグラウンド同期
- オフライン対応

#### ユースケース
- PWA（Progressive Web App）
- オフラインファースト戦略
- 静的アセットのキャッシュ
- APIレスポンスのキャッシュ
- プッシュ通知

---

### 3. Shared Worker

#### 概要
- 複数のタブ/ウィンドウで共有されるWorker
- タブ間通信に利用可能

#### 技術原理

```
Tab 1 ──┐
        │
Tab 2 ──┼──> Shared Worker <──> IndexedDB
        │
Tab 3 ──┘
```

#### 基本的な使い方

**メインスレッド**
```javascript
const worker = new SharedWorker('shared-worker.js');

worker.port.start();

worker.port.postMessage('Hello from tab');

worker.port.onmessage = (e) => {
  console.log('Message from shared worker:', e.data);
};
```

**Shared Worker (shared-worker.js)**
```javascript
const connections = [];

self.onconnect = (e) => {
  const port = e.ports[0];
  connections.push(port);

  port.onmessage = (event) => {
    // 全てのタブにブロードキャスト
    connections.forEach(p => {
      p.postMessage(`Broadcast: ${event.data}`);
    });
  };

  port.start();
};
```

#### できること
- タブ間でのデータ共有
- 共有リソースの管理
- タブ間通信のハブ

#### ユースケース
- タブ間でのリアルタイム同期
- 共有WebSocket接続
- 複数タブで同じデータベース操作

**⚠️ 注意**: ブラウザサポートが限定的（Safari未対応）

---

### 4. Worklet

#### 概要
- レンダリングパイプラインの特定段階で実行
- 高度なカスタマイズに使用

#### 種類

**1. Paint Worklet（CSS Paint API）**
```javascript
// paint-worklet.js
registerPaint('my-pattern', class {
  paint(ctx, size, properties) {
    // カスタム描画処理
    ctx.fillStyle = 'blue';
    ctx.fillRect(0, 0, size.width, size.height);
  }
});

// CSS
.element {
  background: paint(my-pattern);
}
```

**2. Animation Worklet**
```javascript
// スムーズなアニメーションをメインスレッドと独立して実行
registerAnimator('my-animator', class {
  animate(currentTime, effect) {
    effect.localTime = currentTime;
  }
});
```

**3. Audio Worklet**
```javascript
// カスタム音声処理
class MyProcessor extends AudioWorkletProcessor {
  process(inputs, outputs, parameters) {
    // 音声処理
    return true;
  }
}
registerProcessor('my-processor', MyProcessor);
```

#### ユースケース
- カスタムCSSレンダリング
- 高性能アニメーション
- リアルタイム音声処理

---

## 詳細比較表

| 特徴 | Web Worker | Service Worker | Shared Worker | Worklet |
|------|-----------|----------------|---------------|---------|
| **スコープ** | 1ページ | オリジン全体 | 複数タブ | レンダリングパイプライン |
| **ライフサイクル** | ページと同じ | 独立 | 最後のタブまで | ページと同じ |
| **用途** | 計算処理 | ネットワーク/キャッシュ | タブ間通信 | レンダリング拡張 |
| **通信方法** | postMessage | postMessage | port.postMessage | 専用API |
| **DOM アクセス** | ✗ | ✗ | ✗ | ✗ |
| **IndexedDB** | ✓ | ✓ | ✓ | ✗ |
| **Fetch API** | ✓ | ✓ | ✓ | ✗ |
| **ブラウザサポート** | ✓✓✓ | ✓✓✓ | ✓✓ (Safari✗) | ✓ (限定的) |
| **デバッグ難易度** | 低 | 中 | 中 | 高 |

## 使い分けフローチャート

```
何を実現したい？
  │
  ├─ オフライン対応、キャッシュ管理
  │   └─> Service Worker
  │
  ├─ タブ間でのデータ共有
  │   └─> Shared Worker (またはBroadcast Channel API)
  │
  ├─ カスタムレンダリング、アニメーション
  │   └─> Worklet
  │
  └─ 重い計算処理、データ処理
      └─> Web Worker ⭐
          │
          └─ IndexedDBと組み合わせる？
              └─> YES: 本カリキュラムの核心！
```

## パフォーマンスへの影響

### Worker使用前 vs 使用後

**シナリオ**: 10万件のデータを処理

```javascript
// ❌ Worker なし
function processData(data) {
  const start = performance.now();
  const result = data.map(item => {
    // 複雑な処理...
    return transform(item);
  });
  const end = performance.now();
  console.log(`処理時間: ${end - start}ms`); // 2000ms
  // この間UIは完全にフリーズ！
}
```

```javascript
// ✅ Worker あり
const worker = new Worker('processor.js');

function processData(data) {
  const start = performance.now();

  worker.postMessage(data);

  worker.onmessage = (e) => {
    const end = performance.now();
    console.log(`処理時間: ${end - start}ms`); // 2000ms
    // でもUIは応答し続ける！
  };
}
```

### フレームレートへの影響

```
Worker なし:
Frame: ████████████████████████████ (2000ms) ← 処理中
FPS: 0

Worker あり:
Main:  ░░░░░░░░░░░░░░░░░░░░░░░░░░ (16ms/frame)
Worker: ████████████████████████████ (2000ms) ← 並行実行
FPS: 60 ✅
```

## Worker使用時の注意点

### 1. オーバーヘッド

```javascript
// Workerの作成とメッセージング にはコストがかかる
const worker = new Worker('worker.js'); // ~10-50ms

// 小さなタスクには不向き
worker.postMessage(1 + 1); // ❌ オーバーヘッドの方が大きい
```

**推奨**: 処理時間 > 100ms の場合にWorkerを使用

### 2. データ転送コスト

```javascript
// 大きなデータのコピーはコストが高い
const hugeArray = new Array(1000000).fill(0);
worker.postMessage(hugeArray); // コピーに時間がかかる

// Transferable Objectsを使うと高速
const buffer = new ArrayBuffer(1000000);
worker.postMessage(buffer, [buffer]); // 所有権転送（高速）
```

### 3. デバッグの難しさ

```javascript
// Workerのエラーは見落としやすい
worker.onerror = (error) => {
  console.error('Worker error:', error);
  // エラーハンドリングを忘れずに！
};
```

## 実践的なパターン

### パターン1: ワーカープール

```javascript
class WorkerPool {
  constructor(workerScript, poolSize = 4) {
    this.workers = [];
    this.taskQueue = [];

    for (let i = 0; i < poolSize; i++) {
      const worker = new Worker(workerScript);
      worker.busy = false;

      worker.onmessage = (e) => {
        worker.busy = false;
        this.executeNext();
      };

      this.workers.push(worker);
    }
  }

  execute(data) {
    return new Promise((resolve) => {
      this.taskQueue.push({ data, resolve });
      this.executeNext();
    });
  }

  executeNext() {
    if (this.taskQueue.length === 0) return;

    const availableWorker = this.workers.find(w => !w.busy);
    if (!availableWorker) return;

    const { data, resolve } = this.taskQueue.shift();
    availableWorker.busy = true;

    availableWorker.onmessage = (e) => {
      resolve(e.data);
      availableWorker.busy = false;
      this.executeNext();
    };

    availableWorker.postMessage(data);
  }
}

// 使用例
const pool = new WorkerPool('worker.js', 4);

for (let i = 0; i < 100; i++) {
  pool.execute(data).then(result => {
    console.log('Result:', result);
  });
}
```

### パターン2: Worker + IndexedDB（次章で詳説）

```javascript
// メインスレッド: UI更新のみ
const dbWorker = new Worker('db-worker.js');

dbWorker.postMessage({ type: 'SAVE', data: largeDataset });

// Workerスレッド: DB操作
self.onmessage = async (e) => {
  if (e.data.type === 'SAVE') {
    const db = await openDB();
    await saveData(db, e.data.data);
    self.postMessage({ type: 'SAVE_COMPLETE' });
  }
};
```

## まとめ

| Worker | いつ使う？ | 推奨度 |
|--------|----------|-------|
| **Web Worker** | **重い計算、データ処理** | **★★★★★** |
| Service Worker | オフライン対応、PWA | ★★★★☆ |
| Shared Worker | タブ間通信 | ★★☆☆☆ |
| Worklet | カスタムレンダリング | ★★☆☆☆ |

**本カリキュラムでは、Web Worker + IndexedDB の組み合わせに焦点を当てます。**

**次章では、IndexedDBの内部動作原理とAPIを深掘りします。**

---

[← 第2章へ](../02-database-comparison/README.md) | [第4章へ →](../04-indexeddb-deep-dive/README.md)
