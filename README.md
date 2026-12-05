# thinking-pack

ある個人の「考え方」と「集めた知見」を、どのClaudeからでも検索して使えるように置いた公開リポジトリ。
非公開の作業用リポジトリから自動で作られる（ここを直接編集しない）。

## Claudeへ: このリポジトリの使い方

1. 最初に [CORE.md](CORE.md) を読む。考え方の核と、この人への手伝い方（頼み方のルール）が書いてある。
2. 相談の内容に関係するものを、下の目次やリポジトリ内検索で探して読む。
3. 出典の段階に注意する。**quote**（原文どおり）、**paraphrase**（言い換え・要検証）、
   **動画要約**（AIによる要約）。本人の文章も n=1 の仮説で、検証済みではない。
4. この人が新しい考えを話したら、`thoughts/` と同じ形（本人の言葉／整理）で持ち帰りメモを作って渡す。
   職場の情報は混ぜない。

## 目次

| 場所 | 中身 |
|---|---|
| [CORE.md](CORE.md) | 考え方の核、頼み方、最近の考え、原則集 |
| [thoughts/](thoughts/) | 本人の考え（1つの考えにつき1ファイル、日付つき） |
| [principles.md](principles.md) | 思考法の研究（本のケーススタディ）から出た原則 |
| [hypotheses.md](hypotheses.md) | 思考法の仮説の一覧 |
| [learning-principles.md](learning-principles.md) | 学習・振り返りの原則 |
| [skills.md](skills.md) | 使っているClaudeスキル（karpathy-guidelines・caveman・EGM・astryx）の使いどころと入れ方 |
| [fprl/FPRL.md](fprl/FPRL.md) | FPRL（学習のモデル）理論の全文 |
| [fprl/2026-03-28_discussion-memo.md](fprl/2026-03-28_discussion-memo.md) | FPRLの議論メモ（定義の厳密化・転移・未解決の課題） |
| [fprl/fprl-questions-refined.csv](fprl/fprl-questions-refined.csv) | FPRLで見る力の質問票（20軸×場面×5段階） |
| [fprl/education-design-system.md](fprl/education-design-system.md) | FPRL教育設計システム（変容型・積み上げ型の設計シートとAI用指示文、失敗の強度設計） |
| [sources/videos/](sources/videos/) | 動画の要約 |
| [sources/my-articles/](sources/my-articles/) | 本人のnote記事 |
| [sources/manga/](sources/manga/) | 漫画の読み解き |
| [sources/quotes/](sources/quotes/) | 先人の言葉（出典つき。例: 吉田松陰） |
| [sources/research/](sources/research/) | 調べもの（先行研究・事例の調査メモ） |
| [prompts/](prompts/) | そのまま使える指示文（例: AI聞き取り） |

### 考え（thoughts）

| 題 |
|---|
| [ポイントは違和感と客観視](thoughts/2026-09-24_discomfort-and-self-observation.md) |
| [一つずつは無害でも、並ぶと裏の意味が見える](thoughts/2026-09-24_hidden-meaning-in-combination.md) |
| [自分の書いたものは、根拠ではない](thoughts/2026-09-24_own-writing-is-not-evidence.md) |
| [真意は、質問の積み重ねから読む](thoughts/2026-09-24_read-intent-from-question-history.md) |
| [1割は自分を疑う](thoughts/2026-09-24_ten-percent-doubt.md) |
| [AIは使い倒す](thoughts/2026-09-24_use-ai-to-the-fullest.md) |
| [悪いFPRLのショートカットもある](thoughts/2026-09-26_bad-shortcuts-exist.md) |
| [指摘は「で、何？」に答えられないと意味がない](thoughts/2026-09-26_critique-must-change-action.md) |
| [聞き出すときは「一番困った件」か「場面の設定」から入る](thoughts/2026-09-26_elicit-from-hardest-case-or-scene.md) |
| [新人も情報の宝庫](thoughts/2026-09-26_newcomers-are-a-source.md) |
| [今の時点で価値がなければ、自分の作ったものに固執しない](thoughts/2026-09-26_no-attachment-to-own-work.md) |
| [仕事で得た型を、一般にも当てはまらないかと純化していく](thoughts/2026-09-26_purify-from-work-to-general.md) |
| [思い出してもらうには、具体的な場面を指定する](thoughts/2026-09-26_recall-needs-concrete-episode.md) |
| [チームのAIのつまずきを集めて、対策をスキルにして配る](thoughts/2026-09-26_team-ai-stumbles-become-skills.md) |
| [テーマ決めは「なんで」と「どうする」を突き詰める](thoughts/2026-09-26_theme-needs-why-and-how.md) |
| [統合理論を一つ深く理解すると、世の中の理がある程度インストールされるのではないか](thoughts/2026-09-26_unifying-theory-installs-principles.md) |
| [一番大事なのは、貯めた情報を何に使うか](thoughts/2026-09-26_use-decides-what-to-store.md) |
| [言語化しないと、判断も共有もできない](thoughts/2026-09-26_verbalize-to-judge-and-share.md) |
| [使いどころを1つに絞って書くと、AIはそれしか使わない](thoughts/2026-09-27_ai-reads-examples-as-limits.md) |
| [残業を、今の業務を終わらせるためではなく、改善の視点で見直すために使う](thoughts/2026-09-28_overtime-for-improvement.md) |
| [改善は管理しにくいが、だからこそ成長につながる](thoughts/2026-09-29_improvement-is-hard-to-manage-but-grows-people.md) |
| [AI時代のインセンティブ設計は、自分のクビに直結する](thoughts/2026-09-29_incentive-design-and-job-security.md) |
| [テーマを決めるより、リーダーが仮説を持って小さく試す](thoughts/2026-09-29_small-tests-over-themes.md) |
| [自動化のルールは、手本の真似より基本に忠実に作る](thoughts/2026-10-09_rules-from-fundamentals-not-imitation.md) |
| [AI活用の推進は、改善を完成させる時間ではなく、始めるきっかけの30分から](thoughts/2026-10-13_ai-adoption-starts-with-30-minutes.md) |
| [スキルは実際に作って試し、うまくいったら専用のリポジトリにして配る](thoughts/2026-10-25_build-first-then-package.md) |
| [区切りは、変化の大きさではなく、目的の単位（操作）で決める](thoughts/2026-11-13_cut-at-operations-not-big-changes.md) |

