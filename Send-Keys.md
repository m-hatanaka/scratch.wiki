<< [[AboutTestCommand]]

## 概要

対象要素に文字列入力を行います。

※対象要素がNativeのExitTextやWebViewのinputフィールドであることを想定したコマンドとなります。

## 入力パラメタ

### 対象要素
[[画面要素の取得|GetDisplayElement]]で指定された要素を使用

### インタラクション

#### 「操作」セル

Send Keys

#### 「パラメータ１」セル

（入力文字列）

#### 「パラメータ２」セル

未使用

#### 「パラメータ３」セル

未使用


## 入力例

ID「Name」の要素に対して文字列TestStringを入力する

| コンテキスト | 検出方法 | 識別値 | 操作 | パラメータ１ |
|:---|:---|:---|:---|:---|
| Native     |by Id | Name | Send Keys | TestString |