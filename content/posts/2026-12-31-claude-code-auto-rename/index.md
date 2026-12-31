---
title: 'Claude Codeのセッション名を、modで自動で付けるようにした'
date: 2026-12-31T22:00:00+09:00
slug: claude-code-auto-rename-session
draft: true
# 検索結果に出る説明文。全角80〜120文字程度で書く。
# 未記入だと本文冒頭が自動で使われる（意図した要約にはならない）。
description: 'Claude Codeの/resumeで目的のセッションを見つけられるように、ブランチを作ったら作業内容とブランチ名をセッション名に付け、トーストで知らせるmodを作りました。指示文とフックで試した経緯も書いています。'
# 既存のカテゴリ名に揃える（例: 日記 / プログラミング / 音楽 / ライブ）
categories:
  - プログラミング
---

こんにちは、しののめです。

※この記事には、アフィリエイト広告のリンクが含まれています。

Claude Codeのセッションが増えてくると、`/resume`の一覧から目的のセッションを探すのが大変になります。  
そこで、ブランチを作ったら自動でセッションに名前を付け、付けた名前を画面に通知する仕組みを作りました。

最初から自動化したわけではなく、CLAUDE.mdに指示を書く、フックで促す、modで自動化する、と名前の付け方を3段階で変えています。  
今回はその流れを紹介します。

## TL;DR

- ブランチを作ったターンの終わりに、`<作業内容> (<ブランチ名>)`という名前をセッションに付けるmodを作った
- 作業内容は、会話の内容をもとにモデルに考えさせる
- 付けた名前はトースト（画面に数秒だけ出る通知）で知らせる
- エージェントに「`/rename`を提案して」と頼む方法は、指示文でもフックでもうまくいかなかった

たとえば、この記事の下書きを作ったセッションには、次の名前が付きました。

```text
セッション自動命名modのブログ記事執筆 (post/claude-code-auto-rename-session)
```

## きっかけ: セッションを見失った

10月に、途中でworktreeへ移ったセッションを見失いました。  
`/resume`の初期表示には、別のworktreeへ移ったセッションが出てきません。

探すだけなら標準機能でできます。  
`/resume`の画面で`Ctrl+W`を押すと同じリポジトリの全worktree、`Ctrl+A`を押すと全プロジェクトのセッションが表示されます。

ただ、一覧に出てきても、名前から作業内容が分からなければ見つけられません。  
そこで、セッションに分かりやすい名前を付けることにしました。

## 第1段階: CLAUDE.mdに指示を書く

Claude Codeでは、`/rename`でセッションに名前を付けられます。  
このときはエージェントがセッションに名前を付ける方法を見つけられなかったので、エージェントが`/rename`を提案し、自分がそれを打つ運用にしました。  
CLAUDE.mdに「ブランチを作った直後に`/rename <ブランチ名>`を提案する」と書いただけです。

数日使ってみると、`fix/jp-doc-review-html-lint`のようなブランチ名だけでは、一覧で見ても何の作業か分かりませんでした。  
そこで、提案する形を`/rename <作業内容> (<ブランチ名>)`に変え、作業内容は日本語で書かせることにしました。

しかし、エージェントが`/rename`を提案しないことがありました。  
11月に会話記録を集計してみると、ブランチを作ったセッションのうち、その後の応答に`/rename`が出てきた割合はこうなっていました。

| 月 | ブランチを作ったセッション | `/rename`が出たセッション |
|---|---|---|
| 10月 | 22 | 13（59%） |
| 11月（18日まで） | 35 | 24（69%） |

指示を書いた後の11月でも、約3割のセッションで提案が漏れています。  
なお、10月分には指示を書く前のセッションも混ざっています。

## 第2段階: フックで提案を促す

次に、Claude Codeのフックを使いました。  
フックは、ツールの実行前後などの決まったタイミングでコマンドを動かせる機能です。

ツールの実行後に動く`PostToolUse`で`git switch -c`などを検知し、「`/rename`を提案して」という文をエージェントに渡すようにしました。

```python
# コマンドの先頭か、区切りの直後にある git だけを見る
BRANCH_CREATING = re.compile(
    r"(?:^|[;&|\n(])\s*git\s+(?:-C\s+\S+\s+)?"
    r"(?:switch\s+(?:-c|-C|--create|--force-create)\b"
    r"|checkout\s+(?:-b|-B)\b"
    r"|worktree\s+add\b)"
)
```

