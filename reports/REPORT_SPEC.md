# 월간 리포트 작성 규칙

매월 1일 아침에 지난달 내용을 담은 리포트를 `reports/YYYY-MM.json`으로 만든다 (YYYY-MM = 이번 달).
작성 후 `reports/index.json`의 `months` 배열에 추가하고 `latest`를 갱신한다(오래된 달은 유지).

## 파일 형식
```json
{
  "month": "2026-11",            // 리포트가 나온 달
  "period": "2026-10",           // 뉴스가 다루는 달 (지난달)
  "generated": "2026-11-01T07:10:00+09:00",
  "headline": "지난달을 2~3문장으로 정리한 총평 (해요체)",
  "fx": {
    "asOf": "2026-11-01",        // data/prices.json 의 updated 날짜
    "source": "앱 시세 데이터 (open.er-api.com)",
    "rates": {"USD": 1361.27, "JPY": 8.6165, "CNY": 203.04, "EUR": 1537.96, "GBP": 1801.46},
    "prev": {"asOf": "2026-10-01", "rates": { ... 지난 리포트의 rates ... }}
  },
  "news": {
    "country": {"미국": [3개], "한국": [3개], "중국": [3개], "일본": [3개], "유럽": [3개]},
    "asset":   {"주식": [3개], "크립토": [3개], "부동산": [3개], "금리·채권": [3개]}
  }
}
```
뉴스 항목: `{"title": "", "summary": "", "source": "매체명", "url": "https://...", "date": "YYYY-MM-DD"}`

## 환율
- 저장소의 `data/prices.json` 에 있는 `fx` 값을 쓴다 (GitHub Actions가 매일 갱신, 이미 1단위당 원화라 계산 불필요).
  USD·CNY·EUR·GBP는 소수 2자리, JPY는 1엔당 값(소수 4자리)으로 저장한다. `asOf`는 `updated`의 날짜.
- `updated`가 3일 넘게 지났거나 통화가 빠져 있으면 리투아니아 중앙은행의 ECB 고시 페이지를 WebFetch로 받아 교차 계산한다.
  `https://www.lb.lt/en/daily-euro-foreign-exchange-reference-rates-published-by-the-european-central-bank`
  (원화/X = KRW / X, EUR은 KRW 그대로) 이때 `asOf`는 고시일, `source`는 "ECB 기준환율 (리투아니아 중앙은행)".
- `prev`는 직전 리포트 파일의 `fx.rates`와 `fx.asOf`를 그대로 쓴다.

## 뉴스
- 지난달에 실제로 있었던 일만, 출처 링크와 함께. 숫자는 원문에서 확인한 것만 쓴다. 추측·전망 문장은 출처가 말한 범위에서만.
- 요약은 해요체 2~3문장, 개인 투자자가 알아야 할 포인트 중심. 각 항목은 서로 겹치지 않게.
- 사용자는 해외주식(미국) 위주로 투자하고 비트코인을 보유하며 신용대출이 있다. 미국 증시·금리·환율·비트코인 관련 내용을 빠뜨리지 않는다.
