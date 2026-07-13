# Codex Personal Skills

個人で利用するCodexスキルを管理するリポジトリです。

## Skills

- [`gh-personal-pr`](gh-personal-pr/): ローカル変更をIssue・PRへ整理し、CI成功まで確認する。

## Install for local development

リポジトリをcloneしたあと、Codexのskills directoryから参照できるようにsymlinkを作成します。

```bash
ln -s /path/to/codex-personal-skills/gh-personal-pr \
  "${CODEX_HOME:-$HOME/.codex}/skills/gh-personal-pr"
```

スキルの構造検証は次で実行できます。

```bash
python3 scripts/validate_skills.py
```
