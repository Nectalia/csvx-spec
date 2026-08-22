# プロジェクト運用方針

本書は、CSVXのプロジェクトの運用方針について定義しています。

- バージョン: 1
- 作成日: 2026-08-22
- 最終更新日: 2026-08-22
- 原著作者: G.Nectalia
- 現行編集者: G.Nectalia

## 目的

CSVXは **CSVファイルを安全に読み書き可能にする** 事を主目的とします。  
CSVファイルを利用するプログラムおよび開発者が、文字コード、区切り文字、ヘッダ有無などの情報を外部資料や推測に頼らず取得できることを目標とします。

CSVXはCSVを完全に置き換えることを目的としません。  
**ちょっとだけCSVを便利にする** だけです。

## 定義範囲

CSVXの仕様書が定義する範囲は、CSVXファイルのみです。  
これらのファイルを解析するライブラリ・ソフトウェアについては仕様書に定義しません。

## 仕様変更

仕様を追加、変更する上での設計方針は [設計方針](DesignPolicy.md) を参照してください。

仕様書の書き方、管理方法は [仕様書制定方針](SpecGuide.md) を参照してください。


# Project Governance Policy

This document defines the governance policy for the CSVX project.

- Version: 1
- Creation Date: 2026-08-22
- Last Updated: 2026-08-22
- Original Author: G.Nectalia
- Current Editor: G.Nectalia

## Purpose

CSVX aims to **make CSV files safe to read and write**.

The goal is to enable programs and developers using CSV files to obtain information such as character encoding, delimiter, and the presence or absence of a header without relying on external documentation or assumptions.

CSVX is not intended to completely replace CSV.  
Its purpose is simply to **make CSV a little more convenient**.

## Scope

The CSVX specifications define only CSVX files.

Libraries and software that parse or process these files are outside the scope of the specifications.

## Specification Changes

For design policies regarding the addition or modification of specifications, see the [Design Policy](DesignPolicy.md).

For guidelines on how specifications should be written and managed, see the [Specification Guide](SpecGuide.md).
