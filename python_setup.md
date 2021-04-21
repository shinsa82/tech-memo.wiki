# 【備忘録】Python の環境設定

## 処理系セットアップ

- macOS なら anyenv/pyenv を (git から) インストール、
  ```shell
  pyenv install --list
  ```

  でバージョンを一覧して

  ```shell
  pyenv install <version>
  ```

  でインストール。

  ```shell
  pyenv local <version>
  ```

  で処理系を固定。

- 仮想環境の管理は `pipenv` が優秀。Homebrew でも入るが非推奨。推奨は `pipx` でのインストール。おそらくこれは git のソースからインストールしている。
- `Pipfile` を作るかない状態から `pipenv --python <version> && pipenv install` で。
  環境変数を設定すると仮想環境をカレントディレクトリの下に作ることもできる。開発用のライブラリは `--dev` オプションを指定。
  あとは `pipenv run <command>...` と `pipenv shell` を覚えておく。
- 依存関係は `requirements.txt` に記載するアプローチがあったが、古くなってきた。

## Development

- Use `setuptools` to project management. Write `setup.py` and `setup.cfg` to customize.
  - Write project's dependency in `setup.cfg`.
- Modern approach uses `myproject.toml` for project management.

## Editor

- Use VS Code and install Pylance.
- Specify Python interpreter location to use. pyenv-virtualenv だとそのあたり追加の設定が面倒。pipenv でプロジェクトディレクトリに入れるのがいいと思う。

## Linting 

- Install `autopep8` and `isort` for code formatting. `black` and `yapf` are their alternatives.

## Test

- Use `mypy` to typecheck codes.
- Use `pytest` (or equivalent `py.test) to test.
- Use `Hypothesis` (and my tool `PyChceck`!) for property-based testing. 
