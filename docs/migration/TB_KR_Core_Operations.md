---
sidebar_position: 1
---

# TB Core Operations

> Tamburins KR,JP 법인을 IIC OMS 로 통합합니다.  
> 기존 시스템에서 사용하시던 모든 기능은 신규 시스템에서도 동일하게 사용 가능합니다.      
> 이 문서는 **"기존에 여기서 하던 것, 이제 어디서 하면 되나요?"** 에 답하기 위한 안내입니다.  
> 오픈 시 사용법 마이그레이션을 위한 문서로 이후 변경되는 사항이 있을 수 있습니다.

## 🔒 Login & Account
 
| | 기존 시스템 | 신규 시스템 |
|--|------------|------------|
| **로그인 방식** | 브랜드·법인별로 **각각 별도 로그인** 필요 | **1회 로그인**으로 전체 접근 |
| **브랜드·법인 전환** | 다른 URL로 이동 후 재로그인 | 상단 **Brand & Corp** 드롭다운에서 즉시 전환 |
| **전환 시 페이지** | 처음부터 다시 시작 | 현재 보던 메뉴 그대로 유지, 데이터만 전환 |
 
**신규 시스템에서 브랜드·법인 전환하는 방법:**
 
1. 화면 상단 우측의 **Brand & Corp** 영역 클릭
2. 드롭다운에서 원하는 브랜드·법인 조합 선택
3. 페이지 새로고침 없이 해당 법인 데이터로 즉시 전환

#### 📹 <a href="https://drive.google.com/file/d/107bKYhSOBC6oniR9Y1PXStNxDkCFbFWH/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>


:::tip
Timezone 드롭다운도 함께 있어요. 해외 법인 담당 시 현지 시간 기준으로 데이터를 확인할 수 있어요.
:::
 
---

## 📎 Order

### Overview
 
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Order > Integrated Order list (상단 Summary) | **Order > Overview** |

#### ✅ 변경 내용
1. 대시보드가 Order / Claim 탭으로 구분. 
2. Order / Shipment / Claim 등 상세 영역으로 분리되어 현황 파악이 용이.

> 기존 시스템

![OMS Overview](/img/tb_overview.png)

> 신규 시스템
#### 📹 <a href="https://drive.google.com/file/d/1rfRH8UesjtUJUGShD1iRe8ajWfMCG6Uv/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>


### Order List

| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Order > Integrated Order list | **Order > Order List** |

#### ✅ 변경 내용
1. 상태 검색 필더 변경 - 기존에 status 검색으로 구분했지만 신규에서는 Order Status Filter + Fulfillment Status Filter 두 개의 별도 필터로 구분
2. 검색 조건 변경 - Issue, Manually Shipment, Recipient Phone 컬럼 제거

> 기존 시스템
![OMS Overview](/img/tb_orderlist.png)

> 신규 시스템

#### 📹 <a href="https://drive.google.com/file/d/1GHRh2cpE6IMLSUt7icIOG6G5GOe-Svww/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>

### Order Detail Tab
#### ✅ 변경 내용
1. Order Detail 에서 통합으로 확인하던 주문 관련 정보를 탭으로 분리
2. Tab 으로 주문, 클레임, 로그 의 상세 조회 가능
> 기존 시스템
![GM OMS Overview](/img/gm_oms_order_detail.png)

> 신규 시스템
![GM OMS Overview](/img/iic_oms_order_detail.png)


### Return, Exchange, Reshipment List
| 기존 시스템 | 신규 시스템 | 
|------------|------------|
| (없음) | **Order > Return, Exchange, Reshipment List** | 

#### ✅ 변경 내용
1. General Orders에서 통합으로 확인 가능하던 반품,교환,재발송이 별도 목록으로 분리.

> 신규 시스템
![GM OMS Overview](/img/iic_oms_list.png)

###  Export
#### ✅ 변경 내용
1. General Orders 에서 처리하던 Export 기능을 별도 메뉴로 분리

> 기존 시스템
![GM OMS Overview](/img/gm_oms_export.png)

> 신규 시스템
![GM OMS Overview](/img/iic_oms_export.png)
 
--- 

## ⌛ Order Status

> 주문 상태 값 변경   
> Order, Shipment, Return, Exchange 구분해서 상태 관리
 
### 주문 상태 비교표 (Legacy vs New)
 
