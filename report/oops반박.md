## 2. OOPS! 평가 결과: 수용 결함과 오탐 반박

OOPS!(OntOlogy Pitfall Scanner!) 진단 결과에 대해, 실제 스키마 정합성을 높이는 항목은 수용하여 반영하고, 도메인 논리와 모듈화 설계 의도에서 비롯된 경고(`P04`, `P13`)는 오탐(False Positive)으로 분류하여 반박 근거를 명시하였다.

### 2-1. 수용 및 수정한 결함
- **프로퍼티 도메인·레인지 및 타입 제약 명확화:** 레이어 간 브리지 속성(`smi:`)과 핵심 도메인 속성에서 개체 유형(`sch:MenuItem`, `ka:KoreanAllergen`, `ka:AllergenDeclaration`, `fp:FoodProduct`)이 혼동되지 않도록 도메인·레인지를 정비하고, 대체 메뉴(`sch:hasAlternativeMenu`) 및 구성성분(`fp:hasComponent`)의 대상 클래스를 엄격히 제한하였다.
- **허용 값 및 외부 연계 IRI 규격화:** 급식 메뉴의 알레르겐 표기 상태(`declared` / `unreported`)와 위키데이터 연계 IRI(`http://www.wikidata.org/entity/Q...`) 형식을 일관되게 유지하도록 스키마 및 SHACL 검증 규칙을 정렬하였다.

### 2-2. 오탐(False Positive)으로 반박한 결함 및 근거

| OOPS! 코드 | 지적 내용 | 판정 | 반박 근거 |
| :--- | :--- | :---: | :--- |
| **P04** | 미연결 온톨로지 요소(`gs1:Product` 고립 클래스 오인) | 오탐 반박 | `gs1:Product`는 고립된 클래스가 아니라 `fp:FoodProduct rdfs:subClassOf gs1:Product`로 상위 계층이 연결된 **외부 어휘 참조 스텁(Reference Stub)**이다. 외부 어휘 전체를 무겁게 `owl:imports`하지 않고 개념 정렬(alignment)만 수행하기 위한 의도적 경량 모듈화 기법이므로, 삭제하거나 임의 속성을 부여하지 않고 그대로 유지하는 것이 타당하다. |
| **P13** | 역관계(Inverse Relationships) 미선언 지적 | 오탐 반박 | 아래 세 가지 설계 근거에 따라 불필요한 역관계 선언을 지양하였다.<br>1. **CQ 요구사항 및 어휘 간결성:** 역방향 탐색 CQ가 없는 단방향 속성에 불필요한 역관계를 대량 추가하면 어휘가 비대해지고 Reasoner 추론 비용만 증가한다. 실제 SPARQL 1.1 질의에서는 역속성 선언 없이도 역경로 연산자(`^smi:attendsSchool` 등)로 역방향 조회가 가능하다.<br>2. **`sch:hasAlternativeMenu`의 비대칭성:** "A의 대체 메뉴가 B"라고 해서 "B의 대체 메뉴가 A"가 성립하지 않는다(예: 알레르겐이 5개인 햄치즈대만샌드위치의 대체 메뉴로 소고기주먹밥을 추천할 수 있지만, 반대로 소고기주먹밥의 대체 메뉴로 알레르겐이 더 많은 햄치즈대만샌드위치를 추천해서는 안 됨). 따라서 대칭 속성(`owl:SymmetricProperty`)이나 양방향 역관계로 두지 않는 것이 도메인 논리상 타당하다.<br>3. **`fp:hasComponent`의 계층 상속:** `fp:hasComponent`는 이미 역관계(`fp:usedAsIngredientIn`)를 보유한 `fp:hasIngredient`의 하위 속성(`rdfs:subPropertyOf`)이므로, 추론 시 상위 속성의 역관계로 역방향 원재료 추적이 이미 보장된다. |
