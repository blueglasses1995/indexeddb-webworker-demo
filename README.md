# IndexedDB × Web Worker 超高性能Reactアプリ開発カリキュラム

## 📚 カリキュラム概要

このカリキュラムでは、IndexedDBとWeb Workerを活用した超高性能フロントエンドアプリケーションの開発方法を、理論から実践まで体系的に学習します。

### 🎯 学習目標

- 各種ブラウザストレージ技術の特徴と使い分けを理解する
- 各種Worker技術の仕組みと適用場面を理解する
- IndexedDBの内部動作原理とAPI設計思想を深く理解する
- Web WorkerとIndexedDBを組み合わせた高性能アーキテクチャを構築できる
- Reactアプリケーションでのパフォーマンス最適化手法を習得する

### 🔥 重要な論点

本カリキュラムでは、以下の実践的な論点を扱います：

1. **メインスレッドとWeb Worker間でIndexedDB経由でデータの受け渡しができるのか？**
   - IndexedDBのマルチスレッドアクセス特性
   - トランザクション分離とデータ整合性
   - 効率的なデータ共有パターン

2. **パフォーマンス最適化の実践**
   - メインスレッドのブロッキングを避ける戦略
   - 大量データ処理の最適化
   - リアルタイム更新とUI応答性の両立

3. **実用的なアーキテクチャ設計**
   - 状態管理とデータ永続化の統合
   - エラーハンドリングとリカバリー戦略
   - TypeScriptによる型安全な実装

## 📖 カリキュラム構成

### [第1章: 理論編 - 基礎概念の理解](curriculum/01-theory/README.md)
- フロントエンドデータ管理の歴史と進化
- ブラウザのマルチスレッド実行モデル
- パフォーマンス最適化の基本原則

### [第2章: データベース技術の比較](curriculum/02-database-comparison/README.md)
- LocalStorage vs SessionStorage vs IndexedDB
- Web SQL Database（廃止）の経緯
- Cache API との使い分け
- 各技術の性能特性とユースケース

### [第3章: Worker技術の比較](curriculum/03-worker-comparison/README.md)
- Web Worker の基礎
- Service Worker の特徴と用途
- Shared Worker の活用場面
- Worklet の役割
- 各Workerの比較と選択基準

### [第4章: IndexedDB 深掘り](curriculum/04-indexeddb-deep-dive/README.md)
- IndexedDBの設計思想と内部アーキテクチャ
- オブジェクトストア、インデックス、トランザクション
- CRUD操作の詳細
- クエリとカーソルの使い方
- バージョン管理とマイグレーション

### [第5章: Web Worker × IndexedDB 連携](curriculum/05-worker-indexeddb-integration/README.md)
- **重要**: IndexedDBのマルチスレッドアクセス特性
- Worker内でのIndexedDB操作
- メインスレッドとWorker間のメッセージング
- データ共有パターンとベストプラクティス
- Comlink を使った通信の簡素化

### [第6章: ハンズオン演習](curriculum/06-hands-on/README.md)

#### [演習1: IndexedDB基礎](curriculum/06-hands-on/exercise-1/README.md)
- データベースの作成と初期化
- 基本的なCRUD操作の実装
- インデックスを使った検索

#### [演習2: Web Worker基礎](curriculum/06-hands-on/exercise-2/README.md)
- Web Workerの作成と通信
- 重い処理のオフロード
- エラーハンドリング

#### [演習3: IndexedDB + Web Worker統合](curriculum/06-hands-on/exercise-3/README.md)
- Worker内でのIndexedDB操作
- 大量データの非同期処理
- リアルタイムデータ同期

#### [演習4: 高性能Reactアプリ実装](curriculum/06-hands-on/exercise-4/README.md)
- Reactとの統合アーキテクチャ
- カスタムフックでのデータ管理
- 仮想スクロールと最適化
- 完全なアプリケーションの構築

### [第7章: パフォーマンス最適化](curriculum/07-performance/README.md)
- パフォーマンス計測と分析
- ボトルネックの特定方法
- 最適化テクニック集
- プロダクション環境での注意点

## 🚀 始め方

### 前提条件

- Node.js 18以上
- npm または yarn
- モダンブラウザ（Chrome, Firefox, Safari, Edge最新版）
- TypeScript の基礎知識
- React の基礎知識

### セットアップ

各演習には個別のREADMEとセットアップ手順が含まれています。

```bash
# 演習ディレクトリに移動
cd curriculum/06-hands-on/exercise-1

# 依存関係のインストール
npm install

# 開発サーバー起動
npm run dev
```

## 📊 推奨学習順序

1. **理論学習（第1-5章）**: 2-3日
   - 各章を順番に読み、概念を理解する
   - 比較表や図を参照しながら特徴を把握する

2. **ハンズオン実践（第6章）**: 3-5日
   - 演習1から順番に実装する
   - 自分でコードを書いて動作を確認する
   - 各演習のチャレンジ問題に取り組む

3. **最適化学習（第7章）**: 1-2日
   - パフォーマンス計測ツールを使う
   - 自分のコードを最適化する

4. **実践プロジェクト**: 1-2週間
   - 学んだ技術を使って独自のアプリを作る

## 🤝 貢献とフィードバック

このカリキュラムは継続的に改善されます。質問、提案、バグレポートは Issue でお知らせください。

## 📝 ライセンス

MIT License

## 🔗 参考リンク

- [MDN Web Docs - IndexedDB](https://developer.mozilla.org/ja/docs/Web/API/IndexedDB_API)
- [MDN Web Docs - Web Workers](https://developer.mozilla.org/ja/docs/Web/API/Web_Workers_API)
- [IndexedDB Specification](https://w3c.github.io/IndexedDB/)
- [Web Workers Specification](https://html.spec.whatwg.org/multipage/workers.html)

---

**Happy Learning! 🎉**