> 신규 시스템에서 주문 상태는 **Order**와 **Shipment** 두 영역으로 분리되어 관리   
 
 
| Legacy | New · Order | New · Shipment | 설명 |
|--------|------------|---------------|------|
| Pre/Back | **Pending** | | 선물하기 주문 결제완료 (배송지 입력 전) |
| After | **Pending** | | 고객 결제완료 |
| Release | **Collected** | | 주문 재고 할당 (결제 완료 후 1시간) 혹은 할당 실패 |
| Confirmed | **Partly Confirmed** | | 주문 부분 재고 할당 성공 |
| Confirmed | **Partial Shipment Requested** | | 주문 부분 WMS 출고 지시 |
| Req-Shipping | | | 출고 지시 전 대기 상태 |
| Req-Allocation | **Shipment Requested** | **Picking Requested** | 주문 전체 WMS 출고 지시 |
| Allocation | | **Picked** | WMS 피킹 완료 |
| Packed | | **Packed** | WMS 패킹 완료 |
| Shipping | | **Shipped** | 창고에서 출고 완료 |
| Delivered | **Completed** | **Delivered**(`배송 종결값`) | 주문의 배송 전체 종결 |
| Before-Cancel | **Deleted** | | 출고 요청 전 취소 |
| Cancel/Req-Cancel | **Canceled** | **Canceled** (`배송 종결값`)| 출고 요청 후 취소 |
 

 
### 주요 변경 포인트
 
**1. 상태 영역 분리**
- Legacy는 Order 상태로 전체 흐름을 관리했지만, 신규에서는 **Order**(주문 수집·확정)와 **Shipment**(출고·배송)로 분리
- Req-Allocation 하나였던 상태가 신규에서는 `Shipment Requested`(Order 영역) + `Picking Requested`(Shipment 영역) 두 개로 표현
 
**2. Confirmed → 2개로 세분화**
- Legacy의 `Confirmed`는 신규에서 상황에 따라 두 가지로 분리
  - 부분 재고 할당 성공 시 → `Partly Confirmed`
  - 부분 WMS 출고 지시 시 → `Partial Shipment Requested`

> 부분할당 (Partly Confirmed) 시 처리
:::note
`[Partly Confirmed]` 상태에서는 운영자가 출고 혹은 취소를 선택해서 관리해야합니다.
:::
#### 📹 <a href="https://drive.google.com/file/d/1ueoyuWwkNyafqdEpyF1TFzgd0n6ENuw-/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>


### 클레임 상태 비교표 (Legacy vs New)
> 반품  

| Legacy | New | 설명 |
|--------|------------|-----|
| ReqReturn | **Pending** | 반품신청완료 |
| Returning | | 반품 접수 대기 중 |
| ReqPickup | **Pickup Requested** | 반품 접수 완료 |
|  | **Pickup Ongoing** | 픽업 진행 중 |
| Return | **Received** | 입고 확정 대기 |
| Refund | **Refund** | 입고완료, 고객환불 |

> 교환  
> New 에선 Inspected 이후 자동 재출고 진행

| Legacy | New | 설명 |
|--------|------------|-----|
| Req-Exchange | **Pending** | 교환신청완료 |
| Exch-Returning | | 교환 접수 대기 중 |
| Exch-ReqPickup | **Pickup Requested** | 교환 접수 완료 |
| | **Pickup Ongoing** | 픽업 진행 중 |
| Exch-Return | **Received** | 입고 확정 대기 |
| Exchange | **Inspected** | 입고완료, 재출고 전|


👉 주문 상태 코드에 대한 자세한 내용은 [Status Codes](/docs/reference/status-codes) 문서를 참고하세요.

--- 

## 📢 Claim Handling
### Cancel

#### ✅ 변경 내용
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Req-Allocation 상태에서 주문 취소 가능 - 'Cancel Order' 버튼 사용 (부분 or 전체 취소) | Pending 부터 Shipment 상태가 Picking Requested 상태까지 전까지 'Cancel Order' 가능 (부분 or 전체 취소)|
|  | Shipment 상태가 Picking Requested 상태에서 'Cancel Shipment' 가능 (출고 전체 취소)|

> 기존 시스템

![GM OMS Overview](/img/gm_oms_cancel.png)

> 신규 시스템

#### 📹 <a href="https://drive.google.com/file/d/1hAjB7lYmQ-IZqXa2CeKfZURHoKq0S3Lj/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>



