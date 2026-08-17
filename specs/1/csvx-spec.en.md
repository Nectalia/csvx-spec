# CSVX Specification

- Name: CSVX
- Version: 1
- Purpose: To reduce guesswork and judgment when parsing CSV files programmatically
- Creation Date: 2026-08-18
- Last Updated: 2026-08-18
- Original Author: G.Nectalia
- Current Editor: G.Nectalia
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Intended Audience: CSVX implementers and users

## Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **NOT RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

## 1. Overview

CSVX is an extension format for CSV that defines CSV file metadata within the file itself.
This document defines the format of CSVX files.

## 2. Purpose

CSVX aims to explicitly define, within the file itself, metadata that would otherwise need to be inferred when parsing existing CSV files, thereby reducing the need for implementers and users to make individual judgments or guesses.

CSVX prioritizes explicit and consistent behavior, with the goal of avoiding differences in the interpretation of input data and processing results between implementations.

## 3. Specification

### 3.1 File Extension

CSVX files SHOULD use the `.csvx` file extension.

### 3.2 File Layout

A CSVX file consists of a "header" and "data".
See **3.3 Header** for details on the header.

An arbitrary number of blank lines MAY be inserted between the header and the data.

### 3.3 Header

- The first character of the file MUST be `;`.
- The header consists of consecutive lines from the beginning of the file whose first character is `;`.
- Each header definition MUST occupy one line.
- The header MUST be defined using ASCII characters.
- The header format MUST be `;<key>=<value>` (`<key>` and `<value>` are defined below).
- No spaces MUST be inserted before or after `;` or `=`, or before the line ending, in a header defining a required key.
- The order of headers is not defined and MAY be arbitrary.
- Duplicate header keys MUST NOT be present and constitute an invalid file.

#### 3.3.1 Keys

This section defines the values that MAY be used for `<key>` as described in Section 3.3.

`camelCase` is RECOMMENDED for key names.

#### 3.3.2 Required Keys

Required keys are keys that are REQUIRED for a file to be identified as a CSVX file.

The required key names and their definitions are as follows.

| Key | Allowed Values | Description |
|---|---|---|
| `version` | Positive integer | CSVX version to which the file conforms |
| `header` | `true`, `false` | Whether the data contains a header row |
| `charset` | See below | Character encoding |
| `delimiter` | One character | Field delimiter |
| `quote` | One character | Quote character |
| `eol` | `LF`, `CRLF`, `CR` | Line ending used to terminate records |

**Allowed values for the `charset` key**

The following values are defined for the `charset` key in Version 1:

- `UTF-8`
- `Shift-JIS`
- `CP932`

#### 3.3.3 Optional Keys

In addition to the required keys, optional headers MAY be defined.

The names and values of optional keys are not defined by this specification.

**Recommended Optional Key Names**

The following optional keys are RECOMMENDED for the indicated purposes.

| Key | Recommended Value | Description |
|---|---|---|
| `createdBy` | Any | Name of the creator, organization, or service |
| `createdAt` | Any | Creation date and time |
| `generatedBy` | See below | Name of the application that generated the file |

For the value of `generatedBy`, the application name and version SHOULD be separated by `/`.

For example:

`MyApplication/1.0`

### 3.4 Data

Except for matters explicitly defined by the header, the data format MUST conform to CSV.

The line ending defined by the `eol` key SHOULD be inserted at the end of the final record.

## 4. Examples

### 4.1 File Name

The following is an example of a CSVX file name.

`sample-file.csvx`

### 4.2 File Contents

The following is an example of the contents of a CSVX file.

```csvx
;version=1
;header=true
;charset=UTF-8
;delimiter=,
;quote="
;eol=LF
;createdAt=2026-08-18T00:00:00.000000+09:00
;createdBy=G.Nectalia
;generatedBy=MyHandwrite/1.0

"name","age"
"Alice","20"
"Bob","30"

```