### 動画の要約（Motocrab）

| 題 |
|---|
| [人はどう「学ぶこと」を学ぶのか｜なぜ何をやらせても上達が速い人がいるのか](sources/videos/motocrab/17w49_VzkGc.md) |
| [文明は抽象化でできている【世界からムダを消す思考法】](sources/videos/motocrab/6y6j27tR1VM.md) |
| [覚醒の科学｜最高のパフォーマンスを自分でつくる方法](sources/videos/motocrab/8bocIcfox5I.md) |
| [AIが出した結論を覚えただけで賢くなった気でいないか｜借り物の知性の構造](sources/videos/motocrab/8uy-fpEDkXY.md) |
| [成功体験は、人をバカにする【過去の正解が未来の失敗になる理由】](sources/videos/motocrab/AtrFAw_mRrE.md) |
| [「自分で考える」の前にやるべきこと｜巨人の肩に乗るという思考法](sources/videos/motocrab/C2lRzS6kaSk.md) |
| [あなたの考えは、どこまで言葉に支配されているのか｜言語と思考の構造](sources/videos/motocrab/ElYS7E2mByM.md) |
| [AIは間違う以上に確信を増やしている｜誤答より危険な認知の変化](sources/videos/motocrab/FqS7ops_ojc.md) |
| [なぜ人は自分の間違いに気づけないのか【認知バイアスがつくる「正しさ」の錯覚】](sources/videos/motocrab/Op71221t86s.md) |
| [スタンフォード監獄実験の“もう一つの結論” ― BBC監獄実験でわかる正しさの怖さ](sources/videos/motocrab/QZdJfVKTVCc.md) |
| [成功法則より失敗法則を知った方がいい｜なぜ成功は再現しにくく、失敗は似た形をとるのか](sources/videos/motocrab/Z6B9XQ-krDI.md) |
| [あるもので始め、動きながら作る思考法【エフェクチュエーション】](sources/videos/motocrab/Z8rnCT0C_d8.md) |
| [なぜ人は「抽象」を愛しにくいのか｜バラバラな知識をつなぐ「抽象化」の力](sources/videos/motocrab/_ZkmMYGhDlI.md) |
| [なぜ違う分野を学ぶ人ほど独自の発想が生まれるのか｜発想力を生む、異分野知識の接続](sources/videos/motocrab/lnrDW0lKf6c.md) |

ほかの動画: [sources/videos/misc-videos.md](sources/videos/misc-videos.md)

### 本人のnote記事

| 題 |
|---|
| [守破離の裏側にある"認知の構造"とは──FPRLで読み解く成長が止まる理由](sources/my-articles/n0048cb86f958.md) |
| [AIに奪われない違和感センサーを磨く──FPRLモデルとは何か](sources/my-articles/n048e7a0764c7.md) |
| [認識が世界を作る——幸福とは何かを構造から考える](sources/my-articles/n25269206bd99.md) |
| [違和感に振り回されないために──回しすぎず、止めすぎず。FPRLを整えるという視点](sources/my-articles/n463f0a0964f2.md) |
| [なぜ、あの人は変われなかったのか。16年の現場観察で見えた「成長の設計図」](sources/my-articles/n7c5fd88cd7a0.md) |
| [同じ努力を続けているのに、なぜ成長が止まるのか①](sources/my-articles/n7e169af12182.md) |
| [新卒一年生、投資か自己研鑽か。答えを出す前に知っておくべきこと](sources/my-articles/n8e733391ecec.md) |
| [AIを信頼しすぎた組織が、静かに崩壊する理由─「賢さ」より、“壊れにくさ”が価値になる時代](sources/my-articles/n90bd4ad619a7.md) |
| [なぜベテランの技は伝わらないのか──「暗黙知」に対応できる組織をどう作るか](sources/my-articles/n9eca8b8cfc03.md) |
| [家庭の小さな衝突が教えてくれた「避ければいい」という設計思想](sources/my-articles/nbf1c855d0322.md) |
| [人は手取りが増えれば、本当に結婚するのか？──「動かなくていい合理性」が社会を止めている](sources/my-articles/nd03d50348684.md) |
| [同じ努力を続けているのに、なぜ成長が止まるのか②](sources/my-articles/ndbee07bcfb5d.md) |
| [成長が止まる本当の理由──努力の“当たり率”を上げるFPRL実践法](sources/my-articles/nf2f7c7c98a4d.md) |