### Claim 처리 (Return / Exchange / Reshipment)
 
#### ✅ 변경 내용

1. Change Status 버튼은 Register Claim 으로 변경 
2. Register Claim 내 Return, Exchange, Reshipment, Force Refund 등 모든 Claim 지원
3. Pickup Option 및 Force Refund 기능 추가
    - [Pickup Option > Do Not Request Pickup] : 이미 입고된 반품 수량 혹은 제품이 다를 경우  
    - [Force Refund] : 고객 강성 혹은 불량으로 인해 입고 없이 환불처리

> 접수방식  

| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Order > Change Status | **Order > Register Claim**|
| Order > Manually-Shipemnt | **Order > Register Claim > Reshipment**|

> 신규 시스템

#### 📹 <a href="https://drive.google.com/file/d/1-SNRGJRRoQXKi9KyRQUmrs8FKWLVU_sI/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>

---

#### Pickup Option 선택

주문 상세에서 **Register Claim → Claim Type을 Return, Exchange**로 선택하면 **Pickup Option**이 함께 나타납니다. 이 옵션으로 OMS가 회수(픽업) 지시를 보낼지 여부를 결정합니다.

| Pickup Option | 동작 | 사용 시점 |
|---------------|------|-----------|
| **Request Pickup** | 회수(픽업) 지시를 진행합니다. | 일반적인 반품 — 회수가 필요한 경우 |
| **Do Not Request Pickup** | 픽업 없이 반품을 생성합니다. | 이미 수거가 완료됐거나 WMS로부터 수거 상태를 수신할 수 있는 경우 |

**Do Not Request Pickup**을 선택하면 이미 수거된 **Tracking Information(반송장 정보 — Carrier·송장번호)**을 입력합니다. 주로 다음과 같은 경우에 사용합니다.

- 이미 수기로 WMS에 제품이 입고·처리 완료되어, 시스템상으로만 환불하면 되는 경우
- 고객이 직접 반송을 진행한 경우
- 입고된 제품이 신청한 제품과 다를 때, 기존 반품을 취소하고 입고된 제품을 재선택해 반품을 신청하는 경우

:::tip Do Not Request Pickup vs. Force Refund
둘 다 **픽업 요청 없이 반품을 생성**한다는 점은 같지만, **WMS에서 반품 처리 상태를 수신할 수 있는지**가 다릅니다.

- **수신 가능** → **Do Not Request Pickup** + Tracking Information 입력 (입고·검수 후 환불)
- **수신 불가** → **Force Refund**(강제 환불, WMS 상태 수신 없이 즉시 환불)
:::

---

#### 반품 상세의 접수 방식 확인 (Pickup / Return Method)

반품은 접수 경로에 따라 회수 방식이 다릅니다. 반품 상세 화면의 **Pickup** 필드와 **Return Method**로 어떤 방식으로 접수된 건인지 구분할 수 있습니다.

| 접수 케이스 | Pickup | Return Method |
|-------------|--------|---------------|
| **강제환불(Force Refund)** | `Not Requested` | `FORCE REFUND` |
| **Return + 픽업 미요청** | `Not Requested` | `PARCEL` |
| **Return + 픽업 요청** | `Requested` | `PARCEL` |

- **Pickup**: 회수(픽업) 지시를 보낸 건인지 여부 — `Requested` / `Not Requested`
- **Return Method**: 회수 수단 — `PARCEL`(택배 회수) / `FORCE REFUND`(회수 없는 강제환불)
- 강제환불 건은 반품 상세 상단에 **`FORCE REFUND`** 가 함께 표시되며, **엑셀 Export 시에도 강제환불 여부를 확인할 수 있습니다.**

![pickup Info](/img/pickup_info.png)


---

#### 반품 취소
- 회수가 완료되기 전이라면 반품을 취소할 수 있습니다.
- 반품 취소 확정 시점에 각 연관 시스템으로 취소정보가 전송됩니다.
- 취소 방법
  - RETURN 탭에서 "Cancel Return" 버튼을 클릭하고 확인 시 반품이 취소됩니다.
- 취소가능 시점
  - PARCEL: Pending / Pickup Requested / Pickup Ongoing / Received 단계에서 취소 가능

#### 교환 취소
- 검수가 시작되기 전까지는 교환을 취소할 수 있습니다.
- 취소 방법
  - EXCHANGE 탭에서 "Cancel Exchange" 버튼을 클릭합니다.
