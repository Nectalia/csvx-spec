# 設計方針

本書はCSVXの設計方針を定義しています。

- バージョン: 1
- 作成日: 2026-08-20
- 最終更新日: 2026-08-20
- 原著作者: G.Nectalia
- 現行編集者: G.Nectalia

## 基本方針

機能を新たに追加、更新するときに、以下の方針に則って仕様を定義する必要があります。

## 小さく進める

各バージョンの差分は大きくしすぎないでください。

バージョンは仕様の区切りでもあり、ライブラリ開発者の対応する機能量の区切りでもあります。  
普及を目指す上で、ライブラリが対応しやすいことも、ハードルを下げる努力のうちの一つであるからです。

### CSVの手軽さを捨てない

CSVはカンマと改行で区切った、手軽で直感的に理解可能なデータフォーマットです。  
CSVXはその拡張フォーマットであり、CSVの持つ手軽さを捨ててはいけません。

原則、データ内部には触れてはいけません。  
CSVのデータ内部にもCSVXの定義の影響が及ぶ仕様を定義する場合は、その機能を含むフォーマットであることを明示する仕様にしなければなりません。

**OK :**

> `;calculate=` ヘッダを `True` に設定した場合に限り、セル内での計算が有効化されます。

データの解釈が既存のCSVと異なりますが、明示的に機能を有効化する仕様となっているため **OK** です。

**NG :**

> セル内で `A1` を記述すると、1行1列のセルと同様の値として読み取ります。

データの解釈が既存のCSVと異なり、明示的に機能を有効化する仕様となっていないため **NG** です。

### あいまいさを残さない

CSVX仕様定義において、複数の意味に解釈できる定義を行ってはなりません。  
一意に定まる定義を意識してください。

同様に、未定義としている仕様は、勝手な解釈を行ってはなりません。  
（未定義時の挙動などは、CSVXを扱うライブラリの固有の挙動として定義されるべきです。）

**OK :**

> このヘッダに定義する値は `True` もしくは `False` でなければなりません。

定義が一意に定まっているため **OK** です。

**NG :**

> このヘッダには、真偽値（`Boolean`）で定義すること。

`true`, `True`, `TRUE`, ... といった複数の解釈が可能なため **NG** です。

### 省略しすぎない

CSVXの仕様として定義される名称を省略しすぎてはなりません。  
人間が見て分かるようにすることを重視します。

ただし、慣習的に意味が一意に定まる場合はこの限りではありません。

**OK :**

> キー名は以下の通りです。  
> `version`, `createdAt`, ...

意味が理解可能で、適切な長さで定義されているため **OK** です。

**NG :**

> キー名は以下の通りです。  
> `v`, `t`, ...

意味が欠落しており、解釈不能なため **NG** です。

### 後方互換性

既存のCSVXファイルとの互換性を重視すること。  
ただし、どうしても仕様の更新により既存の機能に影響ができてしまう場合は、策定・リリースを慎重に行うこと。


# Design Policy

This document defines the design principles of CSVX.

- Version: 1
- Creation Date: 2026-08-20
- Last Updated: 2026-08-20
- Original Author: G.Nectalia
- Current Editor: G.Nectalia

## Design Principles

When adding or updating a feature, the specification should be defined according to the following principles.

## Keep It Small

Do not make the differences between versions too large.

A version marks a boundary in the specification, as well as a boundary for the amount of functionality that library developers need to support.  
As CSVX aims to become widely adopted, making it easy for libraries to support is also an important part of lowering the barrier to adoption.

### Keep the Simplicity of CSV

CSV is a simple and intuitive data format, separated by commas and line breaks.  
CSVX is an extension of CSV, and should not give up the simplicity that makes CSV easy to use.

As a general rule, CSVX should not interfere with the data itself.  
If a specification affects how the data inside a CSV is interpreted, the specification must clearly state that the behavior is part of the CSVX format.

**OK:**

> Calculations within cells are enabled only when the `;calculate=` header is set to `True`.

The data is interpreted differently from standard CSV, but the feature is explicitly enabled, so this is **OK**.

**NG:**

> When `A1` is written in a cell, it is read as the value of the cell in row 1, column 1.

The data is interpreted differently from standard CSV, but there is no explicit way to enable this behavior, so this is **NG**.

### Leave No Ambiguity

CSVX specifications should not define anything that can be interpreted in multiple ways.
Always aim for definitions that have a single, clear interpretation.

Likewise, do not make assumptions about behavior that is intentionally left undefined.  
(Behavior for undefined cases should be defined by the individual library implementing CSVX.)

**OK:**

> The value defined for this header must be either `True` or `False`.

The definition has a single, clear interpretation, so this is **OK**.

**NG:**

> This header must contain a Boolean value.

This could allow multiple interpretations such as `true`, `True`, `TRUE`, and so on, so this is **NG**.

### Don't Abbreviate Too Much

Names defined as part of the CSVX specification should not be abbreviated excessively.  
Prioritize names that are easy for people to understand at a glance.

However, this does not apply when a commonly used abbreviation has a clear and unambiguous meaning.

**OK:**

> The key names are as follows.
> `version`, `createdAt`, ...

The meaning is clear and the names are an appropriate length, so this is **OK**.

**NG:**

> The key names are as follows.
> `v`, `t`, ...

The meaning is unclear or missing, making the names difficult to interpret, so this is **NG**.

### Maintain Backward Compatibility

Prioritize compatibility with existing CSVX files.

However, if a specification update unavoidably affects existing functionality, take care when designing and releasing the update.
