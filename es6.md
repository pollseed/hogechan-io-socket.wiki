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
```

# デフォルト引数
```.js
function sum(x, y = 5, z = 8) {
  return x + y + z
}