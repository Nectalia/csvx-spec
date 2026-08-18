# きっかけ

CSVを扱うとき、次のような情報を推測したり、確認したりする必要があります。

- 文字コード
- 区切り文字
- ヘッダ有無

CSVはこれほど普及しているファイル形式なのに、これらの情報をファイル自身から安全かつ確実に知る方法はありません。  
**こんなに普及しているファイル形式を、安全に、確実に開けないなんて、時代錯誤すぎる。**

これは原作者が仕事中に感じた、そんな疑問から始まりました。

## 背景

これは原作者が仕事中の出来事です。  
開発中のシステムで「添付ファイルがCSVであれば、処理をせず弾いてほしい」というリクエストが来ました。  
そこで、サンプルとして渡されたCSVファイルを、文字コード解析ライブラリ（`charset-normalizer`）を用いて解析をしました。

その結果は次の通り。

```
gb18030  0.0%
cp932    0.0%
```

**いや、パソコンも全然分かってねぇじゃねえか。**

もちろん、これは単純な「文字コードが分からない」という話だけではありません。  
CSVには、文字コードだけでなく、区切り文字やヘッダの有無など、ファイルを正しく解釈するために必要な情報がいくつもあります。  
しかし、CSVそのものには、それらを明示する仕組みがありません。

調べてみると、CSVにメタデータを付与する既存の規格は存在します。  
しかし、多くの場合はメタデータを別ファイルとして管理する必要があります。  
つまり「CSVファイルとメタデータをセットで持たないと、完全には自己記述できない」ということです。

CSVが古いファイルフォーマットとはいえ、自分のファイルを安全で確実に開けないのは時代錯誤すぎます。  
こんなに発達した情報社会の中で、ですよ。

この疑問と、苛立ちと、原作者の

> **「無いなら、作ればいいじゃないか。」**

という楽観的な思想から生まれたのが、CSVXフォーマットです。


**メタデータぐらい自分に書いとけ。**


# Motivation

When working with CSV files, we often need to guess or verify information such as:

- Character encoding
- Delimiter
- Whether a header is present

CSV is one of the most widely used file formats in the world, and yet there is no safe and reliable way to determine these things from the file itself.  
**A file format this widely used, and we still can't safely and reliably open a file without guessing what it is? That's absurdly outdated.**

This project started with that simple question the original author had while working.

## Background

This all started with something that happened to the original author at work.

A request came in for a system under development:

> "If the attached file is a CSV, please reject it without processing."

So, as a sample, we were given a CSV file.  
The first thing to do seemed obvious enough: analyze it with a character encoding detection library (`charset-normalizer`).

The result was:

```
gb18030  0.0%
cp932    0.0%
```

**Wait. The computer has absolutely no idea either.**

Of course, this is not simply a matter of "not knowing the character encoding."  
A CSV file contains several pieces of information that are necessary to interpret it correctly—not only the character encoding, but also things such as the delimiter and whether or not it has a header.  
And yet, CSV itself provides no mechanism for explicitly specifying any of this information.

After looking into it, we found that there are already existing standards for attaching metadata to CSV files.  
However, in many cases, that metadata has to be managed as a separate file.  
In other words, without keeping the CSV file and its metadata together, the file is not completely self-describing.

Sure, CSV is an old file format.  
But isn't it a little ridiculous that, even today, a file cannot safely and reliably tell us how to open itself?  
In an information society this advanced, no less.

That question, a bit of frustration, and the original author's rather optimistic philosophy—

> **"If it doesn't exist, then let's make it."**

—eventually gave birth to the CSVX format.

**Keep your metadata with you.**
