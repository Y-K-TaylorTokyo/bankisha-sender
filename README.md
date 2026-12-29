# 番記者の送信用ツール

番記者（システムごとの脆弱性レポート）へ、お客様のシステムの部品一覧（ライブラリの名前とバージョンなど）を、署名して送るためのツールです。手元で実行する命令と、GitHub Actions の自動の実行は、同じ 1 つのファイル `dist/secintel-sender.mjs` を動かします。

送信用ツールは、株式会社TaylorMode が公開しています。

## 送る物と、送らない物

送る物は、次のとおりです。送り先は、設定のファイルの `origin` だけです。

- ロックファイルに書かれたライブラリの、種類（npm など）・名前・バージョン（固定されている時）・直接の依存かどうか・開発用かどうか
- ロックファイルを区別するための印（ファイルのパスの SHA-256 の先頭 12 字。パスそのものは送りません）
- 設定のファイルに書いた、要素技術とサービスの名前
- 署名と、鍵の番号

送らない物は、リポジトリの名前・ファイルのパス・コミットの番号・ロックファイルの本文・利用者の連絡先です。

送る中身のすべては、送る前に、命令 `collect` で画面に出して確かめられます。

## 要る物

- Git
- Node.js 22 以上
- GitHub へ鍵を入れる命令を使う時は、GitHub の公式のツール `gh`（サインイン済み）
- Linux で鍵を手元に置く時は、`secret-tool`

## 準備と確かめ

ロックファイルのあるリポジトリの直下で、次の 2 行を実行します。

```bash
git clone --depth 1 --branch v0.1.0 --no-checkout https://github.com/Y-K-TaylorTokyo/bankisha-sender.git ../bankisha-sender
git -C ../bankisha-sender checkout --detach <番記者の画面に出る 40 字>
```

`<番記者の画面に出る 40 字>` は、番記者の画面の「準備のコマンド」の終わりに出る番号に替えてください。この説明の中の番号や、ほかの所で見た番号は使わないでください。`../bankisha-sender` のフォルダーがすでにある時は、消してから実行してください。誤りが出た時は、次へ進まずに、お問い合わせください。

ファイルが壊れていないかは、SHA-256 で確かめられます。`dist` のフォルダーで実行してください。

| OS | 命令 |
| --- | --- |
| macOS | `shasum -a 256 -c secintel-sender.mjs.sha256` |
| Linux | `sha256sum -c secintel-sender.mjs.sha256` |
| Windows（PowerShell） | `Get-FileHash -Algorithm SHA256 secintel-sender.mjs` の値を、`secintel-sender.mjs.sha256` の値と比べる |

Windows で値が合わない時は、改行が置き替わっていないかを確かめてください。`git clone -c core.autocrlf=false …` で取り直すと、置き替わりません。取り直す時は、先に `../bankisha-sender` のフォルダーを消してください。

## 命令

リポジトリの直下で、`node ../bankisha-sender/dist/secintel-sender.mjs <命令>` の形で実行します。

| 命令 | する事 |
| --- | --- |
| `keygen` | 署名の鍵の組を作り、秘密の側を手元の保管場所へ入れ、公開鍵を画面に出す。`--github <持ち主/リポジトリ> --secret <名前>` は秘密の側を GitHub の秘密の値へ入れ、`--show` は画面に 1 回だけ出す |
| `collect` | 送る中身を画面に出す（送らない） |
| `send` | 送る中身を集めて、署名して、送る |
| `status` | ツールのバージョンと、登録の件数と日時を見る |
| `delete` | 登録を消す（`--system <名前>` が要る） |
| `read-key` | 調査の結果を AI ツールから読むための鍵を作り、ハッシュだけを画面に出す。`--show <ハッシュ>` で、作った鍵を見る |
| `webhook-key` | 通知の Webhook の署名の鍵を作る（引数は通知先の番号） |

`collect`・`send`・`status`・`delete` は、`--config <設定のファイル>` と `--system <システムの名前>` を付けられます。`collect` と `send` は、`--repo <場所>` と `--ref <参照>` も付けられます。

## 設定のファイル

リポジトリの直下に `secintel.json` を置きます。中身は、番記者の画面の手順 2 に出る物を使ってください。形の見本は [examples/secintel.json](examples/secintel.json) です。`secintel.json` に秘密の値はありません。

- `locks`: 読むロックファイルのパス。`/` で終わるフォルダーを書くと、フォルダーの下の読めるロックファイルをすべて読みます
- 読めるロックファイル: `package-lock.json`、`Cargo.lock`、`go.mod`、`requirements.txt`（バージョンは `==` の指定から読みます）、`Package.resolved`
- `technologies`: ロックファイルに載らない要素技術
- `services`: 使っているサービスの名前

読むのは、Git にコミット済みの中身（`HEAD`）です。

## 鍵の置き場

| 置き場 | 使う仕組み |
| --- | --- |
| macOS | キーチェーン |
| Windows | データ保護（利用者ごとの暗号）。`%LOCALAPPDATA%\secintel\` に置きます |
| Linux | `secret-tool` |
| 自動の実行 | 環境変数 `SECINTEL_SIGNING_KEY` |

環境変数 `SECINTEL_SIGNING_KEY` がある時は、先に読みます。複数の鍵は、空白で区切って並べます。秘密の鍵を、番記者や当社へ送ることはありません。

## 毎日 自動で送る

1. 自動の実行で使う鍵を作り、GitHub の秘密の値に入れます。

   ```bash
   node ../bankisha-sender/dist/secintel-sender.mjs keygen --github <持ち主/リポジトリ> --secret SECINTEL_SIGNING_KEY
   ```

2. 新しい鍵の組に成るので、番記者の画面で公開鍵をもう一度登録し、secintel.json の key_id と public_key を直してください。自動の実行用に作った鍵の秘密の側は GitHub にだけあるので、手元の `send`・`status`・`delete` には使えません。
3. 画面の「毎日 自動で送る」に出る全文（形は [examples/secintel-send.yml](examples/secintel-send.yml)）を、`.github/workflows/secintel-send.yml` に置きます。見本を直接使う時は、`<コミットの番号>` を画面に出る 40 字に替えてください。

システムが 2 つ以上ある時は、`keygen --github` は秘密の値を上書きするので使わず、システムごとに `keygen --show` で鍵を作り、GitHub の画面で、秘密の値 `SECINTEL_SIGNING_KEY` に空白で区切って並べて入れてください。`gh` がない時も、`keygen --show` を使います。

自動の実行は、日本時間の 5:30 に始まります（混む時は遅れることがあります）。公開のリポジトリでは、60 日動きがないと、GitHub が定期の実行を止めます。

## バージョンの読み方

命令 `status` の 1 行目に、ツールの名前とバージョンが出ます。新しい版が出た時は、手元のフォルダーを消して、準備の 2 行で取り直し、自動の実行の `uses:` の 40 字を替えてください。

## 外の部品の使用条件

含まれている外の部品の使用条件は、[dist/THIRD_PARTY_NOTICES.txt](dist/THIRD_PARTY_NOTICES.txt) にあります。

## 使用条件

Apache License 2.0（Apache-2.0）です。全文は [LICENSE](LICENSE) をご覧ください。

Copyright 2026 株式会社TaylorMode

## お問い合わせ

contact@taylormode.co.jp
