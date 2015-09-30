# 巻き上げしない変数
※なお、Node.js v4.1.1ではlet使いづらい。対応した書き方はあるが、以下のように手軽に使用不可
```.js
let hoge = "hoge"
```

# 定数
```.js
const HOGE = "hoge"
```

# アロー関数
```.js
let hoge = [1,2,3,4,5]
hoge.forEach(v => { if (v % 2 === 0) console.log(v) })
hoge.find(v => x > 2)
```

# デフォルト引数
```.js
function sum(x, y = 5, z = 8) {
  return x + y + z
}
```

# 可変引数
```.js
function sum(x, y, ...z) {
  return x + y + z.length
}
```

# 文字列中変数挿入
```.js
var hoge = "hoge"
var fuga = { fuga: "fuga"}
var hoge = `my name is ${hoge}, i like the ${fuga.fuga}`
```

# プロパティメソッド
```.js
hoge = {
  fxxk(x, y) {
    console.log(x + y)
  },
  fxxk2(x,y) {
    return x + y
  }
}
```

# thisの所在
```.js
const HTTP = require('http'), PORT = 3000;
var server = HTTP.Server(app);
server.listen(PORT, () => {
  
  // ここにあるthisはfunction時の引数
  // よって、serverを呼んでやる必要があるわけだ。ES5まではthisに入ってきたがその辺の挙動がちゃう
  console.log(server.address().port);
}
```

# mapについて
```.js
// 無い場合→undefined
var m = new Map();
m.set(1, "hoge");
console.log(m.get(2)); // undefined

// 初期化挿入
var m = new Map().set(1, "hoge").set(2, "fuga").set(3, "piyo");
console.log(m.get(2)); // "fuga"
```