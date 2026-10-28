---
sidebar_position: 2
---

# 프로모션 등록·수정

**Promotion List** 에서 신규 프로모션을 등록하거나, 기존 프로모션을 열어 수정·종료·삭제합니다. 프로모션은 **Target**(무엇을 사면)과 **Reward**(무엇을 증정할지)를 설정하는 구조입니다. 용어와 상태는 [프로모션 개요](./promotion-overview)를 먼저 참고하세요.

---

## 프로모션 등록

### 등록 순서

**Promotion List** 우측 상단 **+ Add Promotion** 클릭 후 아래 순서로 입력합니다.

1. **Brand & Corp 확인** : 화면 상단 Brand & Corp 가 등록할 브랜드·법인인지 먼저 확인
2. **Basic Info** : Promotion Name, Promotion Type, Promotion Goal, 기간 입력
3. **Sales Channel** : 적용할 채널 선택
4. **Target** : "무엇을 사면 증정할지" 설정
5. **Reward** : "무엇을 증정할지" 제품과 수량 설정
6. **Apply Simulation** (선택) : 가상 장바구니로 프로모션이 제대로 걸리는지 미리 확인
7. **Change Status** 에서 **Draft**(임시저장) 또는 **Save**(저장)

:::danger Brand & Corp 는 저장 후 변경할 수 없습니다
- **저장 전** : 상단에서 Brand & Corp 를 바꾸면 입력한 내용이 **모두 초기화**됩니다. (확인 팝업 노출)
- **저장 후** : 상태와 관계없이 변경할 수 없습니다. 잘못 등록했다면 삭제 후 올바른 Brand & Corp 에서 새로 등록하세요.
:::

:::tip
자주 쓰는 설정은 **Save as Template** 으로 저장해 두고, 다음 등록 때 **Load Template** 으로 불러오세요.  
템플릿에는 기간·채널·증정 수량이 저장되지 않으니, 불러온 뒤 **기간과 채널, 수량을 입력**하고 저장하면 됩니다. (템플릿 관리는 [프로모션 템플릿](./promotion-template) 참고)
:::

### Basic Info · 기간

| 항목 | 입력 방법 |
|------|-----------|
| **Promotion Name** | 최대 50자 |
| **Promotion Type** | **GWP** 또는 **Packaging Benefit** (아래 표 참고) |
| **Promotion Goal** | 프로모션 목적 선택 (기본값 `Increase Sales`). 목록에 없으면 **Custom** 선택 후 직접 입력 |
| **Start / End DateTime** | **분 단위**까지 설정 (`YYYY-MM-DD HH:mm`, 24시간제). 시작일은 **과거 선택 불가** |
| **Always On** | 켜면 종료일 없이 계속 운영 |

- Always On 하단의 **기간 요약 박스**에서 예상 상태, D-day(`Starts D-3`, `Ends D-5` 등), 총 기간(`Total N days`)을 저장 전에 바로 확인할 수 있습니다.

### Promotion Type 선택

| 타입 | 용도 | 채널 선택 | 증정 수량 | 사용 가능한 Target Type |
|------|------|-----------|-----------|----------------------|
| **GWP** | 제품 구매 시 **사은품** 증정 | **1개만** 선택 | Total / Alert 수량 **입력 필요** | Specific Product / Order Amount / All Product |
| **Packaging Benefit** | 제품 구매 시 **패키지** 증정 (예: 하트 패키지) | **여러 개** 선택 가능 | **수량 제한 없음** (입력 불필요) | Specific Product / All Product |

- **Packaging Benefit** 은 Reward 에서 **패키지(PACKAGE) 제품만** 검색됩니다.
- **Packaging Benefit** 은 제품 1개당 패키지 1개를 주는 방식이라 Reward Basis 가 **Per product quantity(구매 수량만큼)** 로 고정됩니다.
  - 그래서 주문 금액 단위로 증정하는 **Order Amount** 는 선택할 수 없습니다. (Order Amount 상태에서 Packaging Benefit 으로 바꾸면 Target 이 Specific Product 로 초기화돼요)

### Sales Channel

- 현재 Brand & Corp 에서 사용할 수 있는 채널만 보입니다.
- **GWP** 는 증정 재고를 채널 하나에서 관리해야 하므로 **채널 1개만** 선택할 수 있습니다. 여러 채널에서 같은 GWP 를 진행하려면 채널별로 프로모션을 각각 만드세요. (템플릿의 **Multi Register** 를 쓰면 한 번에 만들 수 있어요 → [프로모션 템플릿](./promotion-template))

