### 초기 구상
<img width="766" alt="image" src="https://github.com/user-attachments/assets/e7b86cda-fef9-4595-bcf1-4050b3a5f17a" />

### 문제점
대규모 트래픽이 몰리는 경우 객실예약에서 부하 발생이 예상

### 구조변경_1
<img width="797" alt="image" src="https://github.com/user-attachments/assets/0ffb0163-fdf5-4207-a575-b9ca07c36a9d" />
: 레디스로 해당 객실 예약 날짜, 객실 상태를 엔티티로 지정해 객실 조회.
캐싱 처리로 객실 예약 확인에 대한 부하를 줄임

### 구조변경_2