- 취소가능 시점
  - 취소 가능 상태: Pending / Pickup Requested / Pickup Ongoing / Received
  - Inspected 이후(검수 완료·새 상품 출고 진행)에는 취소할 수 없습니다.

:::tip 취소 처리 사용시점
WMS - OMS 간 데이터 싱크를 위해 WMS 에 전송한 데이터를 변경해야하는 경우 (오입고, 미처리, 교환-반품 전환 등...) 기존 반품,교환 정보를 취소하고 진행해야합니다.
:::

---

#### 교환 입고 수기 Grading 
  - 교환 제품이 입고되고 [Received] 상태일 때 'Inspect' 버튼 활성화
  - Inspect 클릭 시 제품 별로 Grading 처리할 수 있는 모달 노출
  - 전체 Grading 이후 Confirm 시
    - 진행 중인 교환 출고가 없다면 교환출고 자동 진행

#### 📹 <a href="https://drive.google.com/file/d/1eUtG6Sc7NMs_AkCibPJa01_MFK_JkFRv/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>

---

## 📦 Stock

### 재고 프로세스
#### ✅ 기본정보
| / | 신규 시스템 |
|-----|------------|
| ERP 재고 수신 | 하루 1번 분배 |
| 채널재고 자동 분배 |  하루 1번 분배 |
| 채널재고 수동 이동 |  채널에 재고이동 필요 시 항상 가능 |
| ERP 변동재고 수신 |  온라인 창고로 재고 이동 시 |

### 재고 조회
#### ✅ 변경 내용
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Inventory > Status/Distribution | **Stock > Overview**|

- Online Stock Setting / Channel Stock Setting 탭으로 구분
   - [Online Stock Setting] : 전체 재고에 대한 처리
   - [Channel Stock Setting] : 채널에 분배된 재고에 대한 처리 

### 채널 재고 분배 비율설정

#### ✅ 변경 내용
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Inventory > Channel Distribution Rate + Product Distribution Rate| **Stock > Distribution Setting**|

- 채널별, 제품별 분배 비율설정이 'Distribution Setting' 하나의 메뉴로 통합하고 탭으로 구분
    - [Channel Default Rate] 탭 : 채널 별 기본 분배 비율설정
    - [Product Rate] 탭 : 제품 별 비율 설정

> 신규 시스템

#### 📹 <a href="https://drive.google.com/file/d/10s4eoyF5_4bFRcXDRsc842Vl-enuyOiQ/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>


### 안전재고 설정
- 안전재고? ::  온라인 재고 중 채널에 분배하지 않을 재고 
  - 안전재고 설정 시 채널 분배 수식 :: (온라인 재고 - 안전재고) * 채널 별 분배비율

#### ✅ 변경 내용
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Inventory > Safety Stock | **Stock > Online Stock Setting 탭 내 'Change Safety Stock'**|

> 기존 시스템
#### 📹 <a href="https://drive.google.com/file/d/1Aq7yHJAv0hzb7f3Q2-cqCezxJD9ZFsgg/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>>

> 신규 시스템
#### 📹 <a href="https://drive.google.com/file/d/1kh7fjXzkOBICnNUd5sx6xVxUft7sRq2J/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>

### 변동재고 설정

#### ✅ 변경 내용
| 신규 시스템 |
|------------|
| **Stock > Channel Stock Setting 탭 내 'ERP Update'**|

1. 기능 정의
    - 가용 재고가 ERP 상에는 있으나 OMS 에 없는 경우 이동한 변동재고를 즉시 수신받아 사용
2. ERP Update 필드 정의
    ERP 내 온라인 창고로 이동한 재고를 즉시 수신하여 ERP Update 항목에 표현

> 신규 시스템

![GM OMS Overview](/img/iic_oms_erpupdate.png)


### 재고 채널 전송 여부 설정

#### ✅ 변경 내용
| 기존 시스템 | 신규 시스템 |
|------------|------------|
| Inventory > Unlink | **Stock > Channel Stock Setting 탭 내 'Change Channel Send Status'**|

- 기능정의 : 마감재고 수신 후 채널분배 시 채널에 재고의 전송여부를 설정

> 신규 시스템

