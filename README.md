# small-data-ml

藤原幸一著『スモールデータ解析と機械学習』（オーム社）の輪読会・勉強会用リポジトリです。

**Small Data Analysis and Machine Learning**  
(Koichi Fujiwara, Ohmsha / 藤原幸一、オーム社)

- 参考: https://www.ohmsha.co.jp/book/9784274227783/

スライド・ノート・実装コードを公開予定です。**現時点では README のみ。**


教科書本文や出版社配布物の転載は行いません。掲載するのは、著作権に触れない範囲の個人的な補足・実装のみです（下記参照）。

---

## 日本語

### 概要

藤原幸一著『スモールデータ解析と機械学習』（オーム社）の輪読会・勉強会用リポジトリです。 スライドや実装コードは順次追加予定です。

### 掲載する内容について

**スライド（`materials/`）**

- 輪読用スライドは、**著作権に触れない範囲**で公開します。
- 教科書の本文・図表の大量転載や、書籍内容の代替となる資料の配布は行いません。
- 掲載するのは、**個人的な補足・整理・導出のメモ**など、理解を助ける独自の追記に限ります。

**実装（`code/`）**

- 出版社・著者から**一般に配布されていない**内容の、**再現・検証・拡張**を中心に公開します。
- 書籍付属のデータ・プログラムの無断転載は行いません。
- 自分で書いたコードや、公開されている情報のみに基づく検証用スクリプトを想定しています。

### 予定している構成

| ディレクトリ   | 内容                                   |
|----------------|----------------------------------------|
| `materials/`   | スライド（TeX / PDF）、個人的な補足・整理 |
| `code/`        | 再現・検証・拡張の実装（R / Python など） |

### GitHub への初回 push

```bash
cd small-data-ml
git init
git add README.md
git commit -m "Initial commit: add README"
gh repo create small-data-ml --public --source=. --remote=origin --push
```

`gh` がない場合は GitHub 上で public リポジトリ `small-data-ml` を作成し、表示される手順で push してください。

### ライセンス

資料・コードを追加する際に改めて記載します。

---

## English

### About

Repository for a reading group on *Small Data Analysis and Machine Learning* by Koichi Fujiwara (Ohmsha). Slides and code will be added later.

### What we publish

**Slides (`materials/`)**

- Shared **only within copyright-safe limits**.
- We do not redistribute the textbook text, figures, or materials that would substitute for the book.
- Content is limited to **personal notes, summaries, and supplementary explanations**.

**Code (`code/`)**

- Focus on **reproduction, verification, and extensions** of material **not generally distributed** by the publisher or author.
- We do not repost bundled data or programs from the book without permission.
- Expect original scripts and verification code based on publicly available information.

### Planned layout

| Directory    | Contents                                      |
|--------------|-----------------------------------------------|
| `materials/` | Slides (TeX / PDF), personal notes and supplements |
| `code/`      | Reproduction, verification, and extension code (R / Python, etc.) |

### First push to GitHub

```bash
cd small-data-ml
git init
git add README.md
git commit -m "Initial commit: add README"
gh repo create small-data-ml --public --source=. --remote=origin --push
```

Without `gh`, create a public repo named `small-data-ml` on GitHub and push using the remote instructions shown there.

### License

To be specified when materials and code are added.
