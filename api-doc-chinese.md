### 1.格式说明
* 本项目API按照Restful标准编写，参考 RESTful API 设计指南
* API的基本返回格式如下： ①正常的列表结果
```
{
    "result": {
        "items": [
            ...
        ],
        "totalCount": 0
    },
    "success": true,
    "error": {}
}
```
②正常的单值结果

```
{
    "result": {
        ...
    },
    "success": true,
    "error": {}
}
```
③非正常结果

```
{
    "result": null,
    "success": true,
    "error": {
        "code": 0,
        "message": "",
        "details": ""
    }
}
```
### 2 主要API 列表
### 1.上传图片
* Method: POST
* URL: https://staging.api.fplusai.com/v1/images
* BODY: fileList
* ResponseCode：200
* Response body
```
{
  "result": [
    {
      "id": 1,
      "taskId": 0,
      "name": "XXXXX.JPG",
      "url": "staging/XXXXXXXX.JPG",
      "width": XXX,
      "height": XXX,
      "size": XXX,
      "createdAt": "0000-00-00T00:00:00.000000000Z"
    },
    ...
  ],
  "success": true,
  "error": {}
}
```
### 2.创建任务
* Method: POST
* URL: https://staging.api.fplusai.com/v1/tasks
* BODY: 
```
{
  "desc": "XXX", // Task description
  "imageIds": [
    1,2
  ],    //upload image.id list
  "t1": "XXX", //default Category 
  "t2": "XXX", //default Item Type
}
```
* ResponseCode：200
* Response body:
```
{
  "result": {
    "id": 1,
    "desc": "XX",
    "t1": "XXX",
    "t2": "XXX",
    "status": "waiting",
    "enable": true,
    "execAt": "0001-01-01T00:00:00Z",
    "imageCount": 2,
    "tenant": "XXX",
    "execType": "all",
    "createdAt": "0000-00-00T00:00:00.000000000Z",
    "updatedAt": "0000-00-00T00:00:00.000000000Z",
    "finishAt": "0001-01-01T00:00:00Z"
  },
  "success": true,
  "error": {}
}
```
### 3.查询任务状态（当任务状态为done，表示图片识别完成）
* Method: GET
* URL: https://staging.api.fplusai.com/v1/tasks/{id}
* ResponseCode：200
* Response body:
```
{
  "result": {
    "id": 1,
    "desc": "XX",
    "t1": "XXX",
    "t2": "XXX",
    "status": "done",
    "enable": true,
    "execAt": "0001-01-01T00:00:00Z",
    "imageCount": 2,
    "tenant": "XXX",
    "execType": "all",
    "createdAt": "0000-00-00T00:00:00.000000000Z",
    "updatedAt": "0000-00-00T00:00:00.000000000Z",
    "finishAt": "0001-01-01T00:00:00Z"
  },
  "success": true,
  "error": {}
}
```

### 4.查询图片详细分类
* Method: GET
* URL: https://staging.api.fplusai.com/v1/tasks/{id}/classify
* ResponseCode：200
* Response body:
```
{
  "result": {
    "items": [
      {
        "id": 1,
        "taskId": 1,
        "imageId": 2,
        "image": {
          "id": 2,
          "taskId": 1,
          "name": "XXXX.jpg",
          "url": "XXXX/XXXX.jpg",
          "width": XXX,
          "height": XXX,
          "size": XXX,
          "createdAt": "2019-03-28T20:31:22Z"
        },
        "t1": "XXX",
        "t2": "XXX",
        "t3": "XXX",
        "pattern": "XXX",
        "fg": "XXX",
        "collarNeck": "XXX",
        "fit": "XXX",
        "style": "XXX",
        "trendPoint": "XXX",
        "color": "XXX",
        "position": "XXX",
        "execType": "all",
        "interval": XXX
      },
      ...
    ],
    "totalCount": 10
  },
  "success": true,
  "error": {}
}
```
另外：若查询图片详细分类需要分页，请参考https://staging.api.fplusai.com/v1/tasks/{id}/classify?limit=XX&offset=XX