それでも、名前の付け忘れは続きました。  
提案が出ないことがあり、出ても長い応答に埋もれて自分が気づかないこともあったからです。  
このときは割合を測り直していないので、フックでどれだけ改善したかは分かりません。

この方法で名前が付くには、次の2つが両方とも必要です。

1. エージェントが提案を書く
2. 自分がそれに気づいて`/rename`を打つ

フックで促せるのは1だけです。  
提案が必ず出るようになっても、2の打ち忘れは残ります。

## 第3段階: modで自動化する

提案をやめて、名前を付けるところまで自動にしました。使ったのはClaude Codeのmodです。

modは、Claude Codeの見た目や動作を変えられるプラグインです。  
設定ファイルに書くフックが外部のコマンドなどを呼び出すのに対し、modはJavaScriptやTypeScriptの関数としてClaude Codeの中で動きます。  
ドキュメントによると、ターミナルではv2.1.287以降で使えます。

{{< blogcard "https://code.claude.com/docs/en/plugins/mods" >}}

### 比べた方法

| 方法 | 採用しなかった理由 |
|---|---|
| modで提案を目立たせる（帯やボタン） | 見落としは減るが、押す手間と押し忘れが残る |
| `UserPromptSubmit`フックの`sessionTitle`で付ける | 自分が次の発言をするまで名前が付かない。作業内容はエージェントに作業の途中で書かせるので、エージェントの書き忘れも残る |

### 処理の流れ

```text
Claudeが git switch -c などを実行する
  ↓ tool.call で検知し、ブランチ名を控える
ターンが終わる
  ↓ turn.complete で検知する
会話を引き継いだモデルに、作業内容を1行で書かせる（$.model.fork）
  ↓
/rename を実行する（$.command.run）
  ↓
付けた名前をトーストで知らせる（$.ui.toast）
```

### 最小版のコード

実際に使っているmodから、中心の処理だけを抜き出して短くしたコードです。  
ファイルは3つです。

```text
mini-rename/
├── .claude-plugin/
│   └── plugin.json
└── hooks/
    ├── hooks.json
    └── register.js
```

`.claude-plugin/plugin.json`:

```json
{ "name": "mini-rename", "version": "0.1.0", "description": "ブランチを作ったらセッションに名前を付ける" }
```

`hooks/hooks.json`:

```json
{ "modules": ["./register.js"] }
```

`hooks/register.js`:

```js
const PROMPT =
  'この会話で進めている作業の内容を、25文字以内の体言止めの日本語で、1行だけ返してください。'

let branch

async function rename($, name) {
  const reply = await $.model.fork({ prompt: PROMPT })
  if (!reply.isAnswered) {
    $.ui.toast(`セッション名を作れませんでした。/rename で付けてください（${name}）`)
    return
  }
  const title = `${reply.text.trim()} (${name})`
  await $.command.run({ command: 'rename', args: title })
  $.ui.toast(`セッション名を付けました: ${title}`)
}

export function register(on) {
  // ブランチを作るコマンドが成功したら、名前を控える
  on('tool.call', { tool: 'Bash' }, async ($, e, next) => {
    const ran = await next(e)
    const created = e.command.match(/git (?:switch -c|checkout -b) ([\w./-]+)/)
    if (created && !ran.deny && !ran.isError) branch = created[1]
    return ran
  })

  // ターンが終わったら、タイマー経由で名前を付ける
  on('turn.complete', async ($, e, next) => {
    const done = await next(e)
    if (branch === undefined) return done
    const name = branch
    branch = undefined
    await $.clock.after(300, () => rename($, name))
    return done
  })
}
```

`/rename`はターンが終わらないと動かないので、`turn.complete`の中で直接呼ばず、`$.clock.after`で少し後に実行しています。

次のコマンドで、検証と起動ができます。

```bash
# 構成とコードを検証する
claude plugin validate ./mini-rename

# このmodを読み込んで起動する
claude --plugin-dir ./mini-rename
```

最小版については、上の検証コマンドと、Claude Codeの応答を模したテストが通ることまで確かめています。  
普段使っているのは、次に書く対策を入れた版です。

