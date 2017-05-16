Welcome to the hanlp-python wiki!
# hanLP API

header 均帶入 Content-Type: application/json，並以POST的方式送出

## 分詞/文法工具

* ###繁中
>http://yourServerIP/tcSegment

以下分詞工具預設會先把繁中轉成簡中，再進行分詞，最後回傳繁中

* ###標準分詞
>http://yourServerIP/segment

* ###CRF分詞
>http://yourServerIP/crfSegment

* ###名稱優先
>http://yourServerIP/translatedName

* ###日本名稱優先
>http://yourServerIP/jpName

* ###單一字詞詞性
>http://yourServerIP/indexTokenizer

* ###NLP 分詞
>http://yourServerIP/nlpTokenizer

* ###優先分出url
>http://yourServerIP/urlTokenizer

* ###優先分出量詞
>http://yourServerIP/quantifier

* ###優先分出組織
>http://yourServerIP/org

* ###優先分出地名
>http://yourServerIP/place


使用方式:

送出
```
{
  "content":"要分析的內文",
  "enablePOSTagging": true, // (true/false or 1/0, default=true)
  "enableCustomDic": true, // (true/false or 1/0, default=true, only for /segment)
}
```

  回傳
```
{
  "response": [
    "要/v",
    "分析/vn",
    "的/ude1",
    "內文/n"
  ]
}
```

- - - -
* ## 文章關鍵字
>http://yourServerIP/keyword

使用方式:
  帶入文章(content)及關鍵字數量(num)

送出
```
{
    "content":"小學的時候老師教過，寫作文要有重點。現代人在網路上講重點時會講三次，因為很重要，所以講三次",
    "num": 4
}
```

  回傳
```
{
  "response": ["重點", "現代", "網路", "寫作文"]
}
```
- - - -
* ## 新增關鍵字到自訂辭典
>http://yourServerIP/addKeyword

使用方式:
  帶入關鍵字(keywords)

送出
```
{
    "keywords":["奈米香蕉", "30cm巨蕉"]
}
```

  回傳
```
{
  "response": "succes"
}
```
- - - -

* ##分析並回傳片語
>http://yourServerIP/phrase

    使用方式:
      帶入文章(content)及片語數量(num)，格式同上

- - - -

* ## 文章總結
>http://yourServerIP/summary

    使用方式:
      帶入文章(content)及結語數量(num)，格式同上

- - - -

* ## 比對字詞的相似性
>http://yourServerIP/wordDistance


使用方式:

送出
```
{
    "compare":["蟑螂","蚊子"]
}
```

  回傳
```
{
  "response": {
    "distance": 10383606,
    "compare": [
      "蟑螂",
      "蚊子"
    ],
    "similarity": 0.9998602455488683
  }
}
```

- - - -

* ## 文字轉換
>http://yourServerIP/convert/2tc
>
>http://yourServerIP/convert/2sc
>
>http://yourServerIP/convert/tw2s
>
>http://yourServerIP/convert/s2tw
>
>http://yourServerIP/convert/hk2s
>
>http://yourServerIP/convert/s2hk
>
>http://yourServerIP/convert/hk2tw
>
>http://yourServerIP/convert/tw2hk
>
>http://yourServerIP/convert/t2tw
>
>http://yourServerIP/convert/t2hk
>
>http://yourServerIP/convert/tw2t
>
>http://yourServerIP/convert/hk2t

