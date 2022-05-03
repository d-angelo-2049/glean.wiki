## go module の使い方
基本的にmoduleの作り方などは[これ](https://qiita.com/uchiko/items/64fb3020dd64cf211d4e)を参考にする

## goのDI
goではdiコンテナを用いないパターンも存在するらしいが
いずれ台頭してくるはずなので自前用意ではなくdiコンテナに頼りたい。
googleのwireというdiコンテナが人気のよう
まずはこれを利用してみる
https://github.com/google/wire

## go の rest client
やはりまっさきにこれがでてくるだろうgin framework
go-tutorialで簡単なapi実装も楽にできたし今回もこれで行く
https://github.com/gin-gonic/gin

## goのredis client
意外と種類はなさそう。
いの一番にgo-redisが引っかかった。
https://github.com/go-redis/redis


## goの非同期系
go の非同期だとgoroutineと呼ばれるgolangのコルーチンが主流のよう。
コルーチン自体は軽量なthreadとして認識している。golangも同様だと思われる。
以下に説明があったので一読する。
https://medium.com/technofunnel/understanding-golang-and-goroutines-72ac3c9a014d
ストレンジ
## goの例外処理
goは基本的にjavaのようなtry catchは存在しない。
そのため、呼び元に検査例外を投げたい場合はerrorというinterfaceを戻り地に設定する。
以下記事内にstandardな例外処理の一例が書かれている。
https://qiita.com/nayuneko/items/3c0b3c0de9e8b27c9548

## goのtest tool
基本testingとtestify/assertの2つでtestはかけそう。
https://pkg.go.dev/github.com/stretchr/testify/assert

mockはgomockと呼ばれるものが良さそう。
gomock
https://pkg.go.dev/github.com/golang/mock/gomock