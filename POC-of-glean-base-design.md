# Poc of glean base design
基本的に以下のissueの調査
https://github.com/chandai-hardcoregeek/glean/issues/1
golang界隈のpackage選定 に加えて 全体構成のfixも
初回としてはhttpでsampleとしてCRUD処理ができること
redisとかに一時的に保存とかができれば行けるかなぁという所
もちろんtestも自動化したいので CI系も入れる。

## 各登場人物のpackage構成と依存関係

## goのDI
goではdiコンテナを用いないパターンも存在するらしいが
いずれ台頭してくるはずなので自前用意ではなくdiコンテナに頼りたい。
googleのwireというdiコンテナが人気のよう
まずはこれを利用してみる
https://github.com/google/wire

## goのrest client

## goのredis client

## goの非同期系

## goの例外処理

## goのtest tool