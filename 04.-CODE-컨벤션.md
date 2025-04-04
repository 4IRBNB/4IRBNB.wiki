# CODE 컨벤션

## 공통 응답
- Data, Pagination, status, description을 전달

```
public class BaseResponse<D> {

    private D data;
    private Pagination pagination;
    private String description;
    private String status;

    public static <D> BaseResponse<D> SUCCESS(D data) {

        return BaseResponse.<D>builder()
                .data(data)
                .description("SUCCESS")
                .status("SUCCESS")
                .build();
    }

    public static <D> BaseResponse<D> SUCCESS(D data, Pagination pagination) {
        return BaseResponse.<D>builder()
                .data(data)
                .pagination(pagination)
                .description("SUCCESS")
                .status(HttpStatus.OK.toString())
                .build();
    }

    public static <D> BaseResponse<D> FAIL(String description, String status) {

        return BaseResponse.<D>builder()
                .description(description)
                .status(status)
                .build();
    }
}
```

### 응답 예시

```
{
    "data": {
        "id": "11fa4aca-203a-410c-93f7-26d668ff39c1",
        "createAt": "2025-04-03T17:01:09.81642",
        "title": "Crate Test",
        "content": "Create test",
        "comments": [
            {
                "id": "34e5ac99-c19c-4f7f-b408-240aade2fc02",
                "createdAt": "2025-04-03T17:01:26.2014",
                "content": "Create Comment Test1"
            },
            {
                "id": "1bf757c0-c216-4978-89aa-faf7cacd5197",
                "createdAt": "2025-04-03T17:01:28.834481",
                "content": "Create Comment Test2"
            },
            {
                "id": "5c113d1c-1a50-490d-b673-79fd874fe21f",
                "createdAt": "2025-04-03T17:01:30.844532",
                "content": "Create Comment Test3"
            },
            {
                "id": "81c4f03b-d0e9-4940-8ec5-ed82b600426b",
                "createdAt": "2025-04-03T17:01:32.888568",
                "content": "Create Comment Test4"
            },
            {
                "id": "42c189e7-1f1c-4be7-a421-02cb0878f664",
                "createdAt": "2025-04-03T17:01:34.682634",
                "content": "Create Comment Test5"
            },
            {
                "id": "c78eb267-9cb0-405b-88c5-9eeb608b3254",
                "createdAt": "2025-04-03T17:01:36.681228",
                "content": "Create Comment Test6"
            },
            {
                "id": "c9f87b76-e8a2-4aef-b405-adff3788db13",
                "createdAt": "2025-04-03T17:01:39.903872",
                "content": "Create Comment Test7"
            },
            {
                "id": "5ed1c9e2-29e5-4827-a564-4a3949310883",
                "createdAt": "2025-04-03T17:01:42.647073",
                "content": "Create Comment Test8"
            },
            {
                "id": "5909247f-6944-42af-8efc-15f40f61a159",
                "createdAt": "2025-04-03T17:01:45.085252",
                "content": "Create Comment Test9"
            },
            {
                "id": "a1907fb9-5403-4e8a-a23f-c1f3b4ccf079",
                "createdAt": "2025-04-03T17:01:47.66701",
                "content": "Create Comment Test10"
            }
        ]
    },
    "pagination": {
        "totalPages": 2,
        "totalElements": 12,
        "currentPage": 0,
        "currentElements": 10
    },
    "description": "SUCCESS",
    "status": "200 OK"
}
```

### Controller

- Restcontroller 사용

- `get`
- `create`
- `update`
- `delete`
<br> 예) getUserById, createUser, updateUser, deleteUser 등

### Service

- 서비스의 메소드명은 해당 메소드가 제공하는 기능이나 업무를 명확하게 설명하는 동사로 시작 <br>
예) processOrder, calculateTotalPrice, cancelReservation 등


