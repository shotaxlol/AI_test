# AI_test - Claude Multi-Agent Workspace

AI開発チームによる協調開発ワークスペース

## Team Structure

| Role | Description |
|------|-------------|
| **Commander** | 要件整理・タスク分解・指示生成 |
| **Lead** | 統合・調整・アーキテクチャ決定 |
| **Implementer** | 実装担当 |
| **Tester** | テスト作成・品質検証 |
| **Refactor** | コード改善・最適化 |

## Directory Structure

```
AI_test/
├── projects/       # 各プロジェクトの実装コード
├── outputs/        # 成果物・レポート・ビルド結果
├── logs/           # 作業ログ・進捗記録
├── docs/           # ドキュメント・設計書
└── .claude-team/   # チーム設定・内部ファイル
```

## Usage

### Start Team Session
```bash
./scripts/start_team.sh
```

### Workflow
1. Commander が要件を整理
2. Lead が設計・統合方針を決定
3. Implementer が実装
4. Tester がテスト作成・実行
5. Refactor が品質改善

## GitHub
- Repository: https://github.com/shotaxlol/AI_test
