# Poc of glean base design
基本的に以下のissueの調査
https://github.com/chandai-hardcoregeek/glean/issues/1
golang界隈のpackage選定 に加えて 全体構成のfixも
初回としてはhttpでsampleとしてCRUD処理ができること
redisとかに一時的に保存とかができれば行けるかなぁという所
もちろんtestも自動化したいので CI系も入れる。

## 各登場人物のpackage構成と依存関係
こちらに draw ioで　基本的なpackage構成と概念図を作成。
sampleのappは以降これをbaseに行っていく。
https://app.diagrams.net/#Hchandai-hardcoregeek%2Fglean%2Fmaster%2Fglean%20Diagram.drawio