## 作ってみて直したところ

### トーストは3行ほどで切れる

最初は、名前が変わったことが分かるように「前の名前 → 新しい名前」と表示していました。  
ところが、実際のトーストは3行ほどで切れてしまい、肝心の新しい名前が最後まで読めませんでした。  
今は新しい名前だけを出しています。

```text
セッション名を付けました: <作業内容> (<ブランチ名>)
```

名前を作れなかったときも、手で`/rename`するようトーストで知らせます。

### 自分で付けた名前は上書きしない

自分で`/rename`した名前まで変えられると困ります。  
そこで、modが付けた名前を会話と一緒に保存し、今の名前が保存した名前と違えば、人が付けたものとみなして変えないようにしました。

modが付けた名前であれば、同じセッションで次のブランチを作ったときに、modが名前を付け直します。

### 別のセッションに名前を付けない

ブランチを作ったターンを中断して`/resume`で別の会話に移ると、移った先の会話に名前が付いてしまう問題がありました。  
今は、ブランチを作ったときのセッションIDをmodが控えておき、名前を付ける直前に、開いている会話がそのセッションと同じかどうかを確かめています。  
違っていれば、名前を付けずに終わります。

### ブランチを作るコマンドを正しく見分ける

一番細かい対応が必要だったのがここです。

- `git switch --no-track -c feat/a origin/main`のように、オプションが挟まる形も拾う
- コミットメッセージやヒアドキュメントの中に書かれた`git switch -c`は拾わない
- `git switch -c feat/a | tail`のように書くと、同じ名前のブランチがあって失敗しても終了コードが0になる。そのため、gitの出力も見て、ブランチを作れたかどうかを判定する

最小版の正規表現は、こうした形に対応していません。

## modが動いていないことに気づけるようにする

自動化すると、今度は動いていないことに気づきにくくなります。  
modが読み込まれていなければ、名前も付かず、トーストも出ません。

そこで、画面下のステータスラインにも印を出すようにしました。  
`main`と`master`以外のブランチにいるとき、セッション名に今のブランチ名が入っていなければ`📌⚠`と表示します。

```text
📌⚠ 名前なし
```

最初は、名前が付いているセッションだけを、印を出す対象にしていました。  
これでは、modが読み込まれず名前が一度も付かなかったときに気づけないので、名前がないセッションにも印を出すように直しています。

## まだ残っている制限

- 名前を1つ付けるごとに、モデルを1回呼び出す。1回あたりの費用は測っていない
- 既存のブランチへ移っただけのときは名前が変わらず、`📌⚠`が出る
- `git branch X && git switch X`のように、ブランチの作成と移動を2つのコマンドに分けると検知できない
- 付いた名前が作業内容に合っているかは確かめていない。合わなければ自分で`/rename`する

## おわりに

今回の変更を並べると、こうなります。

| 段階 | 方法 | 残った問題 |
|---|---|---|
| 1 | CLAUDE.mdに指示を書く | エージェントが提案を忘れる |
| 2 | フックで提案を促す | 提案が出ないことがあり、出ても自分が見落とす |
| 3 | modで名前を自動で付ける | 動いていないと気づきにくいので、印を出して補う |

「エージェントに提案させて、自分が実行する」という形では、エージェントと自分のどちらかが忘れると名前が付きません。  
毎回同じことをするだけなら、提案を挟まず、自動で実行するほうが確実だと感じました。

コードの全体は、個人の設定リポジトリに置いています。

{{< blogcard "https://github.com/Shinogasa/my-claude-code-settings/tree/main/mods/auto-rename" >}}

## 関連する書籍

記事で触れた内容に関連する書籍を、出版社の目次をもとに選びました。  
modの作り方そのものを扱う本ではありません。

CLAUDE.md、フック、プラグイン、セッション管理の基本を知りたい方向けです。

