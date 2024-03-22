## 💡End Point

HTTP Method | URI | Descriptions
 -- | -- | -- 
GET | public-api/v1/accommodation | 전체 숙소 조회
GET | public-api/v1/accommodation/{accommodation_id}checkIn=xxx&checkout=xxx | 숙소상세 & 객실조회
GET | public-api/v1/accommodation/{location_id}/checkIn=xxx&checkout=xxx | 지역 선택 & 숙소 타입 전체인 숙소 조회
GET | public-api/v1/accommodation/{location_id}/checkIn=xxx&checkout=xxx&accommodation_type=xx | 지역 선택 & 숙소 타입 선택한 경우 숙소 조회
GET | public-api/v1/accommodation/{location_id}/?checkIn=xxx&checkout=xxx&accommodation_type=xx&personal=x | 검색 결과에 따른 전체 숙소 조회

## ℹ️ Detail

### Descriptions (URI)