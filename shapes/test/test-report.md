| 셰이프 | 연결된 CQ | 무엇을 막는가 | 일부러 만든 위반 | 결과 |
| :--- | :--- | :--- | :--- | :--- |
| `shapes:StudentShape` | N3 (학생별 회피 급식 메뉴·알레르겐 판별) | 학생 고유 ID 누락, 코드 0(해당없음)과 1~19(보유) 혼재 및 코드 0 학생의 회피 알레르겐 연결 모순 방지 | `[V1]` `neisStudentId` 삭제<br>`[V2]` 코드 `0, 5` 동시 부여<br>`[V3]` 코드 `0` 학생에 `avoidsAllergen` 연결 | 위반 3건 탐지 (V1, V2, V3) |
| `shapes:SchoolShape` | N4 (학교별·메뉴별 알레르겐 표시 조회) | 나이스 표준학교코드 7자리 숫자 형식 위반 및 급식 식단(`sch:hasMealPlan`) 미연결 방지 | `[V4]` `neisSchoolCode`를 `"ABC123"`으로 변조 | 위반 1건 탐지 (V4) |
| `shapes:MealPlanShape` | N3, N4 (학교·일자별 식단 및 메뉴 구성) | 급식일자(`xsd:date`)·식사구분·포함 메뉴 누락 방지 | (정상 데이터 10개 전수 검증) | 위반 없음 |
| `shapes:MenuItemShape` | N2, N3, N4, N5 (표기 상태·대체 메뉴) | 허용되지 않은 표기 상태 문자열 입력 및 대체 메뉴에 `sch:MenuItem` 외 개체 연결 방지 | `[V5]` `allergenInfoStatus`를 `"unknown"`으로 변조<br>`[V7]` `hasAlternativeMenu`에 `fp:FoodProduct` 연결 | 위반 2건 탐지 (V5, V7) |
| `shapes:KoreanAllergenShape` | N2, N3, N4 + 위키데이터 연합 질의 | 법정 표시번호(1~19) 범위 초과 및 위키데이터 비표준 URI(`wiki/` 또는 리터럴) 입력 방지 | `[V8]` `displayCode`를 `25`로 변조<br>`[V10]` `rdfs:seeAlso`에 `https://.../wiki/Q93189` 입력 | 위반 2건 탐지 (V8, V10) |
| `shapes:AllergenDeclarationShape` | N2, N4, N5 (식단표 표시 선언·문구) | 선언 대상 알레르겐 및 식단표 표시 문구(`ka:declarationText`) 누락 방지 | (정상 데이터 164개 전수 검증) | 위반 없음 |
| `shapes:FoodProductShape` | N1, N2, N5 (원재료·사실·주장 층위 분리) | 원재료·표시 선언·실제 함유 알레르겐의 타입 오류 및 사실/주장 층위 혼동 방지 (N5를 위해 원재료 누락은 허용) | `[V9]` `containsAllergen`에 `ka:AllergenDeclaration` 연결 | 위반 1건 탐지 (V9) |
| `shapes:CompoundFoodProductShape` | N1 (복합 원재료 세부 성분 추적) | 복합 식재료 제품에 세부 구성성분(`fp:hasComponent`) 누락 방지 | `[V6]` `hasComponent` 속성 삭제 | 위반 1건 탐지 (V6) |