<!-- START MoshimoAffiliateEasyLink -->
<script type="text/javascript">
(function(b,c,f,g,a,d,e){b.MoshimoAffiliateObject=a;
b[a]=b[a]||function(){arguments.currentScript=c.currentScript
||c.scripts[c.scripts.length-2];(b[a].q=b[a].q||[]).push(arguments)};
c.getElementById(a)||(d=c.createElement(f),d.src=g,
d.id=a,e=c.getElementsByTagName("body")[0],e.appendChild(d))})
(window,document,"script","//dn.msmstatic.com/site/cardlink/bundle.js?20220329","msmaflink");
msmaflink({"n":"Claude Code実践入門［生成AI深掘りガイド］","b":"","t":"","d":"https:\/\/m.media-amazon.com","c_p":"","p":["\/images\/I\/51RJkq3Ra4L._SL500_.jpg"],"u":{"u":"https:\/\/www.amazon.co.jp\/dp\/B0H1M3D1BX","t":"amazon","r_v":""},"v":"2.1","b_l":[{"id":1,"u_tx":"Amazonで見る","u_bc":"#f79256","u_url":"https:\/\/www.amazon.co.jp\/dp\/B0H1M3D1BX","a_id":1052536,"p_id":170,"pl_id":27060,"pc_id":185,"s_n":"amazon","u_so":1},{"id":2,"u_tx":"楽天市場で見る","u_bc":"#f76956","u_url":"https:\/\/search.rakuten.co.jp\/search\/mall\/Claude%20Code%E5%AE%9F%E8%B7%B5%E5%85%A5%E9%96%80%EF%BC%BB%E7%94%9F%E6%88%90AI%E6%B7%B1%E6%8E%98%E3%82%8A%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%BD\/","a_id":1052522,"p_id":54,"pl_id":27059,"pc_id":54,"s_n":"rakuten","u_so":2},{"id":3,"u_tx":"Yahoo!ショッピングで見る","u_bc":"#66a7ff","u_url":"https:\/\/shopping.yahoo.co.jp\/search?first=1\u0026p=Claude%20Code%E5%AE%9F%E8%B7%B5%E5%85%A5%E9%96%80%EF%BC%BB%E7%94%9F%E6%88%90AI%E6%B7%B1%E6%8E%98%E3%82%8A%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%BD","a_id":1052554,"p_id":1225,"pl_id":27061,"pc_id":1925,"s_n":"yahoo","u_so":3}],"eid":"pG6th","s":"s"});
</script>
<div id="msmaflink-pG6th">リンク</div>
<!-- MoshimoAffiliateEasyLink END -->

フックとプラグインに、それぞれ1章を割いている本です。

<!-- START MoshimoAffiliateEasyLink -->
<script type="text/javascript">
(function(b,c,f,g,a,d,e){b.MoshimoAffiliateObject=a;
b[a]=b[a]||function(){arguments.currentScript=c.currentScript
||c.scripts[c.scripts.length-2];(b[a].q=b[a].q||[]).push(arguments)};
c.getElementById(a)||(d=c.createElement(f),d.src=g,
d.id=a,e=c.getElementsByTagName("body")[0],e.appendChild(d))})
(window,document,"script","//dn.msmstatic.com/site/cardlink/bundle.js?20220329","msmaflink");
msmaflink({"n":"完全解説！Claude Codeテクニック集 (技術の泉)","b":"","t":"","d":"https:\/\/m.media-amazon.com","c_p":"","p":["\/images\/I\/51y7U-eTSFL._SL500_.jpg"],"u":{"u":"https:\/\/www.amazon.co.jp\/dp\/B0GZ6MRWSG","t":"amazon","r_v":""},"v":"2.1","b_l":[{"id":1,"u_tx":"Amazonで見る","u_bc":"#f79256","u_url":"https:\/\/www.amazon.co.jp\/dp\/B0GZ6MRWSG","a_id":1052536,"p_id":170,"pl_id":27060,"pc_id":185,"s_n":"amazon","u_so":1},{"id":2,"u_tx":"楽天市場で見る","u_bc":"#f76956","u_url":"https:\/\/search.rakuten.co.jp\/search\/mall\/%E5%AE%8C%E5%85%A8%E8%A7%A3%E8%AA%AC%EF%BC%81Claude%20Code%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF%E9%9B%86%20(%E6%8A%80%E8%A1%93%E3%81%AE%E6%B3%89)\/","a_id":1052522,"p_id":54,"pl_id":27059,"pc_id":54,"s_n":"rakuten","u_so":2},{"id":3,"u_tx":"Yahoo!ショッピングで見る","u_bc":"#66a7ff","u_url":"https:\/\/shopping.yahoo.co.jp\/search?first=1\u0026p=%E5%AE%8C%E5%85%A8%E8%A7%A3%E8%AA%AC%EF%BC%81Claude%20Code%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF%E9%9B%86%20(%E6%8A%80%E8%A1%93%E3%81%AE%E6%B3%89)","a_id":1052554,"p_id":1225,"pl_id":27061,"pc_id":1925,"s_n":"yahoo","u_so":3}],"eid":"ZGCqL","s":"s"});
</script>
<div id="msmaflink-ZGCqL">リンク</div>
<!-- MoshimoAffiliateEasyLink END -->

