# 中根ラボのスキル集（Claude デスクトップ用）

このページは、ゼミで使うスキルの入れ方と選び方をまとめた案内です。  
スキルは **Claude デスクトップ** に入れて使います。Cursor や Claude Code には入れません。

## 最初に守ること

1. GitHub の **Code → Download ZIP**（リポジトリ全体）は使わない。
2. 下の表から、**使うスキルの ZIP を1つだけ**取る。
3. ZIP は **解凍しない**。そのまま Claude デスクトップに上げる。

Claude デスクトップは、スキル1つ分の ZIP を受け取る前提です。複数のスキルが入った ZIP は失敗します。

## どのスキルを使うか

| やりたいこと | 使うスキル | 個別 ZIP |
|---|---|---|
| 論文1本を読んで、ゼミで発表する準備 | [`paper-kodoku-prep`](paper-kodoku-prep/) | [paper-kodoku-prep.zip](https://github.com/nakane-labo/Skill/releases/latest/download/paper-kodoku-prep.zip) |
| 本の1章を読んで、輪読の発表準備。聞く側の準備も | [`booksection-rindoku-prep`](booksection-rindoku-prep/) | [booksection-rindoku-prep.zip](https://github.com/nakane-labo/Skill/releases/latest/download/booksection-rindoku-prep.zip) |
| 講義の感想シートを、自分の言葉で書く | [`lecture-reaction-sheet`](lecture-reaction-sheet/) | [lecture-reaction-sheet.zip](https://github.com/nakane-labo/Skill/releases/latest/download/lecture-reaction-sheet.zip) |
| 論文3本を比べて卒論を書く | [`meta-sotsuron`](meta-sotsuron/) | [meta-sotsuron.zip](https://github.com/nakane-labo/Skill/releases/latest/download/meta-sotsuron.zip) |
| 研究・論文執筆・査読の進め方 | [`academic-research-skills-nakanelabo`](academic-research-skills-nakanelabo/) | [academic-research-skills-nakanelabo.zip](https://github.com/nakane-labo/Skill/releases/latest/download/academic-research-skills-nakanelabo.zip) |

迷ったときの目安：

- 雑誌や学会の **論文 PDF が1本** → `paper-kodoku-prep`
- 書籍やテキストの **第○章** → `booksection-rindoku-prep`
- 論集の章でも、本の一部として渡されたら `booksection-rindoku-prep`

## 購読準備の2スキルでできること

`paper-kodoku-prep` と `booksection-rindoku-prep` は、AI に要約だけもらって終わらないためのガイドです。

共通の進め方：

- 要約やスライドは、対話の前には出さない
- STEP 0〜7 を **1ステップずつ** 進める
- 本文や図表に戻らないと答えられない選択式クイズを出す
- 途中で止めたら **進捗メモ** を出し、別の日に「続きから」で再開できる
- 最後に発表用スライド（.pptx）を作り、自分で説明できるか確認する
- 最後に「あなたの名前で発表するので、理解できていない言葉は載せられない」と聞かれる
- 「要約だけ」「スライドだけ」と言われても完成品は渡さず、**短い版**（目安30分）の対話から始める
- 1〜2回生が自由記述で詰まったときは、語句の断片から自分で組み立てる補助をする

| | 論文の購読準備 | 本の輪読準備 |
|---|---|---|
| 対象 | 論文1本（量的・質的・混合・レビュー／理論・英語） | 本の1章（モノグラフ／論集／理論書・古典／教科書） |
| 時間の目安 | 通常1〜2時間、短い版は約30分 | 担当は通常1〜2時間、短い版は約30分。聞く側は15〜30分 |
| このスキルだけの機能 | 英語論文モード、論文タイプ別の問い | 聞き手モード、章と章のつながり、目次マップ |
| 詳しい説明 | [paper-kodoku-prep/README.md](paper-kodoku-prep/README.md) | [booksection-rindoku-prep/README.md](booksection-rindoku-prep/README.md) |

聞き手モードでも、完成した要約や質問リストは先に渡しません。質問は学生が1つずつ作ります。

## Claude デスクトップへの入れ方

### 1. 準備

1. Claude デスクトップを開く
2. **Settings → Capabilities** で **Code execution and file creation** をオンにする  
   スキルを動かすのに必要です。オフだとスキルが使えません。スライドの .pptx を作るときにも使います。
3. 左の **Customize → Skills** が開けることを確認する（見えないときは、手順2の設定がオフです）

公式の手順は [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) です。

### 2. ZIP を取る

上の表の「個別 ZIP」をクリックします。ファイル名は `paper-kodoku-prep.zip` のように、スキル名1つです。

### 3. アップロードする

1. **Customize → Skills**
2. **+** → **Create skill** → **Upload a skill**
3. ダウンロードした ZIP を選ぶ（解凍しない）
4. 一覧に出たらスイッチをオンにする

ZIP の中は `paper-kodoku-prep/SKILL.md` のように、スキル名のフォルダが入っています。解凍して中身だけを再圧縮すると失敗します。

### 4. 使ってみる

新しいチャットを開き、論文 PDF や章の PDF を添付して、例えば次のように頼みます。

- 「この論文の購読の準備をしたい」
- 「第3章の輪読準備をしたい」
- 「感想シートを書きたい」
- 「卒論をメタアナリシスで書きたい」

スキルが動かないときは、Customize → Skills でオンになっているかを見てください。

## ほかのスキル

- **感想シート**（`lecture-reaction-sheet`）：講義資料をもとに、理解できたかを確認してから、学生自身が感想を書きます。完成した感想文は安易に渡しません。詳しくは [lecture-reaction-sheet/README.md](lecture-reaction-sheet/README.md)。
- **卒論ナビ**（`meta-sotsuron`）：従属変数が同じ論文3本を比べる卒論を、問いの設定から Word 原稿の確認まで案内します。詳しくは [meta-sotsuron/README.md](meta-sotsuron/README.md)。
- **学術スキル**（`academic-research-skills-nakanelabo`）：調査、執筆、査読、一連の研究の進め方をまとめたセットです。

## 管理者向け

- 購読準備の2スキルの版は 2026-12-19。正本はこの GitHub リポジトリです。
- 学生に配る ZIP は、このリポジトリの内容で作り直したものだけを使います。
- 旧名：`ronbun-kodoku-prep` は `paper-kodoku-prep`。学術スキルの旧リポジトリは `academic-research-skills-nakanelabo` で、内容は本リポジトリに統合済みです。
