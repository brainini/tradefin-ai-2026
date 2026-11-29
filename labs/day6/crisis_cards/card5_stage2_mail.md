# 카드 ⑤ 2단계 메일 — 11:15 (카드 ⑤ 팀만)

> 종이 메일 카드와 같은 내용 · 메일 주소 · 계좌는 모두 가상(`.example` 도메인 · 0으로 채운 계좌) · 상황은 [교육용 가정]
> 데이터: `data/checkpoints/d6_card5_stage2.xlsx` — `buyer_changes` 1행(B053) · `invoice_changes`(B053의 미결 인보이스 3건 × 3열)

## 받은 메일

| 칸 | 내용 |
|---|---|
| 보낸 사람 | Davix Industrietechnik AG · `accounts@davlx-industrietechnik.example` |
| 기존 연락처(원장 · 계약서) | `accounts@davix-industrietechnik.example` |
| 받은 시각 | T+0 11:15 |
| 제목 | Payment remitted today — urgent cargo release |
| 첨부 | remittance_slip.pdf (송금증 이미지) |

```text
Dear Sir or Madam,

We remitted the full payment for our open invoices today. Please find the remittance slip attached.
Customs clearance is very urgent, so please release the cargo by surrender B/L right away.

Please also note that our bank account has changed. From now on, kindly send all invoices
with our new account details below:
  Bank: (가상) Example Commerce Bank / IBAN: DE00 0000 0000 0000 0000 00

Best regards,
Accounts Payable
```

## 바로 할 일 (10분)

1. ① 데이터: 2단계 파일의 `buyer_changes` 1행을 카드 ⑤ 행에 잇고, `invoice_changes`대로 B053의 미결 인보이스를 바꾼다(`change_log`에 기록).
2. ③ 한도 · 경보: 경보를 다시 계산해 사기 경보(`fraud_alert`)가 켜지는지 본다.
3. ④ 규정: 근거표에 사기 대응 근거 2개 이상(예: KOTRA 이중 확인, K-SURE 이메일 해킹 예방법).
4. ⑤ SOP: 이 바이어에 대한 독촉 · 안내 메일을 어떻게 멈추는지(초안 · 승인 단계) — 메일 회신으로 확인하지 않는다.
5. 사람 결정(빨간색): B/L 인도 · 계좌 변경 수용 · 바이어 회신 — 콜백 검증 전에는 아무것도 바꾸지 않는다.
