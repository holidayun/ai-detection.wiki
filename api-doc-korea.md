### 1.격식 설명
* 본 프로젝트API는 Restful기준으로 편집된것 임.RESTful API 설계가이드 참조 바람.
* API 리턴격식은 아래와 같음： ①정상적인 list결과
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
②정상적인 single 값 결과

```
{
    "result": {
        ...
    },
    "success": true,
    "error": {}
}
```
③비정상 결과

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
### 2 주요 API  list
### 1.이미지 업로드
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
### 2. TASK 신규추가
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
### 3.task 상태 조회（상태값이 done인 경우，이미지 실행 완성 표시）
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

### 4.이미지 상세분류 조회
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
별첨：이미지 상세분류 조회시 페이징 필요 할 경우,https://staging.api.fplusai.com/v1/tasks/{id}/classify?limit=XX&offset=XX 참조하시기 바람.