# 第6章: ハンズオン演習

## 📋 演習概要

この章では、4つの段階的な演習を通じて、IndexedDBとWeb Workerを使った高性能アプリケーションの構築方法を実践的に学びます。

## 演習の進め方

各演習は以下の構成になっています：

1. **目標**: 何を学ぶか
2. **前提知識**: 必要な知識
3. **ステップバイステップガイド**: 実装手順
4. **完成コード**: 参考実装
5. **チャレンジ**: 応用課題

## 演習一覧

### [演習1: IndexedDB基礎](./exercise-1/README.md) 🟢 初級

**学習内容**:
- IndexedDBの初期化
- 基本的なCRUD操作
- インデックスを使った検索
- トランザクション管理

**成果物**: シンプルなユーザー管理アプリ

**所要時間**: 60-90分

---

### [演習2: Web Worker基礎](./exercise-2/README.md) 🟢 初級

**学習内容**:
- Web Workerの作成と通信
- postMessageの使い方
- 重い処理のオフロード
- エラーハンドリング

**成果物**: 画像処理Worker

**所要時間**: 60-90分

---

### [演習3: IndexedDB + Web Worker統合](./exercise-3/README.md) 🟡 中級

**学習内容**:
- Worker内でのIndexedDB操作
- メインスレッドとWorkerでのデータ共有
- 大量データの非同期処理
- リアルタイムデータ同期

**成果物**: オフライン対応チャットアプリ

**所要時間**: 120-180分

---

### [演習4: 高性能Reactアプリ実装](./exercise-4/README.md) 🔴 上級

**学習内容**:
- React + IndexedDB + Web Worker統合
- カスタムフックでのデータ管理
- 仮想スクロールと最適化
- パフォーマンス計測

**成果物**: 10万件のデータを扱う高性能タスク管理アプリ

**所要時間**: 180-240分

---

## 推奨学習フロー

```
演習1 (初級)
   ↓
演習2 (初級)
   ↓
演習3 (中級) ← ここが最重要！
   ↓
演習4 (上級) ← 実践的なアプリ
```

## 各演習の詳細

### 演習1の詳細

**習得スキル**:
- [ ] `indexedDB.open()`でDBを開く
- [ ] `createObjectStore()`でストア作成
- [ ] `add()`, `get()`, `put()`, `delete()`の使い方
- [ ] `createIndex()`でインデックス作成
- [ ] `transaction()`でトランザクション管理

**実装する機能**:
1. ユーザーの追加
2. ユーザーの一覧表示
3. ユーザーの編集
4. ユーザーの削除
5. メールアドレスでの検索

---

### 演習2の詳細

**習得スキル**:
- [ ] Workerファイルの作成
- [ ] `new Worker()`でWorkerインスタンス化
- [ ] `postMessage()`でデータ送信
- [ ] `onmessage`でデータ受信
- [ ] Transferable Objectsの使用

**実装する機能**:
1. 画像のグレースケール変換
2. 画像のリサイズ
3. フィルタ適用
4. プログレス表示

---

### 演習3の詳細 ⭐ 最重要

**習得スキル**:
- [ ] Worker内でIndexedDBを開く
- [ ] メインとWorkerで同じDBにアクセス
- [ ] データ同期パターンの実装
- [ ] イベント駆動アーキテクチャ

**実装する機能**:
1. メッセージの送信（メインスレッド）
2. メッセージのIndexedDB保存（Worker）
3. メッセージの表示（メインスレッド）
4. オフライン対応
5. リアルタイム同期

**アーキテクチャ**:
```
User Input (Main)
    ↓
IndexedDB ← 即座に保存
    ↓
UI 更新
    ↓
Worker に通知
    ↓
Worker: サーバー同期処理
    ↓
完了通知 → UI 更新
```

---

### 演習4の詳細

**習得スキル**:
- [ ] React + TypeScript + Viteのセットアップ
- [ ] カスタムフックでのIndexedDB操作
- [ ] Comlinkを使ったWorker通信
- [ ] 仮想スクロール（react-window）
- [ ] パフォーマンス計測とプロファイリング