#### 📹 <a href="https://drive.google.com/file/d/1WNKHbfG5H3xsoIh-0b5uxPVFX7Ows-rs/view?usp=sharing" target="_blank" rel="noopener noreferrer">Guide 영상 보기</a>

--- 
## 📄 Promotion 

> 주문이 조건에 맞으면 무상 제품(사은품·패키지)을 **0원 상품으로 주문에 자동 추가**하는 기능입니다.  
> 프로모션은 **OMS 에서 등록·관리**하고, 공홈 적용 프로모션은 OMS 가 공홈으로 전송합니다.  
> 아래는 화면을 보며 순서대로 확인할 수 있도록 정리한 내용입니다. 상세 사용법은 👉 [프로모션 메뉴얼](/docs/promotion/promotion-overview)

| 순서 | 주제 | 화면 |
|:---:|------|------|
| 1 | 프로모션 기본 개념 | (메뉴얼) |
| 2 | 프로모션 목록 조회 | Promotion > Promotion List |
| 3 | 프로모션 등록 | Promotion List > + Add Promotion |
| 4 | 수정 · 종료 · 삭제 | 프로모션 상세 |
| 5 | 템플릿 · 멀티 등록 | Promotion > Template |
| 6 | 주문 · 재고에서 확인 | Order Detail |

---

### 1. 프로모션 기본 개념

#### ✅ 프로모션 = 조건(Target) + 증정(Reward) + 기간 + 채널

| 구분 | 질문 | 예시 |
|------|------|------|
| **Target** | **무엇을 사면** 증정하나요? | 핸드크림 A 를 사면 / 5만원 이상 사면 / 무엇이든 사면 |
| **Reward** | **무엇을 증정**하나요? | 미니 향수 1개 / 하트 패키지 |

#### ✅ Promotion Type 2가지

| 타입 | 증정품 | 채널 선택 | 증정 수량 | Target Type |
|------|--------|-----------|-----------|-------------|
| **GWP** (Gift With Purchase) | 사은품(제품) | **1개만** | Total / Alert **입력** (OMS 에서 관리) | Specific Product / Order Amount / All Product |
| **Packaging Benefit** | 패키지 (예: 하트 패키지) | **여러 개** | **제한 없음** | Specific Product / All Product |

#### ✅ 프로모션 상태 5가지

| 상태 | 의미 | 주문 적용 |
|------|------|:--------:|
| **Draft** | 임시 저장. 기간이 되어도 **적용되지 않음** (공홈 전송도 안 함) | ❌ |
| **Scheduled** | 저장 완료, 시작일 대기 중 | ❌ |
| **Active** | 진행 중 | ✅ |
| **Ended** | 종료일 경과 / 증정 재고 소진 / **Force Stop**. **재개 불가** | ❌ |
| **Deleted** | 삭제됨. 조회만 가능, 수정·복구 불가 | ❌ |

- **Save** 하면 기간에 따라 **Scheduled** 또는 **Active** 로 자동 설정되고, 이후 상태는 시간·재고에 따라 자동으로 바뀝니다.

👉 상세 : [프로모션 개요](/docs/promotion/promotion-overview)

---

### 2. 프로모션 목록 조회

> 화면 : **Promotion > Promotion List**

#### ✅ 기본 조회 조건

- 진입 시 **Status = Active**, **Promotion Period = 오늘 기준 ±3개월** 로 자동 조회됩니다.
- 상단 **Brand & Corp** 의 프로모션만 보이며, 바꾸면 자동으로 다시 조회됩니다.
- 원하는 프로모션이 안 보이면 **Status** 와 **Brand & Corp** 를 먼저 확인하세요.

#### ✅ 검색

| 검색 항목 | 사용 방법 |
|-----------|-----------|
| **Search** | ID / Title / Created By / Updated By / Reward·Target 의 Product Name · SKU Code · SAP Code |
| **Promotion Period** | 검색 기간과 프로모션 기간이 **하루라도 겹치면** 조회 |
| **Status** | Scheduled / Active / Ended / Draft / Deleted |
| **Channel** | 현재 Brand & Corp 의 채널 |

- **Title** : 키워드 1개, **2글자 이상**, 부분일치
- Title 외 항목 : **줄바꿈으로 여러 키워드** 검색 가능 (SAP Code 목록 붙여넣기)

#### ✅ 목록 컬럼

