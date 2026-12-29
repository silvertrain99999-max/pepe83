# 공급사 중심 상품관리




관리 진입점은 공급사 → 브랜드 → 해당 규칙 코드입니다. 공급사 설정파일 6개를 중심으로 브랜드가 나뉘며, `router.py`가 연결을 확인합니다. 구현 코드는 기존 경로에 유지해 기존 사용법을 보존했습니다.




```text
suppliers/
├─ trek.json       TREK
│  ├─ trek_bike    자전거 (미구현)
│  └─ trek_acc     용품·부품 (미구현)
├─ odbike.json     OD BIKE
│  ├─ merida       MERIDA (미구현)
│  ├─ tern         TERN (미구현)
│  ├─ wahoo_speedplay  WAHOO → SPEEDPLAY (미구현)
│  └─ other_acc    기타 ACC (브랜드 확인 필요)
├─ glnco.json      GL&Co
│  └─ sram         SRAM (미구현)
├─ nnxsports.json  NNX SPORTS
│  ├─ shimano      SHIMANO (미구현)
│  └─ hutchinson   HUTCHINSON 허치슨 (미구현)
├─ sports55.json   SPORTS55
│  ├─ park_tool    → sportson55/rules.py
│  └─ finish_line  → sportson55/finish_line.py
└─ hlsc.json       HLSC
   └─ topeak       → operations/src/rules.mjs
```




브랜드 항목은 JSON 안의 하위 설정입니다. 새 브랜드는 해당 공급사 파일에 추가하고, 공급사 선택 없이 브랜드만으로 임의 실행하지 않습니다. 미구현·잘못된 연결은 `hold`로 반환합니다. 코드가 있는 브랜드도 `planner_ready`는 오프라인 변경안 생성 가능 상태이며, 실제 사이트 수정 완료를 뜻하지 않습니다.




## 사용




저장소 루트에서:




```sh
python suppliers/router.py sports55 park_tool
python suppliers/router.py sports55 finish_line
python suppliers/router.py hlsc topeak
python -m unittest discover -s suppliers -p "test_*.py" -v
```




출력의 `entry`와 `function`이 해당 브랜드 코드입니다. 라우터는 파일을 실행하거나 쇼핑몰을 수정하지 않습니다.




## 규칙 분리




- SPORTS55: 본사 재고 있으면20, 본사 품절이면 확인된 매장 수량, 둘 다 없으면0. 기존 할인 유지.
- HLSC/토픽: 기존 코드의 범위는 확인된 매장재고 작업. 당시20% 할인·배송3000원 합의는 재개 시 최신 지시와 대조. SPORTS5520개 규칙을 상속하지 않음.
- 다른4개 공급사: 공급사·브랜드 구조만 등록. 가격·재고·할인 규칙은 확인 후 구현.
- 스마트스토어·카페24는 판매채널이며 공급사가 아님. 각 브랜드 변경안에 채널을 지정.
- 최신 실재고·본사 가격·판매상태·상품/옵션 대응을 확인한 뒤 내장 브라우저로 저장하고 재조회.




주요 공급사는 총 9곳이며 상품관리 그룹은 8개입니다. 기존 6곳은 설정파일로 관리하며 웰튠은 독립 그룹, 로잉 컴퍼니와 언노운은 FIXIE(픽시) 그룹으로 관리합니다. 웰튠 및 FIXIE 소속 공급사는 목록 등록 단계입니다. 영업상 최신 취급 브랜드 전체 목록이라고 단정하지 않습니다.









## 나눅스 허치슨

- 공급사: NNX SPORTS(나눅스)
- 브랜드: HUTCHINSON(허치슨)
- 상품목록: https://www.nnxsports.com/shop/goods/goods_list.php?category=005003002
## 웰튠 (WELLTUNED)
- 공식 사이트: https://www.welltuned.co.kr/
- 주요 공급사 목록 최하단 추가: 2026-10-30
- 웰튠은 목록 등록 단계입니다.
- 슈발베 관리 기준: 본사 재고있음 5개·재고없음 0개, 매장 재고 없음. 본사 소비자가·규격·색상 대조.
- [2026-10-30 상품관리·검색최적화 결과 및 코드](../welltuned/schwalbe/README.md) — 오프라인 규칙 코드와 검증 상태 기록. 기존 공급사 라우터에는 아직 연결하지 않음.
### 하위 브랜드
- 슈발베 (SCHWALBE)

## FIXIE (픽시)

로잉 컴퍼니와 언노운을 한 상품관리 사이클로 묶습니다. 공급처별 본사 재고·가격·신상품·단종 여부와 매장 실재고는 각각 확인하고, 카페24와 스마트스토어 상품에 대응합니다. 공급처별 URL과 근거는 분리하며 자동화 규칙은 확인 후 구현합니다.

### 로잉 컴퍼니
- 구분: FIXIE 그룹 공급사
- 공식 사이트: https://www.therowing.com/

- 하위 브랜드: 엔진11 (ENGINE11) 픽시바이크

### 언노운
- 구분: FIXIE 그룹 공급사
- 공식 사이트: https://unknownbikestore.com/

- 하위 브랜드: 언노운 (UNKNOWN) 픽시바이크
