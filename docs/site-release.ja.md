# 所有リポジトリからのサイト公開

| 対象 | 公開先 | 既存Worker | 本番Environment |
|---|---|---|---|
| iHAT Docs | https://ihat.online | `ihat-docs-site` | `site-production-ihat-docs` |
| Hatter | https://hatter.ihat.online | `hatter-site` | `site-production-hatter` |

`.github/site-release.json` がサイト・バージョン・配備先・出力の正本。両サイトで親ゾーン `ihat.online` を使うが、Workerの書き込み権限と本番Environmentはサイト単位で分ける。

## 通常の本番配備

1. PRをレビューし、必須チェック `site-source`・`repository-policy` の合格後に、バイパスを許可しないルールセットで保護された `main` にマージする。
2. `Site source acceptance` と `OSS policy` が初回実行で合格したコミットに対して、`Release sites from successful main CI` が両サイトの候補を生成する。通常経路にタグは不要。
3. 下記条件とサイト別の本番レビューを満たした場合だけ、候補を既存Workerに配備する。本番のアーカイブSHA-256、全配信ファイル、Markdownルート、ドメインとDNS不変、プレビュー無効を受入記録で照合する。候補生成成功や配備スキップだけでは本番反映としない。

## mainから配備する条件

- リポジトリ変数 `SITE_DEPLOY_ENABLED=true` と `SITE_AUTO_MAIN_DEPLOY_ENABLED=true` が必要。
- それぞれの本番Environmentでブランチ `main` を明示的に許可し、既存の必須レビューとサイト別タグ制限を維持する。
- Environmentごとに、対象Workerだけの Individual Workers Editor を付与した `CLOUDFLARE_WORKER_DEPLOY_TOKEN` と、親ゾーンの Zone/DNS Read および Workers Metadata Read-Only を付与した `CLOUDFLARE_OBSERVE_TOKEN` を別々に保存する。APIの照合には読み取り用、Wranglerには配備用だけを渡す。どちらかが未設定か両方同じ場合は本番配備しない。旧トークンへの自動切り替えはない。
- 配備結果が不明な場合は配信メタデータ、配備履歴、受入記録を先に照合する。再実行で同一コミットの配備をやり直さない。

本番のHTMLにCloudflare Web Analyticsが自動挿入されている場合、配信バイトが完全一致しなくても、既存2サイトの通常配備に限り、末尾の既知形式のスクリプト1個と直後の改行1つを除いた全バイトのSHA-256が候補と一致すれば照合を通す。挿入以外の差、HTML以外の配信ファイル、Markdown応答の照合条件は変更しない。

## タグによる例外公開

別途承認された例外公開では、対象サイトの契約と同じバージョンで `site/ihat-docs/v<version>` または `site/hatter/v<version>` の初回pushのみを使う。既存Environmentの必須レビューを維持し、この経路だけが既存の `CLOUDFLARE_DEPLOY_TOKEN` を使う。手動実行・再実行は配信済みの同一ソースとバージョンの照合専用で、ロールバックは別操作とする。

参考: [Cloudflare GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)、[GitHub Environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)。
