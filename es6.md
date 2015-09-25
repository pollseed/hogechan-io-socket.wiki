# 巻き上げしない変数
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