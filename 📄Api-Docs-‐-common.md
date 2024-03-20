## 📌Description

**view layer**로 최종적으로 보내지는 응답 양식에 대한 모델을 설명한다.

### 성공 응답 양식 예
```json
{
  "isSuccess": true,
  "statusCode": 200,
  "message": "요청에 성공했습니다.",
  "status": "SUCCESS",
  "data": "Test data"
}
```

성공 시 최종적으로 전달되는 응답 양식이다.<br/>
성공 여부는 true가 반환된다.

### 실패 응답 양식
```json
{
  "isSuccess": false,
  "statusCode": 500,
  "message": "INVALID_ERROR",
  "status": "예상치 못한 에러가 발생했습니다."
}
```

성공 시 최종적으로 전달되는 응답 양식이다.<br/>
성공 여부는 false가 반환된다.