| 컬럼 | 설명 |
|------|------|
| **Target Type** | Specific Product / Order Amount / All Product |
| **Reward Product** | 증정 제품 (`제품명 · SKU`). Order Amount 는 구간별로 잔여가 가장 적은 제품 1개 |
| **Stock (Remaining / Total)** | 증정 잔여 / 전체. **조회 시점 기준** → 최신 수량은 **Search / Refresh**. 패키지는 `-` |
| **Trigger Channels** | 적용 채널 (3개 초과 시 `+n more`) |
| **Created By / Updated By** | 등록자(Import 는 `import`) / 마지막 수정자 |

#### ✅ 화면에서 같이 보여줄 기능

| 기능 | 설명 |
|------|------|
| **Calendar View** | `N results` 옆 토글. 월 캘린더에 기간을 막대로 표시, 상시 프로모션은 상단 **Always-on** 영역에 따로 표시. 클릭 → 요약 패널 → **Open Promotion** |
| **Export** | 현재 검색 결과 전체를 엑셀로 다운로드 |
| **Import** | **Download Template** 으로 양식 받기 → **Upload Excel** → **Draft** 로 일괄 생성. 오류 행만 건너뛰고 `Row N: 오류 항목` 으로 안내 |

👉 상세 : [프로모션 목록](/docs/promotion/promotion-list)

---

### 3. 프로모션 등록

> 화면 : **Promotion List > + Add Promotion**

#### ✅ 등록 순서

1. 상단 **Brand & Corp** 확인
2. **Basic Info** : Promotion Name(50자), Promotion Type, Promotion Goal, Start / End DateTime(분 단위, 시작일 과거 불가), 필요 시 **Always On**
3. **Sales Channel** : GWP 는 1개, Packaging Benefit 은 여러 개
4. **Target** : 무엇을 사면?
5. **Reward** : 무엇을 증정? (GWP 는 수량 입력)
6. **Apply Simulation** 으로 확인
7. **Change Status > Save** (또는 Draft)

:::danger Brand & Corp 는 저장 후 변경할 수 없습니다
저장 전에 바꾸면 입력값이 모두 초기화되고, 저장 후에는 상태와 관계없이 변경할 수 없습니다.
:::

#### ✅ Target Type 3가지

| Target Type | 이럴 때 사용 | 설정 |
|-------------|-------------|------|
| **Specific Product** | 특정 제품을 사면 | Target Product → **Any / All** → **Purchase Quantity**(1~99) → **Reward Basis** |
| **Order Amount** | 주문 금액 구간별로 (**GWP 전용**) | **+ Add Range**(최대 5개) → 구간별 Reward → 필요 시 Excluded Product |
| **All Product** | 무엇이든 사면 | 필요 시 Excluded Product → **Reward Basis** |

**Any / All 예시** — Target Product A, B / Purchase Quantity 2

| 구매 | **Any** (합쳐서 2개 이상) | **All** (A·B 세트 2개 이상) |
|------|:----:|:----:|
| A 1개 | ❌ | ❌ |
| A 1개 + B 1개 | ✅ | ❌ |
| A 2개 | ✅ | ❌ |
| A 2개 + B 2개 | ✅ | ✅ |

**Reward Basis** — Target 제품 3개 구매 시

| 선택 | 증정 |
|------|------|
| **Per order** (주문당 1세트) | 1개 |
| **Per product quantity** (구매 수량만큼) | 3개 |

- Packaging Benefit 은 **Per product quantity 고정**입니다.

**Order Amount 예시** — KR 법인

| 구간 | 주문 금액 | 증정 |
|------|-----------|------|
| Range 1 | `KRW 50,000 ≤ ~ < KRW 100,000` | 미니 핸드크림 |
| Range 2 | `KRW 100,000 ≤ ~ Unlimited` | 퍼퓸 샘플 세트 |

- 주문 금액이 속한 **한 구간만** 증정 (12만원 → Range 2 만)
- 하한 포함 ~ 상한 미포함, 구간 경계는 자동 연결, 무제한은 마지막 구간만
- **Excluded Product** 는 금액 계산에서 제외 (쇼핑백으로 금액 채우기 방지)

:::tip 제품 검색
Product name / SAP Code / ModelPack2 선택 후 입력. **입력 전에는 목록이 보이지 않습니다.**  
키워드 1개 → 부분일치 / 2개 이상(줄바꿈) → 정확일치
:::

#### ✅ Reward 설정

