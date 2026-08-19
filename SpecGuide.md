# 仕様制定方針

本書は仕様書の書き方について定義しています。

- バージョン: 1
- 作成日: 2026-08-20
- 最終更新日: 2026-08-20
- 原著作者: G.Nectalia
- 現行編集者: G.Nectalia

## 制定方針

仕様を新たに制定、更新、廃止するときに、以下の方針に則って仕様書を記述する必要があります。

### 正本は常に日本語

この仕様が定義されている限り、正本は常に日本語です。  
それ以外の言語は参考訳であり、解釈が異なる場合は日本語版を優先します。

仕様を定義・メンテナンスを行う上で不便になったとき、この仕様方針を更新してメンテナンスが容易な言語に変更することができます。  
その際、言語での定義が変更されないように留意して変更してください。

### 仕様の状態

仕様書には、状態に基づいて以下のいずれかの状態を記述する必要があります。

| 状態      | 説明 |
|:---------:|------|
| 現行      | 本書の定義が廃止されておらず、最新である |
| 後継あり  | 新たなバージョンが制定され、その内容が後継バージョンに継承されている |
| 廃止      | 該当の仕様が廃止されている |

### バージョンは常に正の整数で行う

新たなバージョンを制定する場合は、正の整数を用います。  
バージョン番号は、原則として直前のバージョン番号に1を加えた値を設定します。

### リビジョンについて

誤字脱字の修正等、仕様が変更されない範囲に限ってリビジョンにて更新を行うこと。
各リビジョンで何が変更されたかを仕様書内に記載して更新すること。

### 定義例を示すこと

可能な限り、定義例を示しましょう。  
定義例の記述形式については規定しません。

### 仕様書の原作者を変更・削除しない

バージョンが上がっても、「原著作者」を変更しないでください。  
編集者は「現行編集者」として定義してください。

**原著作者がファイルフォーマットを作ったことを自慢したいからです。**

### 定義を明確に

英語訳版の仕様書は、RFC 2119 および RFC 8174 に則り、仕様書内に宣言を記述してください。

日本語版の仕様書は、後述(*1)の表現を用いて定義を明確にしてください。

これらの定義は仕様書のみに適用します。
本書を含む、定義書以外の書類には適用しません。  
解釈が異ならないよう、各国の理解しやすい表現で記述してください。


## 言葉の定義 (*1)

RFC 2119 および RFC 8174 に基づくキーワードを「RFC準拠表現」とします。

定義を明確にするため、また英語版への翻訳を容易にするために、日本語の仕様書では以下の表現を RFC準拠表現 に対応させることとします。  
これら表現は、文章が不自然にならない範囲で上から順番に優先して表記してください。  
（あいまいさ回避のため）

### MUST

`MUST` は、 **必ず従わなければならない** 定義です。  
この記載がある場合、その記載に従わなければなりません。

- ～しなければならない
- ～すること

### MUST NOT

`MUST NOT`は、 **してはならない** 定義です。
この記載がある場合、その行為を行ってはなりません。

- ～してはならない
- ～してはいけない
- ～しないこと

### SHOULD

`SHOULD` は **原則として行うことが望ましい** 定義です。  
正当な理由が無い限りは、その記載に従う必要があります。

- ～することが望ましい
- ～するべきである
- 原則～すること
- 極力～すること
- ～を推奨する

### SHOULD NOT

`SHOULD NOT` は **原則として行ってはならない** 定義です。  
正当な理由が無い限りは、その記載に反する行為を避ける必要があります。

- ～しないことが望ましい
- ～しないようにすること
- 原則～してはならない／しないこと
- 極力～してはならない／しないこと
- ～しないことを推奨する

### MAY

`MAY` は、することを **許可** している定義です。
この記載がある事柄を行うことを許可していますが、しなくても問題ありません。

- ～してもよい
- ～することができる（可能の意味が含まれるため注意して記載すること）

### 未定義

本仕様書では、その挙動について規定しない事柄です。
※ 未定義であることは、当該の定義を許可することを意味しているわけではありません。

- ～（について）は定義しない


# Specification Authoring Guidelines

This document defines how specifications should be written.

- Version: 1
- Creation Date: 2026-08-20
- Last Updated: 2026-08-20
- Original Author: G.Nectalia
- Current Editor: G.Nectalia

## Authoring Guidelines

When creating, updating, or retiring a specification, please write the specification according to the guidelines below.

### The Japanese Version Is Always the Authoritative Version

As long as this specification is maintained, the Japanese version is the authoritative version.
Versions in other languages are provided for reference only. If there is any difference in interpretation, the Japanese version takes precedence.

If maintaining the specification in Japanese becomes inconvenient, these guidelines may be updated to use another language that is easier to maintain.
When doing so, please take care to ensure that the definitions themselves do not change as a result of the language change.

### Specification Status

Each specification should indicate one of the following statuses:

|   Status   | Description                                                                                              |
| :--------: | -------------------------------------------------------------------------------------------------------- |
|   Current  | The definitions in the specification have not been retired and represent the latest version              |
| Superseded | A newer version has been established and the contents have been carried forward to the successor version |
|   Retired  | The specification has been retired                                                                       |

### Versions Must Always Be Positive Integers

When creating a new version, use a positive integer.
As a general rule, the version number should be one greater than the preceding version number.

### Revisions

Use revisions only for changes that do not alter the specification itself, such as correcting typos or other minor errors.
When making a revision, document what was changed in each revision within the specification.

### Provide Examples

Whenever possible, please provide examples of the definitions.
The format used for these examples is not specified.

### Do Not Change or Remove the Original Author

Even when the version is updated, please do not change the "Original Author."
Editors should be identified as the "Current Editor."

**Because the original author wants to brag about creating the file format.**

### Keep Definitions Clear

Specifications translated into English should include a declaration in accordance with RFC 2119 and RFC 8174.

These definitions apply only to specifications.
They do not apply to documents other than specifications, including this document itself.
Please use expressions that are easy for readers in each language to understand, while avoiding differences in interpretation.
