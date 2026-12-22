# GitHub Pages 公開手順

## 公開先と運用

| 項目 | 設定 |
| --- | --- |
| リポジトリ | <https://github.com/icalepcs2027-loc/static-site> |
| 本番URL | <https://icalepcs2027.org/> |
| 公開用ブランチ | `main` |
| 開発・社内確認用ブランチ | `dev` |
| デプロイ定義 | `.github/workflows/hugo.yml` |
| 公開物 | Hugoで生成する`public/`の内容 |

`dev`を残し、公開する内容を`main`へ取り込む。GitHub ActionsがHugoを実行し、生成物をGitHub Pagesへデプロイする。`public/`をコミットしたり、手作業でアップロードしたりする必要はない。

以下のコマンドはリポジトリのルートで実行する。ブランチの変更・push・PRのマージは、各工程の確認を済ませてから実行する。

## 1. 公開用ファイルの準備

### 設定の確認

| 対象 | 確認・対応内容 |
| --- | --- |
| `hugo.toml`の`baseURL` | `https://icalepcs2027.org`を指定する。社内テスト用のサブディレクトリを含めない |
| ワークフローの`on.push.branches` | `main`だけを残し、`master`を削除する |
| ワークフローの`HUGO_VERSION` | ローカル確認と同じバージョンに揃える。現在の確認環境はHugo Extended `0.169.0` |
| `static/CNAME` | Actions方式では不要。削除した状態にする。独自ドメインはGitHubのPages設定で指定する |
| `static/css/style.css` | 最新の生成済みCSSをコミットする。現在のワークフローではTailwindを実行しない |

2026年12月22日の確認時点では、会場名とキャンセル連絡先の修正、旧`static/CNAME`の削除は作業ツリーに反映済み。ワークフローはまだ`main`・`master`が対象で、Hugoは`0.159.0`になっている。

自動デプロイの対象は次の形にする。`workflow_dispatch`は手動実行用として残せる。

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:
```

手動実行時も本番を`main`に限定する場合は、`jobs.deploy`に次の条件を追加する。

```yaml
  deploy:
    if: github.ref == 'refs/heads/main'
    # 既存のenvironment、runs-on、needs、stepsは維持する
```

手動の「Run workflow」でも`main`を選択する。

### CSSの再生成が必要な場合

`assets/css/input.css`を変更した場合や、テンプレートへ新しいTailwindクラスを追加した場合はCSSを再生成する。Tailwind CLIを用意した環境で実行する。

```bash
./tailwindcss -i assets/css/input.css -o static/css/style.css --minify
```

このリポジトリにCLI本体は含まれていないため、環境によってはインストール済みCLIのパスへ読み替える。MarkdownやYAMLの文章・日付だけの変更では通常は不要。

### 公開内容の確認

- 会期、登録料、締切、連絡先、Code of Conduct、Privacy Notice。
- ダミーロゴ・ポスター、スポンサー非表示、Registerボタン無効が公開時の想定どおりか。
- PC・スマートフォンでのメニュー、画像、外部リンク、ページ間リンク。
- `static/`の全ファイルは公開物にコピーされる。ダミー画像を表示していても元画像は公開対象になるため、配布前の画像があれば公開対象から外す。
- コメントアウトされた本文と異なり、`static/`に置いたファイルはリンクがなくてもURLから取得できる。

## 2. ローカルで本番ビルドを確認する

Hugoのバージョンを確認する。

```bash
hugo version
```

起動中のHugoサーバーがあれば停止し、確認用ディレクトリへビルドする。`.cache/`はGitの管理対象外。

```bash
hugo --environment production --gc --minify --destination .cache/deploy-check
```

`hugo`がPATHにない場合は、インストール済み実行ファイルのパスに読み替える。Windowsの現在の環境では次のコマンドが使える。

```powershell
& "$env:LOCALAPPDATA/Microsoft/WinGet/Packages/Hugo.Hugo.Extended_Microsoft.Winget.Source_8wekyb3d8bbwe/hugo.exe" --environment production --gc --minify --destination .cache/deploy-check
```

画面はローカルサーバーでも確認する。

```bash
hugo server --environment production
```

ブラウザーで`http://localhost:1313/`を開き、主要ページを確認する。

## 3. 公開用の修正をdevへコミットする

現在の変更を確認してコミットする。ユーザーが行った修正や、`static/CNAME`の削除もコミット対象に含める。

```bash
git status --short
git diff --check
git diff
```

VS Codeのソース管理等で公開に必要なファイルを選択してステージし、コミットする。生成済みCSSを変更した場合は、それも含める。

コミットメッセージ例:

```text
chore: prepare the site for its initial GitHub Pages release
```

作業ツリーがクリーンになったら、リモートの最新状態を取得する。

```bash
git fetch origin
git switch dev
git pull --ff-only origin dev
git push origin dev
```

`pull --ff-only`が失敗した場合は履歴を確認してから統合する。強制pushで上書きしない。

## 4. GitHub Pagesの公開方法を設定する

リポジトリの管理権限を持つアカウントで、次を設定する。

1. リポジトリの **Settings → Pages** を開く。
2. **Build and deployment → Source** を **GitHub Actions** にする。
3. Actionsの利用が組織・リポジトリの設定で許可されていることを確認する。
4. `github-pages` Environmentにデプロイブランチの制限がある場合は、`main`からのデプロイを許可する。

このワークフローには`contents: read`、`pages: write`、`id-token: write`が設定済み。Pagesへのデプロイ用に独自のトークンを作成する必要はない。

## 5. 初回のみ: devとリモートmainの履歴を統合する

### 現在確認できている状態

2026年12月22日の手元の追跡情報では、次の状態になっている。

- `dev`と`origin/dev`は`d4a5c1a`を指している。
- `origin/main`は`c4ae3f9`の初期コミットで、旧トップページの`index.html`だけを含む。
- `dev`と`origin/main`には共通祖先がない。
- ローカルの`main`は`origin/main`と一致していない。

したがって、初回は通常の`dev → main`のPRだけでは統合できない。まず以下で最新状態を確認する。

```bash
git fetch origin
git branch -avv
git merge-base dev origin/main
git ls-tree -r --name-only origin/main
```

共通祖先がない場合、`git merge-base`は何も表示せず終了コード1を返す。`origin/main`の内容が上記から変わっている場合は、その変更も確認してから進める。

### 履歴を残して統合する

以下は、`origin/main`が上記の初期コミットだけであることを確認した場合の手順。初回公開用ブランチを`dev`から作り、リモート`main`の履歴を取り込む。

```bash
git switch dev
git switch -c release/initial-pages
git merge --allow-unrelated-histories origin/main -m "chore: reconcile main history for the initial release"
```

競合が発生した場合は、内容を確認して解消する。統合を取りやめる場合は、マージ処理中に限り`git merge --abort`で戻せる。

統合で追加されたルートの旧`index.html`を確認し、削除する。Hugo用の`layouts/index.html`は削除しない。

```bash
git rm -- index.html
git commit -m "chore: remove the legacy landing page"
```

再度、本番ビルドを実行して確認する。

```bash
hugo --environment production --gc --minify --destination .cache/deploy-check
git push -u origin release/initial-pages
```

GitHubで次のPRを作成する。

- **base:** `main`
- **compare:** `release/initial-pages`

差分を確認し、公開するタイミングで **Create a merge commit** を選んでマージする。初回は両方の履歴を残すため、SquashやRebaseによるマージは使わない。選択できない場合は、リポジトリのマージ設定を確認する。

`main`への反映でデプロイワークフローが起動する。GitHubの **Actions → Deploy Hugo site to Pages** で`build`と`deploy`の成功を確認する。

## 6. 独自ドメインを設定する

### ドメイン所有確認

推奨: リポジトリ所有組織`icalepcs2027-loc`の **Settings → Pages** で、`icalepcs2027.org`の所有確認を行う。GitHubが指定するTXTレコードをDNS管理画面へ追加し、Verifyする。TXTの名前と値は画面に表示されたものを使用し、所有確認後も残しておく。

### Pages側のドメイン設定

リポジトリの **Settings → Pages → Custom domain** に次を入力し、Saveする。

```text
icalepcs2027.org
```

GitHub側へドメインを登録してから、DNSをGitHub Pagesへ向ける。

### DNS設定

ドメイン管理会社のDNS設定画面で、ルートドメインのAレコードを設定する。名前欄の`@`は、サービスによって空欄やドメイン名そのものを指定する。

| 種類 | 名前 | 値 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

ルートドメインに既存のA・AAAA・ALIAS等の設定がある場合は、Pagesの設定と競合しないよう整理する。メール用のMXや、ドメイン認証用のTXTをまとめて削除しない。

`www.icalepcs2027.org`も利用する場合は、`www`のCNAMEを`icalepcs2027-loc.github.io`へ向ける。値に`https://`や`/static-site/`は付けない。

Windowsでは、次のコマンドでAレコードを確認できる。

```powershell
Resolve-DnsName icalepcs2027.org -Type A
```

DNSの反映には最大24時間程度かかる場合がある。IPアドレスやGitHubの画面項目が変わる可能性があるため、作業時には末尾の公式資料も確認する。

## 7. HTTPSと公開結果を確認する

1. **Settings → Pages** でドメインのDNS確認が成功するまで待つ。
2. 証明書の発行後、**Enforce HTTPS** を有効にする。
3. `https://icalepcs2027.org/`を開く。
4. トップ以外のページもURLから直接開く。
5. PC・スマートフォンで画像、CSS、メニュー、タブ、FAQ、外部リンクを確認する。
6. ブラウザーのタブでファビコンを確認する。古い画像が出る場合はプライベートウィンドウ等でも確認する。
7. ページのHTMLソースや開発者ツールで、社内テスト用URLや画像の404エラーがないか確認する。

独自ドメインを使うため、本番URLは`https://icalepcs2027.org/`。リポジトリ名の`/static-site/`は付けない。

ニュースの「Website Is Now Open」はデータに書かれた未来日付でも表示されるため、実際の公開日と文面・日付が一致しているかも確認する。

## 8. 公開後のブランチ同期と更新

### 初回公開直後

GitHubでPRをマージしたら、その履歴を`dev`へ取り込む。

```bash
git fetch origin
git switch dev
git merge --ff-only origin/main
git push origin dev
```

この間に`dev`へ別の変更を追加していてfast-forwardできない場合は、差分を確認したうえで通常のマージを行う。

### 通常の更新

1. `dev`で編集し、ローカル・社内テストサイトで確認する。
2. 必要に応じてCSSを再生成し、変更をコミットして`dev`へpushする。
3. GitHubで`dev → main`のPRを作成する。
4. 内容を確認し、PRをマージする。
5. Actionsの成功と本番の表示を確認する。
6. `git fetch origin`後、公開コミットを`dev`にも取り込む。

公開内容を戻す必要がある場合は、対象コミットやPRのRevertで打ち消す変更を作成し、再デプロイする。`main`の履歴を強制pushで巻き戻す運用は避ける。

## 参考資料

- [Hugo: GitHub Pagesへの公開](https://gohugo.io/host-and-deploy/host-on-github-pages/)
- [GitHub: 公開元の設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub: 独自ドメインの管理](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [GitHub: ドメイン所有確認](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- [GitHub: HTTPSの設定](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
- [Git: mergeと履歴の統合](https://git-scm.com/docs/git-merge)