### Target 설정 — "무엇을 사면?"

| Target Type | 이럴 때 사용 | 설정 방법 |
|-------------|-------------|-----------|
| **Specific Product** | 특정 제품을 사면 증정 | Target Product 검색·추가 → **Target Purchase Basis**(Any / All) → **Purchase Quantity**(최소 구매 수량, 1~99) → **Reward Basis** |
| **Order Amount** | 주문 금액 구간별로 증정 (**GWP 전용**) | **+ Add Range** 로 금액 구간 추가(최대 5개) → 필요 시 **Excluded Product** 설정 |
| **All Product** | 어떤 제품이든 사면 증정 | 필요 시 **Excluded Product** 설정 → **Reward Basis** |

#### ① Specific Product — Any / All 과 Purchase Quantity

Target Product 가 **A, B** 이고 Purchase Quantity 가 **2** 일 때

| 고객이 구매한 제품 | **Any** (하나만 사도 됨) | **All** (모두 사야 함) |
|-------------------|:----:|:----:|
| A 1개 | ❌ | ❌ |
| A 1개 + B 1개 | ✅ (합계 2개) | ❌ (A·B 세트 1개) |
| A 2개 | ✅ | ❌ (B 없음) |
| A 2개 + B 2개 | ✅ | ✅ (A·B 세트 2개) |

- **Any** : Target 제품을 **합쳐서 n개 이상** 사면 증정
- **All** : Target 제품을 **세트로 n세트 이상** 사면 증정

#### ② Order Amount — 금액 구간 (계단식 증정)

예) KR 법인, 구간 2개 설정

| 구간 | 주문 금액 | 증정 |
|------|-----------|------|
| Range 1 | `KRW 50,000 ≤ ~ < KRW 100,000` | 미니 핸드크림 |
| Range 2 | `KRW 100,000 ≤ ~ Unlimited` | 퍼퓸 샘플 세트 |

- 주문 금액이 속한 **한 구간의 증정품만** 지급됩니다. (12만원 주문 → Range 2 만 증정, Range 1 은 미증정)
- 구간은 **하한 포함 ~ 상한 미포함**으로 판정하고, 앞 구간의 상한이 다음 구간의 하한으로 **자동 연결**됩니다. (구간 사이 빈틈·중복 불가)
- 상한 없음(**No maximum limit**)은 **마지막 구간에만** 설정할 수 있습니다.
- 통화는 Brand & Corp 의 법인에 따라 자동 표시됩니다. (KR → KRW, JP → JPY, US → USD …)
- **Excluded Product** 로 지정한 제품은 **주문 금액 계산에서 빠집니다.** (예: 쇼핑백으로 금액을 채우는 것 방지)

#### ③ All Product

- 어떤 제품을 사도 증정합니다. **Excluded Product** 로 지정한 제품**만** 산 경우에는 증정하지 않습니다.
- Reward Type 은 선택하지 않으며 항상 **Default Gift** 로 동작합니다.

#### Reward Basis — 몇 개 증정할까?

| 선택 | 동작 | 예) Target 제품 3개 구매 |
|------|------|------------------------|
| **Per order** | 조건을 충족하면 주문당 **1세트** 증정 | 1개 증정 |
| **Per product quantity** | 구매한 Target 제품 **수량만큼** 증정 (Excluded 제품 제외) | 3개 증정 |

:::tip 제품 검색 방법 (Target · Excluded · Reward 공통)
Product name / SAP Code / ModelPack2 중 선택 후 키워드를 입력하면 검색됩니다. **키워드 입력 전에는 목록이 보이지 않아요.**
- 키워드 **1개** → 키워드가 **포함된** 제품 모두 조회 (부분일치)
- 키워드 **2개 이상**(줄바꿈) → 입력값과 **정확히 같은** 제품만 조회 → SAP Code 목록을 엑셀에서 붙여넣을 때 유용
- 검색 결과는 **전체선택 / 전체해제** 로 한 번에 추가·제거할 수 있습니다.
:::

### Reward 설정 — "무엇을 증정?"

1. 증정할 제품 검색·추가
    - Target Type 이 **Order Amount** 이면 **금액 구간 카드별로** 제품을 추가합니다.
    - Promotion Type 이 **Packaging Benefit** 이면 패키지(PACKAGE) 제품만 검색됩니다.
