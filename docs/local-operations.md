# ローカル運用（GitHub Actions 不使用）

2026-12-25 の所有者指示により、本リポジトリでは GitHub Actions と Dependabot の自動更新を利用しない。
検証・公開・定期実行はすべて手元の環境（開発機または担当エージェントの実行環境）で完結させる。
PR を作る前とマージ前に、下記のローカル確認を実行し、結果を PR 本文に記録する。

## 検証

```bash
python -m pip install --upgrade pip
pip install pytest pytest-cov flake8 mypy black
pip install -r requirements.txt
pip install -e .
flake8 src/ tests/ --count --select=E9,F63,F7,F82 --show-source --statistics
python run_mypy_check.py
black --check --diff src/ tests/
pytest --cov=. tests/
```
