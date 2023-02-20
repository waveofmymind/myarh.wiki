|메서드|URL|
|--|--|
|POST|/api/problems|

## Request

### Header
```
{
    "Content-Type": "application/json",
}
```
### Body
```
{
    "title": "문제이름",
    "link" : "google.com",
    "content" : "내용" ,
    "step" : 2,
    "tagList" : [ "태그1","태그2"]
}
    
```

## Response

```
{
    "status": 200,
    "message": "ADD_PROBLEM_OK",
    "data": 14
}
```