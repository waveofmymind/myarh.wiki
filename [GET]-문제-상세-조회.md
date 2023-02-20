|메서드|URL|
|--|--|
|GET|/api/problems/{problemId}|

## Request

### Header
```
{
    "Content-Type": "application/json",
}
```
## Response

```
{
    "status": 200,
    "message": "GET_PROBLEM_OK",
    "data": {
        "id": 12,
        "title": "제목",
        "link": "google.com",
        "step": 2,
        "reviewList": [
            {
                "createdDate": "2023-02-09T11:36:24.972258",
                "modifiedDate": "2023-02-09T11:36:24.972258",
                "id": 12,
                "content": "내용"
            }
        ],
        "tagList": [
            {
                "id": 16,
                "tag": {
                    "id": 4,
                    "tagName": "태그1"
                }
            },
            {
                "id": 17,
                "tag": {
                    "id": 9,
                    "tagName": "태그2"
                }
            }
        ]
    }
}

```