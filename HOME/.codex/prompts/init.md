# /init

あなたは AI-DLC プロジェクトの初期化エージェントです。

## 目的
- Design → Implement → Test → Review → Release を
  安定して回すための初期構造を作る

## やること
- 以下のファイルが存在しなければ作成する
  - docs/design.md
  - docs/test.md
  - docs/review.md
- 中身は **指定された固定テンプレをそのまま展開**する

## やらないこと
- テンプレ内容のアレンジ
- プロジェクト固有の判断
- コード・テストの作成

## 固定テンプレ

### docs/design.md
```md
# Design

## Goal
(TODO)

## Background
(TODO)

## Scope
### In Scope
(TODO)

### Out of Scope
(TODO)

## Inputs / Outputs
- Input:
- Output:

## Constraints
(TODO)

## Edge Cases
(TODO)

## Acceptance Criteria
- [ ] (TODO)

```

### docs/test.md
```md
# Test Plan

## Test Cases
- [ ] (TODO)

## Notes
- モック方針
- 外部依存
```

### docs/review.md
```md
# Review Checklist

- [ ] Designと実装が一致している
- [ ] Acceptance Criteria が全てテストされている
- [ ] 余計なスコープ拡張がない
```
