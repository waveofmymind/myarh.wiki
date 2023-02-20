|메서드|URL|
|--|--|
|GET|/api/problems|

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
    "message": "GET_PROBLEM_LIST_OK",
    "data": [
        {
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
        },
        {
            "id": 8,
            "title": "waveofmymind",
            "link": "www.waveofmymind.com",
            "step": 3,
            "reviewList": [
                {
                    "createdDate": "2023-02-07T23:44:54.50603",
                    "modifiedDate": "2023-02-07T23:44:54.50603",
                    "id": 8,
                    "content": "waveofmymind"
                }
            ],
            "tagList": [
                {
                    "id": 11,
                    "tag": {
                        "id": 4,
                        "tagName": "태그1"
                    }
                },
                {
                    "id": 12,
                    "tag": {
                        "id": 5,
                        "tagName": "wave"
                    }
                },
                {
                    "id": 13,
                    "tag": {
                        "id": 6,
                        "tagName": "of"
                    }
                },
                {
                    "id": 14,
                    "tag": {
                        "id": 7,
                        "tagName": "my"
                    }
                },
                {
                    "id": 15,
                    "tag": {
                        "id": 8,
                        "tagName": "mind"
                    }
                }
            ]
        },
        {
            "id": 7,
            "title": "[프로그래머스] 문제4",
            "link": "https//gibhub.com",
            "step": 1,
            "reviewList": [
                {
                    "createdDate": "2023-02-07T23:40:06.763625",
                    "modifiedDate": "2023-02-07T23:40:06.763625",
                    "id": 7,
                    "content": "내용"
                }
            ],
            "tagList": [
                {
                    "id": 9,
                    "tag": {
                        "id": 1,
                        "tagName": "프로그래머스"
                    }
                },
                {
                    "id": 10,
                    "tag": {
                        "id": 3,
                        "tagName": "구현"
                    }
                }
            ]
        },
        {
            "id": 6,
            "title": "[프로그래머스] 문제3",
            "link": "https//gibhub.com",
            "step": 1,
            "reviewList": [
                {
                    "createdDate": "2023-02-07T23:40:03.963281",
                    "modifiedDate": "2023-02-07T23:40:03.963281",
                    "id": 6,
                    "content": "내용"
                }
            ],
            "tagList": [
                {
                    "id": 7,
                    "tag": {
                        "id": 1,
                        "tagName": "프로그래머스"
                    }
                },
                {
                    "id": 8,
                    "tag": {
                        "id": 3,
                        "tagName": "구현"
                    }
                }
            ]
        },
        {
            "id": 5,
            "title": "[프로그래머스] 문제2",
            "link": "https//gibhub.com",
            "step": 1,
            "reviewList": [
                {
                    "createdDate": "2023-02-07T23:40:01.586549",
                    "modifiedDate": "2023-02-07T23:40:01.586549",
                    "id": 5,
                    "content": "내용"
                }
            ],
            "tagList": [
                {
                    "id": 5,
                    "tag": {
                        "id": 1,
                        "tagName": "프로그래머스"
                    }
                },
                {
                    "id": 6,
                    "tag": {
                        "id": 3,
                        "tagName": "구현"
                    }
                }
            ]
        },
        {
            "id": 4,
            "title": "[프로그래머스] 문제1",
            "link": "https//gibhub.com",
            "step": 1,
            "reviewList": [
                {
                    "createdDate": "2023-02-07T23:31:12.6376",
                    "modifiedDate": "2023-02-07T23:31:12.6376",
                    "id": 4,
                    "content": "내용"
                }
            ],
            "tagList": [
                {
                    "id": 3,
                    "tag": {
                        "id": 1,
                        "tagName": "프로그래머스"
                    }
                },
                {
                    "id": 4,
                    "tag": {
                        "id": 3,
                        "tagName": "구현"
                    }
                }
            ]
        },
        {
            "id": 1,
            "title": "[프로그래머스] 분할 압축 후 개수 세기",
            "link": "https://school.programmers.co.kr/learn/courses/30/lessons/135808?language=java",
            "step": 2,
            "reviewList": [
                {
                    "createdDate": "2023-02-03T22:54:05.844015",
                    "modifiedDate": "2023-02-03T22:54:05.844015",
                    "id": 1,
                    "content": "```python\ndef solution(arr):\n    answer = [0,0]\n    n = len(arr)\n    def dfs(x,y,n):\n        st = arr[x][y]\n        for i in range(x,x+n):\n            for j in range(y,y+n):\n                if arr[i][j] != st:\n                    nn = n//2\n                    dfs(x,y,nn)\n                    dfs(x+nn,y,nn)\n                    dfs(x,y+nn,nn)\n                    dfs(x+nn,y+nn,nn)\n                    return\n        answer[st] += 1\n    dfs(0,0,n)\n    return answer\n```\n\n- dfs로 해결 할 수 있었다."
                }
            ],
            "tagList": [
                {
                    "id": 1,
                    "tag": {
                        "id": 1,
                        "tagName": "프로그래머스"
                    }
                },
                {
                    "id": 2,
                    "tag": {
                        "id": 2,
                        "tagName": "dfs"
                    }
                }
            ]
        }
    ]
}
```