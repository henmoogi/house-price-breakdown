# 집값 뜯어보기 - 아파트 시세를 땅값·건물값·월세로 나눠 보는 계산기

아파트 거래시세를 넣으면, **땅값과 건물값으로 본 값(원가방식)**과 **월세로 본 값(수익방식)**이 각각 시세의 몇 %인지 보여 주는 웹 도구입니다.
결과는 거래시세 대비 비율을 중심으로 보여 주고, 계산한 금액도 참고로 함께 나옵니다. 싸다·비싸다를 판단하지 않으며, 감정평가가 아닌 학습용 계산입니다.

> 📝 소개 글: [네이버 블로그](https://blog.naver.com/henmoogi/224499368761) · 문의·후기는 블로그 댓글로

## 👉 바로 쓰기

**https://henmoogi.github.io/house-price-breakdown/**

설치도 가입도 없이 주소만 열면 됩니다. 처음 숫자는 계산 방식을 보여 주는 가상의 예시입니다.

## 계산 방법

| | 계산 | 넣는 값 |
|---|---|---|
| 원가방식 | 땅값(대지지분 × 공시지가 × 배수) + 건물값(기본형건축비 × 공급면적 × 남은 내용연수 비율) | 대지지분, 개별공시지가, 배수, 평형, 준공연도 |
| 수익방식 | 한 해 순수익(월세 × 12 + 보증금 × 운용이율, 공실·경비 차감) ÷ 환원율 | 보증금, 월세, 환원율 |

## 기본값과 근거

- **공시지가 배수 1.53** = 1 ÷ 0.655. 표준토지 목표 시세반영률 65.5%(2026년 공시에 적용, 2026-11-20 중앙부동산가격공시위원회 심의를 거쳐 국토교통부가 2027년에도 유지한다고 발표). 표준토지의 전국 목표라 실제 개별공시지가의 반영률은 지역·필지마다 다릅니다.
- **건물 신축 단가**: 「분양가상한제 적용주택의 기본형건축비 및 가산비용」(국토교통부 고시 제2026-488호, 2026-09-15 시행)의 지상층건축비(동의 층수 9구간 × 전용면적 7구간, 금액은 주택공급면적 1㎡당, 부가세 포함). 지하주차장 건축비와 초고층·구조 가산은 넣지 않았습니다. 고시는 해마다 3월·9월에 바뀝니다.
- **내용연수 50년**, 정액법(남는 값 0). 가정값입니다.
- **환원율 3.8%** = 국고채 10년 금리 3.832%(2026-11-27, 한국은행 ECOS). 위험 가산도, 앞으로 오를 기대도 넣지 않은 기준입니다.
- **보증금 운용이율 3.7%** = 같은 날 국고채 3년 금리 3.685%.

모든 기본값은 화면에서 바꿀 수 있습니다.

## 알아 둘 점

- 아파트(집합건물)는 감정평가에서 거래사례비교법이 주된 방법이고(감정평가에 관한 규칙 제16조), 원가·수익방식은 그 값을 다른 방식으로 견줘 보는 데 씁니다(같은 규칙 제12조 제2항). 이 도구는 두 방식으로 본 값을 거래시세와 나란히 놓아 보는 학습용입니다.
- 결과는 환원율·배수 같은 가정값에 크게 좌우됩니다. 매수·매도 판단이나 권유가 아닙니다.

## 서버로 보내는 것이 없습니다

- 페이지는 HTML 파일 하나(`index.html`)입니다. 계산은 브라우저 안에서만 합니다. 값을 하나라도 고치면 그때부터 입력칸 전체가 그 기기 브라우저에만 저장되고, '예시 값으로 되돌리기'를 누르면 지워집니다.
- 외부에서 불러오는 것은 글꼴(Google Fonts)뿐입니다.

---

## English

**House Price Breakdown** (집값 뜯어보기) is a Korean-language educational calculator. Enter an apartment's recent transaction price, and it shows what percentage of that price is explained by a cost approach (land share × official land price × multiplier + depreciated building cost from the government's standard construction-cost table) and by an income approach (net rent ÷ capitalization rate, default = 10-year Korean treasury yield). It shows ratios first (amounts for reference) and makes no verdicts; not an appraisal.
**https://henmoogi.github.io/house-price-breakdown/** - everything runs in the browser; nothing is sent to a server.

## 라이선스 License

[MIT](LICENSE). 무보증입니다. No warranty.
