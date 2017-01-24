## 청구주기 ACCOUNT

1.구독들이 구매자의 BCD 로 강제 정렬됨.
2.구매자의 BCD 는 API 로 조정될 수 없음(킬빌 not support yet)
3.구매자의 BCD 는 제일 첫 구독의 청구일로 자동 설정됨.

test case)

1. 1월 15일 구독을 2가지 만듬 => 사용자 결제일이 15일로 자동 조정
2. 구독의 BCD 를 각각 5일, 20일로 조정 
  - 사용자 결제일이 5일로 자동 조정
  - 인보이스가 5일날 두 구독을 포함하여 하나 발생,5일 BCD 인 구독은 5 ~ 5일로, 20일 BCD 인 구독은 5 ~ 20, 20 ~ 5 두가지 가격대로 쪼개져서 출력됨
3. 구독의 BCD 를 5일로 동일하게 조정
  - 사용자 결제일, 인보이스 모두 5일을 기준으로 정상 출력

## 청구주기 SUBSCRIPTION

1. 구독들이 구매자의 BCD 와 상관없이 각각 인보이스가 나감.
2. 구독들의 BCD 를 동일한 날짜로 설정할 경우 하나의 인보이스로 나감.

test case)

1. 구독의 BCD 를 각각 5일, 20일로 조정
   - 인보이스가 5일날 한건, 20일날 한건 따로 발생.

2. 구독의 BCD 를 모두 10일로 조정
   - 인보이스가 10일날 두 구독건을 포함하여 하나로 발생.

test case2)

1. ADD_ON 의 billingAlignmentCase 를 BUNDLE 로 설정
2. 15 bcd 로 BASE 를 구독후 ADD_ON 을 뒤이어 구독.
3. BASE 만 bcd 를 05 일로 변경

 - 인보이스 발행 날짜 05일로 동일하지만, ADD_ON 은 15 ~ 15 까지의 사용분이, BASE 는 05~05 사용분이 나감: 결제 주기 불일치. 

3. BASE 와 ADD_ON 모두 bcd 를 05 일로 변경

 - 인보이스가 05 일날 ADD_ON 포함하여 나가고 사용 주기도 정상적 출력.

## 운용시 제약.

1. 구독이 진행중인 것이 있다면 청구주기 ACCOUNT 모드에서 SUBSCRIPTION 모드로 운영중 변경될 수 없음

```
IllegalStateException("Should return a valid EntitlementState")
```

## 운용

1. 구독주기 룰을 ACCOUNT  모드 로만 설정해 쓰도록한다.
2. ACCOUNT 생성시 Due on Receipt 옵션을 줄 수 있다.(이 경우 bcd 를 설정하지 않고, 첫 구독의 날짜가 자동으로 bcd 로 설정된다. 레코드에는 0 으로 기록됨.)
3. ACCOUNT 생성시 31 일 인경우, 30 날짜의 달에는 30일에, 2월인 경우 28일에 결제된다 (말일 결제)
4. uengine billing ui 에서 사용자 bcd 변경 요청을 할 경우, 사용자의 모든 구독에 대하여 bcd 를 변경한다.
5. uneinge billing ui 에서 한개 구독 bcd 만 변경 요청 할 경우, 그대로 killbill api 를 사용해 해당 구독건 bcd 변경.