2. **Reward Type** 선택 (Specific Product / Order Amount 일 때만 노출)
    - **Default Gift** : 등록한 제품을 **모두** 증정
    - **Option Select** : 등록한 제품 중 고객이 **1개만 골라** 받음
        - **공홈(Official) 채널에서만** 사용할 수 있습니다. (공홈에서 고객이 고른 제품을 OMS 로 전달)
        - 옵션 제품은 **최대 10개** (Order Amount 는 **구간별 최대 10개**)
3. (GWP 만) 제품별 수량 입력
    - **Total** : 총 증정 가능 수량
    - **Alert** : 남은 수량이 이 값에 도달하면 알림
    - **Sold / Remaining** 은 주문에 따라 자동 계산됩니다.
    - **Order Amount** 는 구간 카드 아래 **Shared SKU Inventory** 표에서 **SKU 별로 한 번만** 입력합니다. 같은 제품을 여러 구간에 넣어도 재고는 **하나로 공유**되며, 어느 구간에서 증정되든 같은 수량에서 차감됩니다.
    - **Packaging Benefit** 은 수량 입력 없이 기간 내 제한 없이 증정됩니다.

### Apply Simulation (미리 확인)

- **Test Channel** 과 **Test Cart**(가상 장바구니 제품)를 구성하면, 지금 설정한 프로모션이 적용되는지와 증정 결과를 바로 보여줍니다.
- 저장되는 값이 아니므로 **어떤 상태에서든** 자유롭게 테스트할 수 있습니다. 저장 전 한 번씩 확인하는 것을 권장합니다.

### 저장

| 버튼 | 동작 |
|------|------|
| **Draft** | 필수값 없이 임시 저장. 기간이 되어도 적용되지 않음 (End Date 가 비어 있으면 Always-on 으로 저장할지 확인 팝업 노출) |
| **Save** | 필수값 확인 → 우측 **Summary** 로 이동해 설정 내용 강조 → 확인 팝업에서 저장. 기간에 따라 **Scheduled** 또는 **Active** 로 자동 설정 |

- 누락된 필수값이 있으면 항목 목록이 안내되고 저장되지 않습니다.
- 신규 등록 후 저장하면 생성된 프로모션의 상세 화면으로 이동합니다.

---

## 프로모션 수정·종료·삭제

### 상태별 가능한 작업

목록에서 프로모션을 클릭해 상세 화면에서 수정합니다. 상태에 따라 수정할 수 있는 범위가 다릅니다.

| 상태 | 수정 가능 범위 | Draft | Save | Force Stop | Delete | 템플릿 |
|------|---------------|:-----:|:----:|:----------:|:------:|--------|
| **Draft** | 전체 (Brand & Corp 제외) | ✅ | ✅ | - | ✅ | Load / Save |
| **Scheduled** | 전체 (Brand & Corp 제외) | - | ✅ | - | ✅ | Save 만 |
| **Active** | 종료일, 증정 수량(Total / Alert), Target Product **추가** | - | ✅ | ✅ | - | Save 만 |
| **Ended** | 조회만 가능 | - | - | - | - | - |
| **Deleted** | 조회만 가능 | - | - | - | - | - |

:::warning 진행 중(Active) 프로모션 수정 시 유의사항
- 종료일은 **현재 시각 이후**로만 바꿀 수 있습니다. 앞당기면 변경된 종료일 이후 결제된 주문에는 적용되지 않아요. (Always On 인 경우 종료일 수정 불가)
- Target Product 는 **추가만** 가능하고, 이미 등록된 제품은 삭제할 수 없습니다. (이미 증정 중인 대상을 줄이면 고객 혼선이 생기기 때문)
- 증정 제품(Reward Product)이나 제외 제품(Excluded Product)을 바꿔야 한다면 **Force Stop 후 새 프로모션으로 등록**하세요.
:::

### 진행 중인 프로모션 강제 종료 (Force Stop)

1. Active 상태 프로모션 상세에서 **Change Status > Force Stop** 클릭
2. 확인 팝업에서 **Confirm**
3. 즉시 **Ended** 로 변경되며, 이후 결제된 주문에는 적용되지 않습니다. (재개 불가)

### 프로모션 삭제 (Delete)

**Draft / Scheduled** 상태에서만 삭제할 수 있습니다. (Active 는 Force Stop 으로 종료)

1. 상세에서 **Change Status > Delete** 클릭
2. 확인 창에 **`delete`** 를 입력 후 삭제
3. 상태가 **Deleted** 로 변경됩니다. 설정 내용은 조회용으로 남지만 수정·복구할 수 없습니다.

---

증정 재고 처리와 주문에서 증정품을 확인하는 방법은 [프로모션 개요](./promotion-overview)를 참고하세요.
