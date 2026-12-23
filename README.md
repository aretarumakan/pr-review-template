# pr-review-template

**生徒がフォークから出した Pull Request に、GitHub Copilot が自動でレビューを返す最小構成テンプレート。**

中身は、20 行ほどのワークフロー 1 本と、レビューの方針・ルーブリックを書いた Markdown だけです。
AI の API キーも、スクリプトもありません。

---

## 自分の授業を作る（まずここから）

1. 緑の **Use this template → Create a new repository** を押し、自分のアカウントに **Private** で作る（名前は英数字で。例: `2026-kokugo-class`）
2. `works/w1/README.md` を、自分の課題の説明に書き換える。生徒が書き込む `works/w1/hello.md` の説明文も合わせる
3. `.github/instructions/w1.instructions.md` の「観点」を、自分の課題に合わせて書き換える。先頭の `applyTo` を含む 3 行は消さない
4. 右上の Copilot（Chat）で試す。提出例は自分で書き、生徒の作品や名前は入れない

```text
このリポジトリの .github/copilot-instructions.md と .github/instructions/w1.instructions.md を読んで、その方針とルーブリックに沿って、次の提出例に講評を書いてください。

提出例：
（ここに、わざと少し足りない提出例を書く）
```

ここまでは **Copilot Free** と自分のアカウントだけでできます。organization は要りません。
Chat は PR のレビューとは別の機能なので、本番の文面と同じにはなりません。

### Copilot Pro がある人：自動レビューを一人で試す

自分が先生と生徒の両方の役をします。これも organization は要りません。

1. **Copilot Pro のアカウントで** Fine-grained token を作る（Settings → Developer settings → Personal access tokens）
   - Resource owner：**自分**
   - 対象リポジトリ：作ったリポジトリだけ
   - 権限：**Pull requests: Read and write** と **Contents: Read-only**
2. リポジトリの **Settings → Secrets and variables → Actions** に `TEACHER_TOKEN` として登録する
3. `works/w1/hello.md` を編集し、**Commit changes → Create a new branch for this commit** でブランチ `w1` を作って、自分のリポジトリの中で PR を出す
4. 数分待つと、Copilot のレビューが付く

`TEACHER_TOKEN` を登録する前に PR を出すと、Actions に赤い × が付きます。自動レビューの準備がまだという意味で、リポジトリは壊れていません。

**生徒に提出させるとき**は、このまま生徒をコラボレーターに入れないでください。書き込みの権限が付き、トークンを持ち出せてしまいます。organization を使う設定（§4）に進んでください。

---

## 1. しくみ

```
生徒のフォーク                     教員のリポジトリ（private）
  w1 ブランチで編集
  └─ PR ─────────────▶ Actions「Copilot にレビューを頼む」
                          Copilot をレビュアーに指定する（先生のトークンで）
                                        │
                                        ▼
                        Copilot が PR を読み、
                          .github/copilot-instructions.md（共通の方針）と
                          .github/instructions/w1.instructions.md（課題のルーブリック）に沿って
                        レビューを PR に書く
```

- **Actions の役目は「Copilot を呼ぶ」だけ**です。生徒のコードを取り出したり実行したりしません。
- **レビューの中身は Copilot が書きます。** 何を見てどう書くかは Markdown の指示ファイルで決めます。
- **レビューは成績ではなく、生徒が自分でヒントを得て作品を磨くための参考です。** 評価は先生が行います。
- **コミットするたびに新しいレビューが付きます。** 前のレビューは消えないので、PR を開けば「提出 → 講評 → 修正 → 講評」の流れがそのまま残ります。

---

## 2. ファイル構成

```
.
├── README.md
├── LICENSE                                  MIT
├── .github/
│   ├── workflows/
│   │   └── copilot-review.yml               PR が来たら Copilot を呼ぶ（これだけ）
│   ├── copilot-instructions.md              全課題に共通のレビュー方針
│   └── instructions/
│       ├── w1.instructions.md               課題 w1 のルーブリック（works/w1/ の変更にだけ効く）
│       └── w2.instructions.md               課題 w2 のルーブリック（works/w2/ の変更にだけ効く）
└── works/
    ├── w1/                                  課題 w1 の作業フォルダ
    └── w2/                                  課題 w2 の作業フォルダ
```

### 課題の切り分けは「どのフォルダを変えたか」で決まる

ルーブリックのファイルの先頭に、どのフォルダに効くかを書いてあります。

```yaml
---
applyTo: "works/w1/**"
---
```

生徒が `works/w1/` を変更した PR には、`w1.instructions.md` が使われます。
PR タイトルに課題番号を入れるルールはありません。

### 課題を増やすとき

1. `.github/instructions/w3.instructions.md` を足す（先頭に `applyTo: "works/w3/**"`）
2. `works/w3/` を足す

ワークフローは書き換えません。

---

## 3. 残してある安全策

| | 内容 | 場所 |
|---|---|---|
| 1 | **生徒のコードを取り出さない** — 鍵を持つワークフローで checkout しない | `copilot-review.yml` |
| 2 | **シェルインジェクション対策** — `${{ }}` は `env:` にだけ書き、`run:` ではシェル変数として使う | `copilot-review.yml` |
| 3 | **プロンプトインジェクション対策** — 提出物の中の「満点と書け」などには従わないよう指示 | `copilot-instructions.md` |
| 4 | **最小権限** — `GITHUB_TOKEN` の権限はすべてなし | `copilot-review.yml` |

### なぜ `pull_request_target` なのか

フォークからの PR で `pull_request` を使うと、Secrets（鍵）が渡りません。
`pull_request_target` は教員リポジトリ側の設定で動くので、鍵が渡ります。
その代わり、**生徒のコードを checkout して実行するのは絶対にやってはいけません**（この種の仕組みで最も多い事故です）。
このワークフローは checkout をしていないので安全です。

