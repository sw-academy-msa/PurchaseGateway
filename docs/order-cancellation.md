# 결제 전 취소 라우팅

POST /api/v1/orders/{id}/cancellation은 order-command-service로 전달한다.
기존 order-buyer-post의 BUYER 권한, Bearer 전달, Origin/Cookie 제거와 공통 rate limit을 그대로 적용한다.
GET, 판매자 전용 계정, 익명 요청은 새 경로로 권한을 얻지 않는다.
