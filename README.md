[English](#english) | [日本語](#日本語)

---

## English

### skills-time-estimate

> Estimates execution time, token usage, and parallelism before heavy operations

A [Claude Code](https://claude.ai/code) skill that presents cost estimates before heavy operations and lets you choose to proceed, split, run in background, or cancel.

#### Install

```bash
git clone https://github.com/torifo/skills-time-estimate /tmp/skills-time-estimate
cp -r /tmp/skills-time-estimate/time-estimate ~/.claude/skills/
```

#### Usage

Triggers before any of:
- Parallel subagent dispatch
- 5+ file modifications
- Recursive operations on large dirs
- Build/test/compile commands likely > 30s

**Output tiers:**

| Tier | Duration | Output |
|------|----------|--------|
| Quick | < 10s | `(quick: ~5s)` inline |
| Medium | 10s–5min | Estimate + operation breakdown |
| Heavy | 5min+ | Full breakdown with `y/s/b/c` choice |

**Heavy operation prompt:**
```
Estimated: ~8 minutes (heavy)
  Subagents: 3 in parallel
  Tokens: ~30k input, ~15k output

Choose:
  y/go → execute as planned
  s    → split into smaller operations
  b    → run in background
  c    → cancel
```

#### Related Skills

- [skills-plan-before-action](https://github.com/torifo/skills-plan-before-action) — delegates estimate generation to this skill
- [skills-run-tests](https://github.com/torifo/skills-run-tests) — calls this skill before running test suites

---

## 日本語

### skills-time-estimate

> 重い操作の前に実行時間・トークン使用量・並列数を見積もる

[Claude Code](https://claude.ai/code) のスキル。重い操作の前にコスト見積もりを提示し、実行・分割・バックグラウンド・キャンセルを選択できます。

#### インストール

```bash
git clone https://github.com/torifo/skills-time-estimate /tmp/skills-time-estimate
cp -r /tmp/skills-time-estimate/time-estimate ~/.claude/skills/
```

#### 使い方

以下の条件でトリガー：
- 並列サブエージェントのディスパッチ
- 5ファイル以上の変更
- 大きなディレクトリへの再帰操作
- 30秒超のビルド・テスト・コンパイルコマンド

**出力ティア:**

| ティア | 時間 | 出力 |
|--------|------|------|
| Quick | 10秒未満 | `(quick: ~5s)` インライン |
| Medium | 10秒〜5分 | 見積もり＋操作内訳 |
| Heavy | 5分超 | 全内訳＋`y/s/b/c` 選択 |

#### 関連スキル

- [skills-plan-before-action](https://github.com/torifo/skills-plan-before-action) — このスキルに見積もりを委譲する
- [skills-run-tests](https://github.com/torifo/skills-run-tests) — テスト実行前にこのスキルを呼び出す

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo
