# 2027年1月4日 正式公開手順

本番: <https://icalepcs2027.org/>

リポジトリ: <https://github.com/icalepcs2027-loc/static-site>

1月3日までは社内テストサイトで内容を完成させる。事前の本番デプロイや一時公開は行わず、**1月4日に、チームが承認した公開用PRを保護された`main`へマージして初回公開する。** ブランチ保護は維持する。

## 1月4日に行うこと

事前準備が完了していれば、当日は以下の順で操作する。

| 順番 | 作業 | 確認すること |
| --- | --- | --- |
| 1 | 公開用PRの最終承認を確認する | 公開対象の最新コミットがレビュー済みで、マージ可能になっている |
| 2 | **Settings → Pages → Source**を**GitHub Actions**へ変更する | 現在のCustom domain・HTTPS設定を記録し、`icalepcs2027.org`を維持する。DNSの変更は不要 |
| 3 | 公開用PRを**Create a merge commit**で`main`へマージする | mainへ直接pushしない。これが公開開始の操作になる |
| 4 | **Actions → Deploy Hugo site to Pages**で、そのマージコミットの実行を開く | `build`と`deploy`が成功するまで待つ。Environmentの承認待ちなら権限を持つ担当者が承認する |
| 5 | 本番URLで表示を確認する | トップ・下層ページ・画像・メニュー・ファビコンをPCとスマートフォンで確認する |

すでにSourceがGitHub Actionsの場合、手順2で設定を変更する必要はない。反映には時間がかかる場合があるため、マージ直後の表示だけで失敗と判断しない。

公開はマージ時の自動実行で行う。通常は**Run workflowを追加実行する必要はない**。

## 1月3日までに済ませること

### 1. コンテンツとビルドを完成させる

- `dev`で編集し、社内テストサイトで最終確認する。
- 会期、登録料、締切、連絡先、Privacy Noticeを確認する。
- 仮ロゴ・ポスター、スポンサー非表示、Register無効が公開時の想定どおりか確認する。
- `static/`の全ファイルは公開対象になるため、表示に使っていない元画像も含めて公開してよい内容か確認する。
- ニュースの公開告知を1月4日の内容に揃える。

現在のCIはHugo Extended **0.169.0**を使う。ローカルも同じバージョンで確認する。起動中のHugoサーバーを停止してから実行する。

```bash
hugo version
hugo --environment production --gc --minify --baseURL https://icalepcs2027.org/ --destination .cache/deploy-check
```

Windowsで`hugo`がPATHにない場合:

```powershell
& "$env:LOCALAPPDATA/Microsoft/WinGet/Packages/Hugo.Hugo.Extended_Microsoft.Winget.Source_8wekyb3d8bbwe/hugo.exe" --environment production --gc --minify --baseURL https://icalepcs2027.org/ --destination .cache/deploy-check
```

`assets/css/input.css`やTailwindクラスを変更した場合は、利用しているTailwind CLIでCSSを再生成し、`static/css/style.css`をコミットする。現在のワークフローは生成済みCSSを使用し、Tailwindは実行しない。

公開する変更をコミットして`dev`へpushする。`public/`と`.cache/`はコミットしない。

### 2. mainと仮サイトの状態を確認し、復旧元を保存する

```bash
git fetch origin
git status --short
git branch -avv
git log -1 --oneline origin/main
git ls-tree -r --name-only origin/main
git merge-base dev origin/main
```

2026年12月24日の手元の追跡情報では、`origin/main`は`c4ae3f9`の初期コミットで、仮サイトのルート`index.html`だけを含む。`dev`と共通祖先がなく、ローカルの`main`も`origin/main`と異なる。**ローカルmainをそのままpushしない。** `fetch`後の状態が変わっている場合は、変更内容を確認してから進める。

共通祖先がない場合、`git merge-base`は何も表示せず終了コード1を返す。

現在の仮サイトのコミットIDと、GitHubのPages設定（Source・ブランチ・フォルダー・Custom domain・HTTPS）を記録する。復旧用ブランチも作成しておく。これは復旧元の保存だけで、本番サイトは切り替わらない。

```bash
git branch backup/placeholder-before-launch origin/main
git push origin backup/placeholder-before-launch
```

すでに同名ブランチを作成済みなら、上書きせず保存内容を確認する。

### 3. 公開用PRを準備してレビューを受ける

以下は、`origin/main`が上記の仮サイトだけで、`dev`と共通祖先がない場合の初回専用手順。作業ツリーをクリーンにし、完成した`dev`から公開用ブランチを作る。

```bash
git switch dev
git pull --ff-only origin dev
git switch -c release/initial-pages
git merge --allow-unrelated-histories origin/main -m "chore: reconcile main history for the initial release"
```

競合があれば内容を確認して解消する。マージ処理中に取りやめる場合は`git merge --abort`で戻せる。共通祖先がある構成へ変わっている場合は、通常のマージを使う。

統合で追加されたルートの旧`index.html`を確認して削除する。**`layouts/index.html`はHugoのトップページなので削除しない。**

```bash
git rm -- index.html
git commit -m "chore: remove the legacy landing page"
```

公開用ブランチで再度ビルドを確認してpushする。

```bash
hugo --environment production --gc --minify --baseURL https://icalepcs2027.org/ --destination .cache/deploy-check
git push -u origin release/initial-pages
```

GitHubで次のPRを作成し、チームのレビューを受ける。

- **base:** `main`
- **compare:** `release/initial-pages`
- タイトル例: `Launch the ICALEPCS 2027 website`

**1月4日まではマージせず、Auto-mergeも有効にしない。** レビューまで先に進めておけば、当日は最終承認を確認してマージするだけになる。

初回は両方の履歴を残すため、**Create a merge commit**を使用する。Squash/Rebaseは使用しない。この方法がmainの保護ルールに合わない場合は、公開前にチーム・管理者と統合方法を決める。保護解除や強制pushを前提にしない。

レビュー後に`dev`を変更した場合は、公開用ブランチにも取り込み、必要な再レビューを受ける。変更後のコミットが公開対象であることを確認する。

### 4. GitHub側の権限を確認する

当日操作できる担当者と、以下の権限・設定を事前に確認する。この段階ではPagesのSourceを切り替えない。

- mainへのマージに必要なチーム承認と権限。
- PRのマージ方法としてCreate a merge commitが利用できること。
- **Settings → Pages**を変更できる権限。
- GitHub Actionsの実行と、ワークフローで使うActionsの利用が許可されていること。
- **Settings → Environments → github-pages**に制限がある場合、mainからのデプロイが許可され、必要な承認者が当日対応できること。
- 現在のCustom domainが`icalepcs2027.org`で、HTTPSが有効なこと。

独自ドメインではすでに仮サイトを公開しているため、今回はDNSの付け替えやドメインの再登録は行わない。Actions方式では`static/CNAME`は不要。

## ワークフローの動作

ファイル: [`.github/workflows/hugo.yml`](../.github/workflows/hugo.yml)

| 操作 | ビルド | 本番デプロイ |
| --- | --- | --- |
| devや公開用ブランチへのpushだけ | なし | なし |
| main宛てPRの作成・更新 | あり | **なし** |
| 承認後にmainへマージ | あり | **あり** |
| Run workflowでmainを選択 | あり | **あり** |
| Run workflowでmain以外を選択 | スキップ | なし |

PRではHugoの本番ビルドだけを確認し、本番のPages設定やデプロイ権限を使わない。PagesのSource切り替え前でもビルド確認ができる。PRのActions実行が承認待ちになった場合は、権限を持つ担当者が承認する。

本番デプロイに必要な`pages: write`・`id-token: write`はdeployジョブだけに付与している。ビルド成果物だけをPagesへ渡し、ソースやGit管理情報を公開物に含めない。

リハーサル用ワークフローと、一時公開・仮サイト復旧を切り替える処理は使用しない。日付による予約公開も行わず、1月4日のマージ操作で公開する。

## 当日のエラー対応

### buildが失敗した場合

Actionsの失敗したステップを開いてログを確認する。

- ダウンロード等の一時的な失敗: 同じ実行の**Re-run failed jobs**または**Re-run all jobs**で再試行する。
- ソースや設定の問題: `dev`等で修正し、レビュー済みPRをmainへマージする。元の実行を再実行しても、後から追加した修正コミットは取り込まれない。

### deployが失敗した・待機している場合

まず以下を確認する。

1. PagesのSourceがGitHub Actionsになっているか。
2. `github-pages` Environmentの承認待ちでないか。
3. Environmentのブランチ制限がmainを許可しているか。
4. ログに権限やドメイン設定のエラーがないか。

設定を修正したら失敗したジョブを再実行する。**Run workflow**を使う場合は`main`を選ぶ。

### 仮サイトへ戻す必要がある場合

チームと相談し、PagesのSourceを**Deploy from a branch**、ブランチを`backup/placeholder-before-launch`、フォルダーを`/(root)`に設定して、保存した仮サイトを再公開する。Custom domainとHTTPSが維持されていることを確認する。必要ならCustom domainの保存や、バックアップブランチへの`CNAME`追加を行う。

復旧後に新サイトを再公開する場合は、修正・承認を済ませてからSourceをGitHub Actionsに戻し、mainのワークフローを実行する。初回PRをRevertするだけでは公開用ワークフロー自体も消える可能性があるため、それだけで仮サイトへ戻るとは考えない。

## 公開後

公開コミットを`dev`へ取り込み、以後は`dev → main`の承認済みPRで更新する。

```bash
git fetch origin
git switch dev
git merge --ff-only origin/main
git push origin dev
```

この間にdevが進んでfast-forwardできない場合は、差分を確認して通常のマージで同期する。mainの保護は継続する。

## 公式資料

- [GitHub Pagesのカスタムワークフロー](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [ワークフロー・ジョブの再実行](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)
- [独自ドメインの管理](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
