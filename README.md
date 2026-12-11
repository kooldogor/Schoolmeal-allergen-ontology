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