modはTypeScriptでも書けます。TypeScriptを基礎から学びたい方向けです。

<!-- START MoshimoAffiliateEasyLink -->
<script type="text/javascript">
(function(b,c,f,g,a,d,e){b.MoshimoAffiliateObject=a;
b[a]=b[a]||function(){arguments.currentScript=c.currentScript
||c.scripts[c.scripts.length-2];(b[a].q=b[a].q||[]).push(arguments)};
c.getElementById(a)||(d=c.createElement(f),d.src=g,
d.id=a,e=c.getElementsByTagName("body")[0],e.appendChild(d))})
(window,document,"script","//dn.msmstatic.com/site/cardlink/bundle.js?20220329","msmaflink");
msmaflink({"n":"プロを目指す人のためのTypeScript入門　安全なコードの書き方から高度な型の使い方まで Software Design plus","b":"","t":"","d":"https:\/\/m.media-amazon.com","c_p":"","p":["\/images\/I\/51BhhfT6IyL._SL500_.jpg"],"u":{"u":"https:\/\/www.amazon.co.jp\/dp\/B09Y527YPV","t":"amazon","r_v":""},"v":"2.1","b_l":[{"id":1,"u_tx":"Amazonで見る","u_bc":"#f79256","u_url":"https:\/\/www.amazon.co.jp\/dp\/B09Y527YPV","a_id":1052536,"p_id":170,"pl_id":27060,"pc_id":185,"s_n":"amazon","u_so":1},{"id":2,"u_tx":"楽天市場で見る","u_bc":"#f76956","u_url":"https:\/\/search.rakuten.co.jp\/search\/mall\/%E3%83%97%E3%83%AD%E3%82%92%E7%9B%AE%E6%8C%87%E3%81%99%E4%BA%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AETypeScript%E5%85%A5%E9%96%80%E3%80%80%E5%AE%89%E5%85%A8%E3%81%AA%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9%E3%81%8B%E3%82%89%E9%AB%98%E5%BA%A6%E3%81%AA%E5%9E%8B%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%BE%E3%81%A7%20Software%20Design%20plus\/","a_id":1052522,"p_id":54,"pl_id":27059,"pc_id":54,"s_n":"rakuten","u_so":2},{"id":3,"u_tx":"Yahoo!ショッピングで見る","u_bc":"#66a7ff","u_url":"https:\/\/shopping.yahoo.co.jp\/search?first=1\u0026p=%E3%83%97%E3%83%AD%E3%82%92%E7%9B%AE%E6%8C%87%E3%81%99%E4%BA%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AETypeScript%E5%85%A5%E9%96%80%E3%80%80%E5%AE%89%E5%85%A8%E3%81%AA%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9%E3%81%8B%E3%82%89%E9%AB%98%E5%BA%A6%E3%81%AA%E5%9E%8B%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%BE%E3%81%A7%20Software%20Design%20plus","a_id":1052554,"p_id":1225,"pl_id":27061,"pc_id":1925,"s_n":"yahoo","u_so":3}],"eid":"1FudT","s":"s"});
</script>
<div id="msmaflink-1FudT">リンク</div>
<!-- MoshimoAffiliateEasyLink END -->

## 参考

- [Mods（Claude Code Docs）](https://code.claude.com/docs/en/plugins/mods)
- [Sessions（Claude Code Docs）](https://code.claude.com/docs/en/sessions)
- [Hooks reference（Claude Code Docs）](https://code.claude.com/docs/en/hooks)

動作を確認した環境は、macOSのClaude Code v2.1.358です。

それでは。
