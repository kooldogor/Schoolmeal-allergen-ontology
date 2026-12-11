# Schoolmeal-allergen-ontology
A modular OWL ontology and knowledge graph for Korean school meal allergen management, featuring SHACL validation, OntoClean/OOPS! evaluation, and Wikidata federated queries.

# 학교급식 알레르기 4-Layer 온톨로지 및 지식그래프 (Team VITAMIN)

대한민국 학교급식 19종 알레르기 표시체계와 복합 식재료 원재료·구성성분 추적을 위해 설계한 **4-Layer 모듈러 온톨로지 및 지식그래프(KG)** 저장소입니다.  
학생(`stu:`), 학교·식단·메뉴(`sch:`), 한국형 19종 알레르겐 및 표시 선언(`ka:`), 식품 제품·복합 식재료·원재료(`fp:`)를 4개 레이어로 분리하고, 레이어 간 연결을 **브리지(`smi:`)**로 구성했습니다. 또한 식단표에 기재된 **표시 주장(`ka:AllergenDeclaration`)**과 실제 식품·원재료에 내재한 **사실(`smi:containsAllergen`, `fp:hasComponent`)**을 분리해 누락·오표기 추적을 지원합니다.

- **GitHub Pages:** `https://kooldogor.github.io/Schoolmeal-allergen-ontology/`

---

## 1. 저장소 구조

```text
Schoolmeal-allergen-ontology/
├── README.md
├── docs/
│   └── index.html                  # GitHub Pages 랜딩/프로젝트 소개 페이지
├── ontology/
│   ├── VITAMIN_ext.ttl             # 최종 병합 온톨로지 및 지식그래프
│   └── modules/                    # 레이어 및 브리지 모듈 파일들
├── shapes/
│   ├── VITAMIN_shapes.ttl          # 역량질문(CQ N1~N5) 대응 SHACL 셰이프(8종)
│   ├── VITAMIN_dctap.csv / .xlsx   # DCTAP 애플리케이션 프로파일 정의표
│   └── test/
│       └── VITAMIN_violations.ttl  # 의도적 위반 시험 데이터(V1~V10)
└── report/
    ├── evaluation_report.md        # OntoClean, OOPS!, SHACL, Wikidata 평가 리포트
    ├── cq_N1_N5.rq                 # 역량질문(N1~N5) SPARQL 질의 모음
    ├── wikidata_federated.rq       # Wikidata 연합 질의(SERVICE) SPARQL 쿼리
    ├── wikidata_federated_result.csv
    └── images/                     # 검증 결과 및 연합 질의 스크린샷
```
## 2. 팀원 및 각자의 역할 (Team VITAMIN)

| 팀원 | 담당 영역 | 주요 수행 내용 |
| :--- | :--- | :--- |
| **양효진** | 기본 구조 검토 · 데이터 구축 · Wikidata 연계 | 온톨로지 기본 스키마 구조 검토, 학교·식단·메뉴·식품·학생 인스턴스 데이터 입력, 한국형 19종 알레르겐 Wikidata(`rdfs:seeAlso`) 연계 및 엔티티 매핑 생성 |
| **최소연** | OntoClean 검증 · SPARQL/Wikidata 병합 검증 · 발표 | OntoClean 메타속성 검증 및 발표 진행, 역량질문(`CQ N1~N5`) SPARQL 구문 검토, Wikidata 연계 데이터 병합 정합성 검증 |
| **나현석** | 전체 아키텍처 통합 · DCTAP/SHACL · 평가 리포트 및 발행 | 4-Layer + 브리지(`smi:`) 통합(`VITAMIN_ext.ttl`) 및 OOPS! 평가·오탐(`P04`, `P13`) 반박 정리, DCTAP 및 SHACL 셰이프(`V1~V10` 시험 포함) 검증, `evaluation_report.md` 및 GitHub Pages 발행 |

---

## 3. AI 활용 내역 및 활용 원칙

본 프로젝트에서는 설계 판단과 최종 검증은 팀원들이 직접 수행하고, **초안 작성·코드/쿼리 보조·오류 진단·문서 형식화**에 AI를 보조 도구로 활용했습니다.

- **온톨로지 정합성 검토 및 OOPS! 오탐 논리 정리:** `sch:hasAlternativeMenu`의 비대칭성, `fp:hasComponent`의 `fp:hasIngredient` 계층 상속, `gs1:Product` 경량 참조 스텁(`P04`) 등 도메인·모듈화 근거를 바탕으로 리포트 문장과 반박 표 초안을 구조화했습니다.
- **SHACL · SPARQL · Python 실행 스크립트 보조:** `VITAMIN_shapes.ttl`·위반 시나리오(`V1~V10`) 점검, `cq_N1_N5.rq` 및 `wikidata_federated.rq` 작성, 그리고 Protégé 외부 `SERVICE` 호출 제약 시 Colab/Python(`rdflib`, `requests`, `pandas`)을 활용한 Wikidata 19종 알레르겐 비교 데이터(`wikidata_federated_result.csv`) 추출 및 요약 정리에 AI를 활용했습니다.
- **Git / GitHub Pages 및 문서 작업 지원:** Git 설정·이력 정리 명령어 확인, `docs/index.html` 및 `README.md` 마크다운 초안 작성을 지원받았습니다.
- **한계 및 검증 책임:** AI가 생성한 코드·쿼리·문서는 실제 온톨로지 파일, SHACL 검증기, SPARQL 실행 결과, 그리고 팀원의 도메인 검토를 거쳐 확정했습니다.

---

## 4. 주요 검증 요약

1. **OntoClean:** 클래스의 강성(`R`), 정체성(`I`), 단일성(`O`), 의존성(`U`) 메타속성을 검토하고, 식단표 표시 주장(`ka:AllergenDeclaration`)과 실제 함유·구성성분 사실(`smi:containsAllergen`, `fp:hasComponent`)을 분리했습니다.
2. **OOPS!:** 스키마 정합성 관련 사항은 수정·반영하고, `P04`(`gs1:Product` 참조 스텁) 및 `P13`(비대칭성·상위 속성 역관계·SPARQL 역경로 활용으로 인한 불필요 역속성 배제)은 오탐으로 분류해 근거를 명시했습니다.
3. **SHACL:** 8개 셰이프 기준으로 정상 데이터 검증 및 의도적 위반 데이터(`V1`~`V10`) 탐지 테스트를 수행했습니다.
4. **Wikidata 연합 질의:** 한국형 19종 알레르겐(`ka:allergen01`~`ka:allergen19`)에 `rdfs:seeAlso`로 연결된 Wikidata 엔티티와 국문·영문 라벨 및 국문 설명을 비교·정리했습니다.
