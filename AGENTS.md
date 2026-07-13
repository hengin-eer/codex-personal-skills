# 個人Codexスキル集

## 目的

個人で使うCodexスキルを、再利用可能な単位で版管理する。

## 更新規則

1. 変更対象のスキルと既存の利用規約を確認する。
2. Issueがある変更はIssue番号をコミットとPRへ紐付ける。
3. スキルの検証を実行してからPRを作成する。
4. 無関係なスキルや利用者固有の秘密情報を変更に含めない。

コミットは、Issueがある場合は次の形式を使う。

```text
<type> #<Issue番号> <変更内容>
```

初期整備だけは`#0`を使う。mergeや公開操作は、依頼された範囲を超えて自動実行しない。

## スキルの構成

- 各スキルは`<skill-name>/SKILL.md`を必須とする。
- UIメタデータは`<skill-name>/agents/openai.yaml`に置く。
- 不要なscripts、references、assetsを追加しない。
- frontmatterの`name`はディレクトリ名と一致させる。
