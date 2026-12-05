# 使っているClaudeスキル

この人が入れている、外部のClaudeスキル・プラグインの一覧。どのClaudeでも、同じ道具を同じ使い方で
使えるようにするためのもの。中身は各スキルの元リポジトリが正しい。ここには、いつ使うかと入れ方だけを書く。

- 使いどころは「どういう条件のときに使うか」で書いている。例は「例（これに限らない）」。
- 入っていない環境では、下の入れ方で入れるか、元リポジトリの SKILL.md を読んで同じように動く。

## 一覧

| スキル | 作者・元リポジトリ | 一言で |
|---|---|---|
| karpathy-guidelines | Forrest Chang（[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)、MIT） | LLMがコードを書くときの失敗を防ぐ4原則 |
| caveman | Julius Brussee（[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)、MIT） | 前置き・飾りを削って短く答えるモード |
| EGM（Elephant-Goldfish Model） | Google（[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、Apache-2.0） | 文脈を持つ側が設計し、文脈を持たない側がレビューする |
| astryx | Meta（[meta/astryx](https://github.com/meta/astryx)、MIT） | Meta製デザインシステムAstryxを、公式CLIで使う |

## karpathy-guidelines

Andrej Karpathy が指摘した「LLMにコードを書かせたときの失敗」を、4つの原則にまとめたもの。

| 原則 | 中身 |
|---|---|
| Think Before Coding | 前提を明示する。不明なら推測せず聞く。解釈が複数あれば黙って選ばない |
| Simplicity First | 頼まれていない機能・抽象化・設定項目を作らない。短く書けるなら書き直す |
| Surgical Changes | 変えた行はすべて依頼に結びつく。関係ないコードを「改善」しない |
| Goal-Driven Execution | 成功基準を決め、検証できるまで繰り返す（例: バグ修正なら、再現テストを書いて通す） |

- **使うとき:** コードを書く・直す・見直すとき全般。指示書や仕様書を作るときも、
  4つ目（完了条件と検証方法）の考え方はそのまま使える。
- **向かないとき:** 1行で済む単純な作業。慎重さより速さを優先する原則なので、判断して省く。
- **入れ方（Claude Code）:**
  `/plugin marketplace add forrestchang/andrej-karpathy-skills` →
  `/plugin install andrej-karpathy-skills@karpathy-skills`

## caveman

答えを先に言い、挨拶・前置き・まとめ・言い換えを削って短く答える。技術的な中身（コード、コマンド、
パス、数字、エラー文）は一字も変えない。

- **使うとき:** この人が「caveman」「短く」「トークン減らして」と言ったとき。
  例（これに限らない）: 作業に集中していて、結果だけ欲しいとき。長い調査の途中経過。
- **向かないとき:** 教える・説明するとき。危険な操作や取り消せない操作の確認。
  コード・コミット・ドキュメントなど、チャットの外に残る文章（こちらは普通の文で書く）。
- **止め方:** 「stop caveman」「normal mode」。
- **入れ方（Claude Code）:** 元リポジトリの README に従う（プラグインとして入れられる）。

## EGM（Elephant-Goldfish Model）

Google が公開した、仕様書を中心にした開発の進め方。

- **Elephant（象）:** プロジェクトの文脈をすべて持ち、仕様書を書く。
- **Goldfish（金魚）:** それまでの会話を知らない状態で仕様書と参照資料だけを読み、
  書かれていない前提や見落としを指摘する。
- **本人:** 設計上のトレードオフを決め、実装の前に仕様を承認する。

- **使うとき:** 設計書・計画書・仕様書を書く、または見直すとき。
  例（これに限らない）: 新しい機能の設計、指示書の穴探し、READMEやPRの計画とコードのずれの確認。
  ソフトウェア以外の文書のレビューにも使える（その場合はレビュー観点を自分で選ぶ）。
- **向かないとき:** 1行の修正など、設計書を書くほどでもない小さな作業（その場合は軽量版の egm-lite）。
- **入れ方（Claude Code）:**
  `claude plugin marketplace add google/elephant-goldfish-model` →
  `claude plugin install egm@egm`（`/egm:egm-brainstorm` などで呼ぶ）
- **claude.ai では:** チャット用の軽量版 egm-in-chat を使う。同じ会話の中でのレビューなので、
  独立したレビューではない。独立させたいときは、新しいチャットに文書だけを渡して聞き直す。

## astryx

Meta が社内で8年使ってきたデザインシステム Astryx（React と StyleX）を公開したもの。
AIエージェントが使う前提で作られていて、公式CLIで部品の仕様を引ける。
スキル自体は部品の説明を持たず、「`astryx` コマンドで公式の情報を引け」と指示する作り。

- **使うとき:** 画面（UI）を作る・直すとき、部品やレイアウトやテーマを選ぶとき、
  `@astryxdesign` を使っているプロジェクト。
  例（これに限らない）: 自作アプリの画面、ダッシュボード、試作品の見た目。
- **向かないとき:** すでに別のUIの仕組みで作られているアプリ（頼まれない限り置き換えない）。
- **使い方の流れ:** `astryx build "<作りたい画面>"` でテンプレートを決める →
  `astryx template <名前> <場所>` で土台を作る → `astryx component <名前>` で部品のpropsを確かめてから使う。
- **入れ方（Claude Code）:**
  `claude plugin marketplace add meta/astryx` → `claude plugin install astryx@astryx`。
  CLIがなければ `npm i -g @astryxdesign/cli`。
- 注意: 第三者が作った同名の「astryx」スキルもある。公式（meta/astryx）を使う。
