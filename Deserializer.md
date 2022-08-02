## 概要
Deserializerは、組み込みElementとCustom Elementを統合して1つのデシリアライザを生成します。  
`mumlBuilder`によって生成されるパーザは対象のElementを解析するだけでクライアントから送られる複数の種類のElementが混在したJSONを解析することはできません。  
`mumlDeserializer`はそれらを統合し、唯一のデシリアライザである`muml`プロシージャを生成します。

## 組み込みElementのみを解析する場合
引数なしで`mumlDeserializer`マクロをコールしてください。  

```nim
mumlDeserializer()
```

## Custom Elementのパーザを統合する場合
実装したCustom Elementの型をすべて渡してコールしてください。

```nim
mumlDeserializer(myElement1, myElement2)
```

## Example

```nim
type  
  MyElement1 = ref object of mumlRootElement
    field1: Animation[int]
    field2: string
  
  MyElement2 = ref object of mumlRootElement
    field1: int8
    field2: float

mumlBuilder(MyElement1)
mumlBuilder(MyElement2)

mumlDeserializer(MyElement1, MyElement2)

let test_muml = %* [
  {
    "type": "Triangle",
    "position": [
      { "x": 20, "y": 10 }
    ]
  },
  {
    "type": "MyElement1",
    "field1": [1, 2, 3],
    "field2": "hey",
  },
  {
    "type": "MyElement2",
    "field1": 3,
    "field2": 1.08
  }
]

for elem in muml(test_muml):
  if elem of Triangle:
    echo Triangle(elem)[]
  elif elem of MyElement1:
    echo MyElement1(elem)[]
  elif elem of MyElement2:
    echo MyElement2(elem)[]
```

```stdout
(position: @[(x: 20.0, y: 10.0, z: 0.0)], scale: @[], rotate: @[], opacity: @[], id: 5a1a831a-8cf1-48e5-b669-c90f9b397485, layer: 0, frame: @[])
(field1: @[1, 2, 3], field2: "hey", id: c2f15fd2-f5b7-4008-9e0b-28416eec5328, layer: 0, frame: @[])
(field1: 3, field2: 1.08, id: 80a38a7a-7670-4f09-a22a-2f72aa8923e2, layer: 0, frame: @[])
```