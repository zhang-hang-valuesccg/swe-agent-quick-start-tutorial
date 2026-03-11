# Approval Rule Demo

コーディングエージェント勉強会のライブデモ用プロジェクト

## 技術
- 言語：TypeScrpt
- テスト：Vitest
以上最新バージョンを使う

## TypeScript Convention

- `strict` 前提で考える
- `any` は絶対使うな
- 型は明記より推論
- class より関数を優先する
- 分岐は浅く保ち、早期 return を使う
- アロー関数を使う

## 進め方

- 実装した後に `変更したファイル` `テスト結果` `実装の要点` を短く報告する
- スコープが広がりそうなら、勝手に広げず止まって共有する

## フォルダー / to-be

```
demo/
├── backend/
│   ├── src/
│   │   ├── index.ts              # Hono app entry point
│   │   ├── routes/
│   │   │   └── approve.ts        # GET /approve handler
│   │   └── logic/
│   │       └── approvalRule.ts   # Approval business logic
│   ├── test/
│   │   └── approve.test.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── vitest.config.ts
└── frontend/
    ├── index.html
    └── main.js                   # UI entry point (Vanilla JS)
```
