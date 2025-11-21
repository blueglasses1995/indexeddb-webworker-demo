# 第1章: 理論編 - 基礎概念の理解

## 📋 目次

1. [フロントエンドデータ管理の進化](#フロントエンドデータ管理の進化)
2. [ブラウザのマルチスレッド実行モデル](#ブラウザのマルチスレッド実行モデル)
3. [パフォーマンス最適化の基本原則](#パフォーマンス最適化の基本原則)

## フロントエンドデータ管理の進化

### 1990年代: サーバー中心の時代

```
ブラウザ ─[リクエスト]→ サーバー
         ←[HTMLページ]─

・全てのデータはサーバー側
・ページ遷移ごとに全体リロード
・インタラクティブ性は低い
```

### 2000年代: AJAX革命

```javascript
// XMLHttpRequest の登場
const xhr = new XMLHttpRequest();
xhr.open('GET', '/api/data');
xhr.onload = () => {
  // データを取得してDOMを更新
  updateUI(JSON.parse(xhr.responseText));
};
xhr.send();
```

**変化**:
- ページリロード不要でデータ取得
- インタラクティブなUI実現
- でも、データは一時的（リロードで消える）

### 2010年代: ローカルストレージ登場

```javascript
// localStorage の登場
localStorage.setItem('user', JSON.stringify({ name: 'John' }));

// Cookie の限界を超えた
// - 容量: 4KB → 5MB
// - API: document.cookie → localStorage API
// - サーバー送信: 常に送る → 不要
```

**課題**:
- 同期API → UIがブロックされる
- 文字列のみ → 構造化データは不便
- 容量制限 → 大量データは不可

### 2015年以降: モダンアーキテクチャ

```
┌─────────────────────────────────────┐
│      Modern Frontend App            │
├─────────────────────────────────────┤
│  UI Thread (React/Vue/Angular)      │
│  ↓ ↑                                │
│  IndexedDB (Large Data)             │
│  ↓ ↑                                │
│  Web Worker (Heavy Processing)      │
│  ↓ ↑                                │
│  Service Worker (Offline/Cache)     │
└─────────────────────────────────────┘
```

**特徴**:
- オフラインファースト
- 大容量データ処理
- マルチスレッド活用
- Progressive Web Apps (PWA)

## ブラウザのマルチスレッド実行モデル

### シングルスレッドの問題

```javascript
// ❌ 問題: UIがフリーズする
button.addEventListener('click', () => {
  // 重い処理（1秒）
  for (let i = 0; i < 1000000000; i++) {
    Math.sqrt(i);
  }
  // この間、UIは完全に固まる
});
```

### ブラウザのプロセスアーキテクチャ

```
Browser Process (メインプロセス)
  │
  ├─ Renderer Process 1 (タブ1)
  │   ├─ Main Thread (UI, JS実行)
  │   ├─ Compositor Thread (レンダリング)
  │   ├─ Raster Thread (ラスタライズ)
  │   └─ Web Worker Threads
  │
  ├─ Renderer Process 2 (タブ2)
  │   └─ ...
  │
  ├─ GPU Process (グラフィックス処理)
  │
  └─ Network Process (ネットワーク処理)
```

### Main Thread のイベントループ

```
┌─────────────────────┐
│   Call Stack        │ ← 現在実行中のコード
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   Web APIs          │ ← setTimeout, fetch等
│   (Browser)         │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│   Task Queue        │ ← 実行待ちタスク
└──────────┬──────────┘
           │
        Event Loop (無限ループ)
```

**問題点**:
- Call Stackが空にならないとUIイベントを処理できない
- 長時間の処理があるとUIがフリーズ

### Web Worker の役割

```
Main Thread                Web Worker Thread
    │                           │
    ├─[postMessage]────────────>│
    │                           │ 重い処理実行
    │  UI処理を継続              │ (メインに影響なし)
    │  ユーザー操作に応答         │
    │                           │
    │<────[postMessage]──────────┤
    │  結果を受け取る             │
    │  UIを更新                  │
```

**利点**:
- メインスレッドをブロックしない
- CPUコアを有効活用
- 60FPS維持が容易

## パフォーマンス最適化の基本原則

### 1. RAIL モデル

Google推奨のパフォーマンス指標:

```
Response (応答性)
  ↓ 100ms以内にユーザー操作に反応
Animation (アニメーション)
  ↓ 60FPS (16ms/frame) を維持
Idle (アイドル)
  ↓ アイドル時間を活用して処理
Load (読み込み)
  ↓ 1秒以内にコンテンツ表示
```

#### Response: 100ms以内

```javascript
// ❌ 悪い例
button.onclick = () => {
  processData(); // 500ms かかる
  updateUI();
};

// ✅ 良い例
button.onclick = () => {
  showLoading(); // すぐに反応（< 100ms）
  setTimeout(() => {
    processData();
    updateUI();
    hideLoading();
  }, 0);
};
```

#### Animation: 60FPS

```
1 frame = 16.67ms (1000ms / 60fps)

内訳:
- JavaScript: < 3ms
- Style計算: < 2ms
- Layout: < 2ms
- Paint: < 2ms
- Composite: < 2ms
合計: < 11ms (余裕を持たせる)
```

```javascript
// ❌ 悪い例: 1フレーム内で25msかかる
function animate() {
  heavyCalculation(); // 20ms
  updateDOM(); // 5ms
  requestAnimationFrame(animate);
}
// → FPSが30以下に低下

// ✅ 良い例: Workerで処理
const worker = new Worker('calculator.js');
worker.onmessage = (e) => {
  updateDOM(e.data); // 5ms
};

function animate() {
  worker.postMessage(data); // < 1ms
  requestAnimationFrame(animate);
}
// → 60FPS維持
```

### 2. Critical Rendering Path (クリティカルレンダリングパス)

```
HTML解析 → DOM構築
   ↓
CSS解析 → CSSOM構築
   ↓
Render Tree 構築
   ↓
Layout (レイアウト計算)
   ↓
Paint (ピクセル描画)
   ↓
Composite (合成)
```

**最適化ポイント**:
- DOMの変更を最小化
- CSSセレクタをシンプルに
- Layout Thrashing を避ける

```javascript
// ❌ 悪い例: Layout Thrashing
for (let i = 0; i < 100; i++) {
  const height = element.offsetHeight; // Layout読み取り
  element.style.height = height + 10 + 'px'; // Layout書き込み
}
// → 100回のレイアウト再計算

// ✅ 良い例: バッチ処理
const height = element.offsetHeight; // 1回だけ読み取り
element.style.height = height + 1000 + 'px'; // 1回だけ書き込み
// → 1回のレイアウト再計算
```

### 3. データ局所性 (Data Locality)

**原則**: データはできるだけ使う場所の近くに配置

```
悪い例:
  Main Thread → Network → Server → Database
    ↓ 遅い (100-1000ms)

良い例:
  Main Thread → IndexedDB (ローカル)
    ↓ 速い (1-10ms)

さらに良い例:
  Worker Thread → IndexedDB
    ↓ Main Threadをブロックしない
```

### 4. 非同期処理の原則

```javascript
// ❌ 同期処理: UIブロック
const data = localStorage.getItem('data'); // 同期
const parsed = JSON.parse(data); // 同期
processData(parsed); // 同期

// ✅ 非同期処理: UIブロックなし
const data = await db.get('data'); // 非同期
const processed = await worker.process(data); // 非同期
updateUI(processed);
```

### 5. プログレッシブエンハンスメント

```
基本機能 (全ブラウザで動作)
  ↓
+ IndexedDB (データ永続化)
  ↓
+ Web Worker (パフォーマンス向上)
  ↓
+ Service Worker (オフライン対応)
  ↓
+ 最新API (さらなる高速化)
```

```javascript
// 機能検出とフォールバック
async function saveData(key, value) {
  if ('indexedDB' in window) {
    // IndexedDB利用可能
    await db.put(key, value);
  } else if ('localStorage' in window) {
    // localStorage にフォールバック
    localStorage.setItem(key, JSON.stringify(value));
  } else {
    // メモリ上に保持のみ
    memoryStore.set(key, value);
  }
}
```

## まとめ

### 重要な概念

1. **データ管理の進化**
   - Cookie → localStorage → IndexedDB
   - サーバー中心 → クライアント中心

2. **マルチスレッド活用**
   - Main Thread: UI処理
   - Worker Thread: 重い処理
   - 分離によるパフォーマンス向上

3. **パフォーマンス原則**
   - RAIL モデル遵守
   - 非同期処理優先
   - データ局所性

**次章では、各種データベース技術を詳しく比較します。**

---

[トップページへ](../../README.md) | [第2章へ →](../02-database-comparison/README.md)