| 항목 | 설명 |
|------|------|
| **Reward Type** | **Default Gift** : 등록 제품 모두 증정 / **Option Select** : 고객이 1개 선택, **공홈 채널 전용**, 최대 10개 (All Product 는 항상 Default Gift) |
| **Total / Alert** (GWP) | 총 증정 수량 / 알림 기준 수량. **Sold · Remaining** 은 자동 계산 |
| **Shared SKU Inventory** (Order Amount) | 구간이 달라도 같은 SKU 는 수량을 **한 번만** 입력, 모든 구간이 공유 |
| Packaging Benefit | 패키지(PACKAGE) 제품만 검색, 수량 입력 없음 |

#### ✅ 저장

| 버튼 | 동작 |
|------|------|
| **Draft** | 필수값 없이 임시 저장. **기간이 되어도 적용 안 됨** |
| **Save** | 필수값 검증 → 우측 **Summary** 강조 → 확인 팝업 → 기간에 따라 Scheduled / Active |

👉 상세 : [프로모션 등록·수정](/docs/promotion/promotion-create)

---

### 4. 수정 · 종료 · 삭제

> 화면 : 목록에서 프로모션 클릭 → 상세 화면 → **Change Status**

#### ✅ 상태별 가능한 작업

| 상태 | 수정 가능 범위 | Save | Force Stop | Delete |
|------|---------------|:----:|:----------:|:------:|
| **Draft** | 전체 (Brand & Corp 제외) | ✅ | - | ✅ |
| **Scheduled** | 전체 (Brand & Corp 제외) | ✅ | - | ✅ |
| **Active** | 종료일, Total / Alert, Target Product **추가** | ✅ | ✅ | - |
| **Ended / Deleted** | 조회만 | - | - | - |

:::warning 진행 중(Active) 프로모션
- 종료일은 **현재 시각 이후**로만 변경 (Always On 이면 변경 불가)
- Target Product 는 **추가만** 가능, 기존 제품 삭제 불가
- 증정품 · 제외 제품을 바꾸려면 **Force Stop 후 새로 등록**
:::

| 작업 | 방법 | 결과 |
|------|------|------|
| **Force Stop** | Active 상세 → Change Status > Force Stop → Confirm | 즉시 **Ended**, 이후 결제 주문 미적용, 재개 불가 |
| **Delete** | Draft / Scheduled 상세 → Change Status > Delete → `delete` 입력 | **Deleted**, 조회만 가능 |

---

### 5. 템플릿 · 멀티 등록

> 화면 : **Promotion > Template**

- 템플릿 = **Basic Info · Target · Reward** 만 저장 (기간 · 채널 · 증정 수량은 저장하지 않음)
- 만드는 방법 : **+ New Template** 또는 등록 화면의 **Save as Template**
- 불러오기 : 등록 화면의 **Load Template** (신규 등록 · Draft 에서만)

#### ✅ Multi Register (여러 채널 한 번에 등록)

1. 템플릿 카드 **Multi Register**
2. 채널 체크 → 채널마다 행 1개 (= 프로모션 1건)
3. 행마다 이름 · Start / End 입력, 같은 채널 기간 나누기는 **+ Period**
4. 등록 → 모두 **Draft** 로 생성
5. 각 프로모션에서 **Total / Alert 입력 후 Save** 해야 적용

:::tip
GWP 는 채널을 1개만 고를 수 있으니, 같은 GWP 를 여러 채널에서 진행할 땐 Multi Register 를 사용하세요.
:::

👉 상세 : [프로모션 템플릿](/docs/promotion/promotion-template)

---

### 6. 주문 · 재고에서 확인

> 화면 : **Order > Order List > 주문 상세**

| 항목 | 내용 |
|------|------|
| GWP | 별도 아이템(행)으로 표시, 창고에 **제품 라인**으로 전송 |
| Packaging Benefit | 구매 제품 **하위 구성품**으로 표시, 창고에 **묶음 코드**로 전송 (반품 시 회수 불필요) |

| 증정 재고 | 동작 |
|-----------|------|
| 관리 기준 | **SAP 재고와 별개**, 프로모션에 입력한 수량 |
| 주문 접수 | 즉시 차감 |
| 주문 취소 | 복구 |
| 반품 | **복구 안 됨** |
| 재고 소진 | 프로모션 자동 **Ended**, 이후 주문은 증정품 없이 정상 수집 |

