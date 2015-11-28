# APIプロトコル仕様書  




## 画像登録 
<b>エンドポイント</b>
```bash
/registration
```

事前にユーザーにクローゼット内の服データを登録する。
形式はリクエスト、レスポンス共にマルチパート  
POST  

### API Request
``"Content-Type : multipart/form-data"  ``  

``POSTメソッド``

| Name | Type | Description |  Example |
| ------- | ------- | ------- | ------- |
| **center-x** | *integer* |  切り出すポイントのx座標 <br> <b> required </b> | <b>required</b> | `50` |
| **center-y** | *integer* | 切り出すポイントのy座標  <br> <b> required </b> | <b>required</b> | `50` |
| **images** | *file* | 画像データ |  <b>required</b>   | `xxx.jpg` |

リクエストデータサンプル
```bash
POST http:hogehoge.com  HTTP/1.1
Content-type: multipart/form-data, boundary=aaaa
--aaaa
    content-disposition: form-data; name="center-x"
    
--aaaa  
content-disposition: form-data; name="center-y"
Content-type: multipart/mixed, boundary=bbbb
--bbbb
    content-disposition: form-data; name="center-x"
    
--bbbb

content-disposition: form-data; name="images"
Content-type: multipart/mixed, boundary=cccc
        --cccc
        Content-disposition: attachment; filename="xxx.jpg"
        Content-type: image/jpg
        Content-Transfer-Encoding: binary

        ...contents of file2.gif...
        --cccc--
        --bbbb--
--aaaa--
```  


### API Response  
``"Content-Type: application/json; charset=utf-8""  ``  
未定  

| Name | Type | Description |  Example |
| ------- | ------- | ------- | ------- |
| **path** | *string* | ファイルパス  |   `"sd/"`|



**【レスポンスサンプル 】**
```json
{
}
```  

---  

## レコメンドAPI  
推薦情報をサーバー側に送信  
レスポンスに服画像がかえってくる
GET
<b>エンドポイント</b>
```bash
/recommendation
```


### API Request


``GETメソッド``

| Name | Type | Description |  Example |
| ------- | ------- | ------- | ------- |
| **temperature** | *integer* | 気温  | <b>required</b> | `25` |
| **weather** | *string* | 天気  <br> **pattern:"晴れ" "曇り" "雨" ** |  required   | `"晴れ"` |
| **action** | *string* | 行動  |  required   | `"ショッピング"` |
| **date** | *string* | 日時  <br> **pattern:ISO8601 ** <br> **yyyy-mm-dd-hh:mm:ss+9:00 **|  requiered   | `"2015-11-27-12:00:00+09:00"` |


リクエストデータ
```json
{
    "date":"2015-11-27-12:00:00+09:00",
    "temperature":25,
    "weather":"晴れ",
    "action":"ショッピング"
}
```  

HTTPリクエスト
```bash  

```



### API Response  
``GETメソッド``

| Name | Type | Description |  Example |
| ------- | ------- | ------- | ------- |
| **filepath1** | *string* | 推薦1   |   `"http://hogehoge/hoge.png"`|

**【レスポンスサンプル 】**

``"Content-Type : application/json"  ``


```json
{
    "data":[  
    {
      "Tops":[
        {
          "ResponseNo": 1,
          "url": "http://hogehoge.png"
          },
          {
            "ResponseNo": 2,
            "url": "http://hogehoge.png"
            }
       ],
       "Bottoms":[
         {
           "ResponseNo": 3,
                     "url": "http://hogehoge.png"
         }
       ]
     }
   ]
}
```  