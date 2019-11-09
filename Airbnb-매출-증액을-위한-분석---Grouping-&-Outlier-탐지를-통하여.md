# 목차
 [1. 분석목적](#분석목적)

[2. 제공대상](#제공대상)

 [2. 활용자원](#활용자원)

[3. 

## 분석목적

 - Airbnb 매출증대는 사용자에게 보다 적합한 집을 추천해줌으로 예약을 유도한 뒤, 이를 통한 수수료를 얻는 모델이다.
 - 따라서 적합하지 못한 집 을 보다 적합한 방향으로 가격 혹은 방 타입등을 변경하여 대여하도록 제시해 줄 수 있으면 이를 통해 매출 증대를 꾀할 수 있다.
 - 군집화를 활용하여, 해당 군집에서 Distance가 먼 집단을 운영자에게 리포팅해줌으로, 만약 매출증대와 연관된 Outlier면 해당 그룹에게 Outlier를 모방하도록 노티, 반대면 해당 아웃라이어에게 바꿀수 있게 유도
 - 단순 매출이 많이 나는 방향으로 하게되면, 수정해야 할 대상은 언제나 매출이 낮은순, 따라서 여러가지 필드에 의하여 그룹화된 그룹내부에서 매출 순위를 따져야 하는데, feature가 증가 할 수록 그룹핑하기가 어려움

## 제공 대상
 - Airbnb 대여매물을 관리하는 운영자, 혹은 기획자.
 - 확장하여 자동화한다면 Airbnb집 대여하는 사용자까지 사용가능.

## 활용자원
### 데이터
 - Airbnb Listing data , NY [listings.csv](http://data.insideairbnb.com/united-states/ny/new-york-city/2019-09-12/visualisations/listings.csv)
 - Tool : Zeppelin, Spark(scala), 
 - Algorithm : K-means ( 시간부족으로 k-means로  구현하였지만 feature 복잡도가 높아지면 다른 알고리즘이 유용)
 - feature : id,reviews_per_month,review_scores_rating,neighbourhood_group_cleansed,property_type,room_type,beds,bed_type,price,cancellation_policy