**実装する機能**:
1. 10万件のタスクデータ生成
2. 仮想スクロールで表示
3. フィルタリング（Worker）
4. ソート（Worker）
5. 検索（IndexedDB index）
6. パフォーマンスダッシュボード

**技術スタック**:
- React 18
- TypeScript
- Vite
- IndexedDB (idb)
- Web Worker (Comlink)
- react-window (仮想スクロール)

---

## セットアップ

各演習ディレクトリには、以下のファイルが含まれています：

```
exercise-N/
├── README.md           # 演習の詳細説明
├── package.json        # 依存関係
├── starter/            # スターターコード
│   ├── index.html
│   ├── src/
│   └── ...
├── solution/           # 完成コード（参考用）
│   ├── index.html
│   ├── src/
│   └── ...
└── tests/              # テストコード
```

### 環境構築

```bash
# 演習ディレクトリに移動
cd curriculum/06-hands-on/exercise-1

# 依存関係をインストール
npm install

# 開発サーバー起動
npm run dev

# ブラウザで http://localhost:5173 を開く
```

## 学習のヒント

### 1. 段階的に進める

一度に全てを理解しようとせず、1ステップずつ確実に進めましょう。

```javascript
// ❌ 一度に書かない
const result = await processDataInWorkerAndSaveToIndexedDB(data);

// ✅ ステップごとに確認
console.log('Step 1: Workerに送信');
worker.postMessage(data);

worker.onmessage = (e) => {
  console.log('Step 2: Workerから受信', e.data);

  console.log('Step 3: IndexedDBに保存');
  db.add('data', e.data);
};
```

### 2. DevToolsを活用

**IndexedDBの確認**:
- Chrome DevTools → Application → IndexedDB

**Workerのデバッグ**:
- Chrome DevTools → Sources → Threads

**パフォーマンス計測**:
- Chrome DevTools → Performance

### 3. エラーを恐れない

```javascript
// 必ずエラーハンドリングを追加
try {
  const result = await db.get('users', id);
} catch (error) {
  console.error('Error:', error);
  // エラー内容を読んで理解する
}
```

### 4. コンソールログを活用

```javascript
console.log('🔵 Starting process');
console.log('📤 Sending to worker:', data);

worker.onmessage = (e) => {
  console.log('📥 Received from worker:', e.data);
};

console.log('✅ Process complete');
```

## チェックリスト

各演習を完了したら、以下をチェックしてください：

### 演習1
- [ ] IndexedDBが正常に作成される
- [ ] データの追加ができる
- [ ] データの取得ができる
- [ ] データの更新ができる
- [ ] データの削除ができる
- [ ] インデックス検索ができる

### 演習2
- [ ] Workerが正常に起動する
- [ ] データの送受信ができる
- [ ] 重い処理中もUIが応答する
- [ ] エラーハンドリングが機能する

### 演習3
- [ ] Worker内でIndexedDBにアクセスできる
- [ ] メインとWorkerで同じデータが見える
- [ ] データ同期が機能する
- [ ] オフライン時も動作する

### 演習4
- [ ] 10万件のデータがスムーズにスクロールできる
- [ ] フィルタリングが高速に動作する
- [ ] 検索が瞬時に完了する
- [ ] 60FPSを維持できる

## トラブルシューティング

### よくある問題

**1. IndexedDBが開けない**

```javascript
// バージョン番号を確認
const request = indexedDB.open('MyDB', 1); // 整数のみ

// 既存のDBを削除してやり直す
indexedDB.deleteDatabase('MyDB');
```

**2. Workerでエラーが表示されない**

```javascript
// Worker側でエラーをpostMessage
self.onerror = (error) => {
  self.postMessage({ type: 'ERROR', error: error.message });
};
```

**3. データが更新されない**

```javascript
// トランザクションの完了を待つ
const tx = db.transaction('users', 'readwrite');
await tx.store.put(user);
await tx.done; // ← これを忘れずに
```

## 次のステップ

全ての演習を完了したら：

1. [第7章: パフォーマンス最適化](../07-performance/README.md)を読む
2. 自分のプロジェクトで実践する
3. 学んだことを他の人に教える

---

**それでは、演習1から始めましょう！** 🚀

[演習1: IndexedDB基礎 →](./exercise-1/README.md)