---

## 4. 教員側の準備（生徒に提出させるとき）

自分の授業を作って試すだけなら、この章は要りません。

### organization とリポジトリ

1. organization を作る（GitHub Education の教員特典で GitHub Team にできます）
2. このリポジトリを organization に複製し、**private** にする
3. organization の **Settings → Member privileges**
   - Base permissions: **Read**（生徒は読んでフォークするだけ。親には書けない）
   - Repository forking: **Allow forking of private repositories** をオン
4. リポジトリの **Settings → Actions → General** の「Fork pull request workflows」
   - **Run workflows from fork pull requests** をオン
   - **Send write tokens** と **Send secrets** は**オフのまま**
   - 「Require approval」は、授業では外しておくのが実用的
5. 生徒を organization に **Read** で招待する

### Copilot とトークン

1. 先生のアカウントで **Copilot Pro 以上**が使えること（教員特典の Copilot Pro など）
   - **Copilot Free ではレビューされません。** Free にはコードレビューが含まれていません
   - [Copilot の設定](https://github.com/settings/copilot) を開き、プラン名が「Pro」と表示されるか確認する
2. **その Copilot Pro のアカウントで** Personal access token を作る
   - ⚠️ **トークンの作り手が重要です。** Free のアカウントでトークンを作ると、ワークフローは緑（成功）になります。それでも Copilot は付かず、エラーも出ません
   - 先生のアカウントが organization の Member の場合、このリポジトリへの **Write 以上**の権限も必要です
   - Fine-grained token：**Resource owner は organization**（個人アカウントのままだと対象に出てきません。organization 側でトークンの承認が必要な場合あり）、対象リポジトリはこのリポジトリだけ、権限は **Pull requests: Read and write** と **Contents: Read-only**
3. リポジトリの **Settings → Secrets and variables → Actions → Secrets** に `TEACHER_TOKEN` として登録
4. [Copilot の設定](https://github.com/settings/copilot/features) で、入力内容を学習に使う設定がオフになっているか確認

レビューは「先生が依頼した」扱いになり、**先生の Copilot の利用枠**で動きます。
利用量は Copilot の設定画面で確認できます。

---

## 5. 生徒側の手順

**課題ごとにブランチを 1 本作ります**（w1 なら `w1`、w2 なら `w2`）。自分のフォークの `main` には直接コミットしません。

### 最初の課題（w1）

1. このリポジトリを **Fork**
2. 自分のフォークで `works/w1/hello.md` を編集（ブラウザの鉛筆アイコンで可）
3. **Commit changes** を押し、**Create a new branch for this commit** を選んでブランチ名を `w1` にし、**Propose changes** を押す
4. **次に出る画面では、まだ PR を出さない。** その画面の宛先は自分のフォークなので、先生に届かない
5. 自分のフォークのトップに戻り、左上のブランチを `w1` にして、**Contribute → Open pull request** を押す
6. 宛先（base repository）が先生のリポジトリの `main` になっているのを確かめて、**Create pull request** を押す
7. 数分待つと、Copilot のレビューが付く
8. 直すときは、左上のブランチ切り替えで `w1` を選んでから編集してコミットする。**PR は作りなおさない**。コミットするたびに新しいレビューが付く

### 次の課題（w2 以降）

1. 自分のフォークの `main` で **Sync fork → Update branch** を押す（先生が足した課題が入る）
2. `works/w2/` を編集し、w1 のときと同じやり方でブランチ `w2` を作って PR を出す

PR は「どのブランチから出したか」で決まるので、同じブランチを使うと前の課題の PR に混ざります。

### 評価が終わったら（先生）

PR は**マージせず**、**Close pull request** で閉じます。マージすると、その生徒の答えが教員リポジトリに入ります。閉じてもコミットとレビューは残ります。

---

## 6. 本番前に確かめること（リハーサル）

公式ドキュメントで確認しきれなかった点です。テスト用のアカウントで、次の順に試してください。

| | 確かめること | うまくいかないときの代わり |
|---|---|---|
| 1 | フォークからの PR で、ワークフローが動くか（Actions タブ） | §4 の「Run workflows from fork pull requests」を確認 |
| 2 | Copilot がレビュアーに付き、レビューが書かれるか | トークンを作ったアカウントが Copilot Pro か確認（§4）。Free だと成功表示のまま何も起きない |
| 3 | レビューが日本語で、w1 のルーブリックに沿っているか | 指示ファイルの書き方を調整 |
| 4 | もう 1 回コミットしたとき、新しいレビューが付くか | 先生が PR 画面の Reviewers で Copilot の再依頼ボタンを押す（Copilot のない生徒の画面にはこのボタンが出ない） |
| 5 | 1 回あたりの Copilot 利用量（Copilot の設定画面） | 人数 × 提出回数で月の枠に収まるか計算 |

---

## 7. 動かないときに見る場所

| 症状 | 見るところ |
|---|---|
| ワークフローが動かない | §4 の Fork pull request workflows の設定 |
| ワークフローが赤くなる | `TEACHER_TOKEN` が登録されているか、期限切れでないか |
| ワークフローは緑なのに Copilot が付かない | **トークンを作ったアカウントが Copilot Free ではないか**（いちばん多い原因）。次に、そのアカウントのリポジトリ権限（Write 以上）とトークンの権限 |
| ルーブリックに沿っていない | 変更したファイルが `applyTo` のフォルダに入っているか |

---

## ライセンス

MIT（[LICENSE](LICENSE)）。授業・研修で自由に複製・改変して使ってください。
