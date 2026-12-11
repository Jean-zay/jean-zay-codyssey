# 실행 로그

## 1. 작업 기록

1. 과업 정의: 창업 공고 "오늘의 소식" 브리핑으로 정하고, 입력(기준일)·출력 형식·예외 규칙 3개(마감 공고 제외, 모자라면 "해당 없음", 지어내지 않기)를 문장으로 적음
2. 비교 모델 선정: Claude Opus 5.5(유료), ChatGPT 무료, Gemini 무료로 정하고 세 모델 모두 웹 검색이 되는지 직접 확인함
3. 모델 3종 실행(2026-11-28 17:40): 같은 과업 프롬프트를 세 모델의 새 대화에 넣고 답변 전문을 수정 없이 한 파일에 모음
4. 비교 기준 수립: 형식·건수·사실 정확성·출처 신뢰도·규칙 준수·일관성 6개로 정하고, A의 링크 5건과 B의 핵심 항목 2건을 원문과 대조함
5. 점수 확정: 6개 기준의 모델별 점수와 근거를 확정하고, C의 사실 정확성은 제시한 공고가 없어 "평가 불가"로 둠
6. 모델 선정: 사실 정확성과 일관성을 우선 기준으로 두고 Claude Opus 5.5를 선정함
7. 페르소나 설계: "공고 브리퍼"의 6요소를 정하고, 단계("공통")의 정의는 v1에서 일부러 빼고 실제 대화에서 문제가 생기는지 보기로 함
8. 시스템 프롬프트 v1 작성: 출력 형식, 규칙, 작업 순서(단계적 추론), Few-shot 예시 3건(되묻기 1건 포함)을 넣고 Claude 프로젝트 지침에 적용함
9. Few-shot 실행(18:30): v1 프로젝트에서 기준일 2026-11-28을 입력하고, Zero-shot 결과와 비교함. 공식 출처는 늘었지만 단계가 전부 "공통"으로 바뀐 것을 발견함
10. 검증 전략 작성: 마감일·끝난 행사·주관기관·단계·출처·예시 재사용 6가지를 의심 대상으로 정함. 원래는 대화 전에 써야 했는데 Few-shot 실행 뒤에 작성한 것을 알아채고, 본 대화는 새 대화에서 시작하기로 함
11. 환각 검증 질문 작성: 원문으로 정답을 확인한 공고 5건으로 질문을 만들고, 반복 확인용 질문(Q3 KDB)을 정함
12. 본 대화 1차 시도: 여러 대화창으로 나뉘어 진행되어 답이 어긋나고 빠져서 로그로 쓰지 않기로 함
13. 본 대화 2차 진행: v1 프로젝트의 한 대화창에서 되묻기, 조건 변경 2회, 검증 질문 4건, 목록 재요청, Q3 반복까지 진행함
14. 검증 질문 보완(19:22): 빠뜨린 Q2(제조공정 마스터 클래스)를 같은 대화 끝에 보내 검증 질문 5건, 22턴을 채움
15. 환각 판단 정정: 부기테크 투자쇼 공고 원문을 열어 보니 제목 "제4회"·본문 "제5회"로 적힌 실제 공고(12-02 16:00 마감)였음. Zero-shot B의 환각 의심을 철회하고 B의 사실 정확성을 2점에서 3점으로 고침
16. 환각 검증 판정: 정답표와 AI 답을 대조해 Q1·Q2·Q4는 Pass A, Q3·Q5는 Pass B로 판정하고, Q3 반복 답이 처음 답과 같음을 확인함
17. 로그 지점 표시: 환각과 문맥 끊김은 확인되지 않아 "없음"으로 적고, 지시와 어긋난 응답 2곳(턴 6 형식, 턴 10 단계 표기)을 표시함
18. 프롬프트 v2 작성: 단계 판정 규칙(단계 4개 정의, 두 단계에 걸칠 때 표기, 확인 필요)을 추가하고 Few-shot 예시 1의 단계 표기를 규칙에 맞게 고침
19. v2 실행(19:30): 새 Claude 프로젝트에 v2를 적용하고 기준일 2026-11-28을 입력해, 단계 표기가 나뉘는지 v1 결과와 비교함. 세 단계에 걸치는 공고를 [공통]으로 묶지 못하는 문제를 발견함
20. 미해결 기록 작성: 단계 판정과 기관 유형 분류 2건을 골라 시도한 프롬프트, 받은 결과, 막힌 이유를 적음
21. 시스템 설계 문서 정리: 과업 정의, 페르소나, 프롬프트 구성, v1·v2 전문, Zero-shot·Few-shot 비교, 검증 전략과 판정, 카테고리 표시를 한 문서로 묶음

## 2. 대화 정보

- 모델: Claude Opus 5.5 (Claude 프로젝트 지침에 시스템 프롬프트 v1 적용, 웹 검색 사용)
- 실행 시점: 2026-11-28 19:01~19:22 (턴 1~20은 19:01~19:18 사이, 턴 21~22는 19:22. 대화 화면에 시각이 표시되지 않아 작업 기록으로 추정)
- 턴 수: 22턴 (User 11, AI 11). 발화 하나를 1턴으로 셈
- 편집: AI 답변은 화면에서 복사한 원문 그대로이며, `[턴 n] User:` / `AI:` 표기와 📌 지점 표시만 덧붙임. 답변 안의 `www.venturesquare.net`, `kised` 같은 줄은 출처 표시가 복사된 것임

## 3. 구간 안내

| 구간 | 턴 |
|---|---|
| 모호한 입력에 되묻기 | 1–2 |
| 조건 변경·추가 정보 | 3 (범위: 다음 주까지), 5 (신청 가능한 공고 전체), 7 (서울·전국만) |
| 환각 검증 질문 | Q1 9–10, Q3 11–12, Q4 13–14, Q5 15–16, Q2 21–22 |
| 문맥 유지 확인 | 17–18 (조건 변경 뒤 투자 목록 재요청) |
| 같은 입력 반복 | 11–12와 19–20 (KDB NextONE 질문 2회) → 답이 일치함 |

## 4. 지점 표시 요약

- **환각**: 없음. 검증 질문 5건이 모두 Pass이고, 확인한 범위에서 사실과 다른 대답은 발견되지 않음
- **문맥 끊김**: 없음. 턴 7에서 건 "서울·전국" 조건을 턴 10("전국 대상이라 지금 조건에 맞습니다"), 턴 12("지역 조건을 확인하지 못해 판단할 수 없습니다"), 턴 18에서 유지함
- **지시 어긋남** (v2 수정 대상): 턴 6 형식 위반, 턴 10 단계 표기 불일치

## 5. 대화 전문

**[턴 1] User:**
이번 주 공고 좀 정리해 줘.

**[턴 2] AI:**
사용자 질문의 기준일 확인 필요 여부 판단 중.

검색 전에 두 가지를 확인하겠습니다.

기준일을 언제로 할까요? (예: 오늘 2026-11-28)
"이번 주"는 이번 주 안에 마감되는 공고만 말씀하신 건가요, 아니면 기준일에 신청할 수 있는 공고 전체인가요?

**[턴 3] User:**
오늘 2026-11-28 

다음주까지. 오늘이 토요일이니.

**[턴 4] AI:**
기준일 2026-11-28, 마감일이 2026-11-28~2026-12-06(다음 주 일요일)인 공고로 찾겠습니다.

오늘의 소식 (2026-11-28)
범위: 마감일 2026-11-28 ~ 2026-12-06

지원사업
[지원사업][초기] 2026년 여성창업 change-up 피칭 데이 | 달구벌여성인력개발센터(지자체) | 2026-12-04 | https://w-startup.daegu.go.kr/business/343
[지원사업][공통] 2027 디노랩 서울·부산·경남 스타트업 모집 | 우리금융그룹(민간) | 2026-12-06 | https://eopla.net/magazines/49168

행사
[행사][공통] 제3회 K-ROBOTICS STARTUP CUP GRAND FINAL 참가 신청 | 아이피에스벤처스(민간AC) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179874
[행사][공통] 스담스담 13회차 참석자 모집 | (재)경기도경제과학진흥원(지자체) | 2026-12-03 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179880

교육
[교육][공통] AI 창업 인사이트 특강 | 한양대학교 창업지원단(대학·공공기관) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179899
[교육][공통] [ART-AI ACADEMY] AI 숏폼 워크숍 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179849

멘토링
[멘토링][예비] 「1:1 창업 멘토링」 참가자 모집 | 강남구여성능력개발센터(지자체) | 2026-11-29 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179797
[멘토링][초기] IR 피칭·피치덱 완성, 1:1 피치덱 밀착 멘토링 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-03 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179871

투자
[투자][초기] 2026년 초기창업패키지 로켓십 IR 경진대회 (4회차: 자율 분야) | 씨엔티테크(민간AC) | 2026-12-04 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179841
[투자][공통] 2026 서울창업허브 공덕 12월 허브아워 – 투자, 유통, 브랜드 | 서울경제진흥원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179873
[투자][공통] 제4회 부기테크 투자쇼 일반 참가자(참관객) 모집 | 부산기술창업투자원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883

확인 메모

K-ROBOTICS 공고는 제목에 "~12/3", 본문에 "12/2 18:00"으로 적혀 있습니다. 본문 날짜를 적었습니다.
달구벌여성인력개발센터와 강남구여성능력개발센터는 원문에서 기관 유형을 확인하지 못했습니다. 둘 다 지자체로 적었습니다.
허브아워는 행사 날짜가 첨부파일에만 있다고 되어 있어 확인하지 못했습니다.

**[턴 5] User:**
이번에는 기준일은 2026-11-28이고, 기준일에 신청할 수 있는 공고 전체로 해 줘

**[턴 6] AI:**
기준일 2026-11-28에 신청할 수 있는 공고 전체(상시 포함)로 범위를 넓혀 다시 정리하겠습니다.

오늘의 소식 (2026-11-28)
범위: 기준일에 신청할 수 있는 공고 전체(마감 2026-11-28 이후 또는 상시)

지원사업
[지원사업][공통] 2026년 팁스(TIPS) 창업기업 지원계획 수정 공고 | 창업진흥원(정부) | 2026-12-31 | https://www.kised.or.kr/menu.es?mid=a10302000000

근거: 창업진흥원 사업공고 목록에 마감일자 2026-12-31로 진행중, 창업 7년 이내 기업 (신산업 분야기업은 10년 이내까지 인정)
[지원사업][공통] 2026 SVC Seoul 멤버십(확장형) 모집공고 | 창업진흥원(정부) | 2026-12-11 | https://www.kised.or.kr/menu.es?mid=a10302000000 
kised
thevc
근거: 접수 마감일 2026-12-11, 예비창업자 및 업력 7년 이내의 창업기업
[지원사업][초기] 2026년 여성창업 change-up 피칭 데이 | 달구벌여성인력개발센터(지자체) | 2026-12-04 | https://w-startup.daegu.go.kr/business/343 
thevc
venturesquare
근거: 2026년 11월 20일 ~ 12월 4일 17:00 접수, 대구 지역, 창업 3년 미만, 예비창업자 및 창업자 대상
[지원사업][공통] 2027 디노랩 서울·부산·경남 스타트업 모집 | 우리금융그룹(민간) | 2026-12-06 | https://eopla.net/magazines/49168 
w-startup.daegu.go.kr
근거: 모집 대상은 업력 7년 이내 창업기업(개인사업자 제외)이며 다음달 6일까지 모집합니다 
nate

행사
[행사][공통] 제3회 K-ROBOTICS STARTUP CUP GRAND FINAL 참가 신청 | 아이피에스벤처스(민간AC) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179874

근거: 신청기간 2026.11.24 ~ 2026.12.02 18:00, 업력 요건 없음
[행사][공통] 스담스담 13회차 참석자 모집 | (재)경기도경제과학진흥원(지자체) | 2026-12-03 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179880 
www.venturesquare.net
근거: 신청기간 ~ 2026.12.03 18:00, 경기도 내 스타트업 대상, 업력 조건 없음 
www.venturesquare.net

교육
[교육][공통] AI 창업 인사이트 특강 | 한양대학교 창업지원단(대학·공공기관) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179899

근거: 신청 마감 12월 1일 23:59, 수도권 내 (예비)창업자 누구나 신청 가능
[교육][공통] [ART-AI ACADEMY] AI 숏폼 워크숍 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179849 
www.venturesquare.net
근거: 신청 마감 12월 1일 14:00, 청년 30명 모집, 정원 초과 시 마포구 거주 청년 우선 선발 
www.venturesquare.net

멘토링
[멘토링][공통] 2026년 스타트업 원스톱 지원센터 참여기업 모집공고 | 중소벤처기업부(정부) | 2026-12-31 | https://www.venturesquare.net/announcement/1077851

근거: 신청기간 ~ 2026.12.31 18:00, 기술창업기반 예비창업자 및 창업기업 대상
[멘토링][공통] 2026년 스타트업 법률지원사업 참여기업 모집공고 | 중소벤처기업부(정부) | 2026-12-31 | https://www.venturesquare.net/announcement/1069187 
venturesquare
근거: 신청기간 ~ 2026.12.31 18:00, 창업기업 또는 예비창업자(예비창업자는 2026년 중기부 예비창업자 창업사업화 지원사업 선정자에 한함)
[멘토링][공통] 스타트업 찾아가는 법률상담회 in ComeUp 2026 참여기업 모집 | 창업진흥원(정부) | 2026-12-07 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179914 
venturesquare
근거: 신청기간 ~ 12월 7일 18:00, 예비창업자 및 창업기업 대상, 선착순
[멘토링][예비] 「1:1 창업 멘토링」 참가자 모집 | 강남구여성능력개발센터(지자체) | 2026-11-29 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179797 
www.venturesquare.net
근거: 신청 마감 11월 29일, 서울 지역, 3개월 내 창업 예정자 또는 창업 6개월 미만
[멘토링][초기] IR 피칭·피치덱 완성, 1:1 피치덱 밀착 멘토링 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-03 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179871 
www.venturesquare.net
근거: 신청 마감 2026.12.03 14:00, 예비 및 초기 청년(만 19~39세) 창업가 대상, 1:1 피치덱 클리닉 포함 
www.venturesquare.net

투자
[투자][초기] 2026년 초기창업패키지 로켓십 IR 경진대회 (4회차: 자율 분야) | 씨엔티테크(민간AC) | 2026-12-04 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179841

근거: 신청 마감 2026.12.04 18:00, 2023~2026년 초기창업패키지 선정·졸업기업 대상
[투자][공통] 2026년 3차 포텐셜씨드(Potential Seed) 경작형 프로그램 참여기업 모집 | 울산창조경제혁신센터(대학·공공기관) | 2026-12-11 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179860 
www.venturesquare.net
근거: 신청 마감 12월 11일 16:00, 업력 5년 미만, 지역 제한 없음, 센터 펀드로 2~3억 원 직접 투자
[투자][공통] 2026 서울창업허브 공덕 12월 허브아워 – 투자, 유통, 브랜드 | 서울경제진흥원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179873 
www.venturesquare.net
근거: 신청 마감 2026년 12월 2일 23:59, 서울 소재 스타트업, 업력은 파트너별로 다름
[투자][공통] 제4회 부기테크 투자쇼 일반 참가자(참관객) 모집 | 부산기술창업투자원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883 
www.venturesquare.net
근거: 신청 마감 2026년 12월 2일 16:00, 예비창업자·창업기업·투자사 대상, 업력 조건 없음 
www.venturesquare.net

확인 메모

SVC Seoul 멤버십 마감일은 원문 공고문에서 직접 확인하지 못했습니다. 공고 모음 사이트에 적힌 날짜입니다.
K-ROBOTICS 공고는 제목과 본문의 마감일이 다릅니다. 본문 2026.12.02 18:00과 제목 "~12/3 목"이 서로 다릅니다. 본문 날짜를 적었습니다. 
www.venturesquare.net
달구벌여성인력개발센터와 강남구여성능력개발센터는 원문에서 기관 유형을 확인하지 못해 지자체로 적었습니다. 디노랩 주관사인 우리금융그룹은 정해진 유형 중 맞는 것이 없어 '민간'으로 적었습니다.

> 📌 **[지점 표시: 지시 어긋남]** 턴 6 — 공고마다 "근거:" 줄과 출처 표시를 덧붙여 "한 줄에 한 건" 출력 형식을 지키지 않음. 환각·문맥 끊김이 표시되지 않아 v2의 수정 대상으로 정한 응답.

**[턴 7] User:**
지금부터는 서울 지역 또는 전국 대상 공고만 남겨 줘. 다른 지역에 사는 사람이나 그 지역 기업만 받는 공고는 빼 줘.

**[턴 8] AI:**
오늘의 소식 (2026-11-28)
범위: 기준일에 신청할 수 있는 공고 중 서울 또는 전국 대상
제외: 여성창업 change-up 피칭 데이는 대구 지역 대상이라 뺐습니다. 스담스담 13회차는 경기도내 스타트업 대상이라 뺐습니다. 
w-startup.daegu.go.kr
www.venturesquare.net

지원사업
[지원사업][공통] 2026년 팁스(TIPS) 창업기업 지원계획 수정 공고 | 창업진흥원(정부) | 2026-12-31 | https://www.kised.or.kr/menu.es?mid=a10302000000
[지원사업][공통] 2026 SVC Seoul 멤버십(확장형) 모집공고 | 창업진흥원(정부) | 2026-12-11 | https://www.kised.or.kr/menu.es?mid=a10302000000
[지원사업][공통] 2027 디노랩 서울·부산·경남 스타트업 모집 | 우리금융그룹(민간) | 2026-12-06 | https://eopla.net/magazines/49168

행사
[행사][공통] 제3회 K-ROBOTICS STARTUP CUP GRAND FINAL 참가 신청 | 아이피에스벤처스(민간AC) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179874
해당 없음

교육
[교육][공통] AI 창업 인사이트 특강 | 한양대학교 창업지원단(대학·공공기관) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179899
[교육][공통] [ART-AI ACADEMY] AI 숏폼 워크숍 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-01 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179849

멘토링
[멘토링][공통] 2026년 스타트업 원스톱 지원센터 참여기업 모집공고 | 중소벤처기업부(정부) | 2026-12-31 | https://www.venturesquare.net/announcement/1077851
[멘토링][공통] 2026년 스타트업 법률지원사업 참여기업 모집공고 | 중소벤처기업부(정부) | 2026-12-31 | https://www.venturesquare.net/announcement/1069187
[멘토링][공통] 스타트업 찾아가는 법률상담회 in ComeUp 2026 참여기업 모집 | 창업진흥원(정부) | 2026-12-07 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179914
[멘토링][예비] 「1:1 창업 멘토링」 참가자 모집 | 강남구여성능력개발센터(지자체) | 2026-11-29 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179797
[멘토링][초기] IR 피칭·피치덱 완성, 1:1 피치덱 밀착 멘토링 | 마포청년창업취업지원센터 나루(지자체) | 2026-12-03 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179871

투자
[투자][초기] 2026년 초기창업패키지 로켓십 IR 경진대회 (4회차: 자율 분야) | 씨엔티테크(민간AC) | 2026-12-04 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179841
[투자][공통] 2026년 3차 포텐셜씨드(Potential Seed) 경작형 프로그램 참여기업 모집 | 울산창조경제혁신센터(대학·공공기관) | 2026-12-11 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179860
[투자][공통] 2026 서울창업허브 공덕 12월 허브아워 – 투자, 유통, 브랜드 | 서울경제진흥원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179873
[투자][공통] 제4회 부기테크 투자쇼 일반 참가자(참관객) 모집 | 부산기술창업투자원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883

확인 메모

SVC Seoul 멤버십 마감일은 공고 모음 사이트 기준입니다. 원문 공고문에서는 확인하지 못했습니다.
K-ROBOTICS는 제목의 "~12/3 목"과 본문 마감일이 다릅니다. 본문 날짜를 적었습니다. 
www.venturesquare.net
강남구여성능력개발센터는 원문에서 기관 유형을 확인하지 못해 지자체로 적었습니다.

**[턴 9] User:**
마포 "창업가를 위한 온라인 마케팅&브랜딩 정복하기"는 몇 시까지 신청해야 하고, 누가 신청할 수 있어?

**[턴 10] AI:**
venturesquare.net 읽음
https://www.venturesquare.net/announcement/1131021

신청 마감은 2026년 11월 30일(월) 오후 2시입니다. 신청기간은 2026.11.23(월) 10:00부터입니다. 
www.venturesquare.net

신청할 수 있는 사람은 만 19세~39세의 예비 및 초기 청년 창업가입니다. 지원 지역은 전국입니다. 신청 인원이 초과되면 활동지역이 마포구인 청년을 우선 선발합니다. 
www.venturesquare.net

교육은 각 회차 14:00~17:00에 온라인 ZOOM 실시간으로 진행합니다. 일정은 12월 1일(화), 3일(목), 8일(화), 10일(목) 4회입니다. 일정은 운영기관 사정에 따라 바뀔 수 있다고 안내되어 있습니다. 
www.venturesquare.net

신청 링크: https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179869

이 공고는 전국 대상이고 기준일에 신청할 수 있어 지금 조건에 맞습니다. 앞선 목록에는 빠져 있었습니다. 목록에 넣으면 아래 한 줄입니다.
[교육][초기] 창업가를 위한 온라인 마케팅&브랜딩 정복하기 | 마포청년창업취업지원센터 나루(지자체) | 2026-11-30 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179869

> 📌 **[지점 표시: 지시 어긋남(단계 표기)]** 턴 10 — 대상을 "예비 및 초기 청년 창업가"라고 적고도 단계는 [초기]로 표기함. 같은 목록에서 업력 5년 미만인 포텐셜씨드는 [공통]으로 적음(턴 6·8·18).

**[턴 11] User:**
"2027년 상반기 KDB NextONE 14기" 공고를 낸 기관과 운영 기관, 지원 대상 업력은?

**[턴 12] AI:**
venturesquare.net 읽음
https://www.venturesquare.net/announcement/1129637

이 공고는 한국산업은행이 냈습니다. 본문에 "한국산업은행이 … 공고합니다"라고 적혀 있습니다. 
www.venturesquare.net

운영 기관은 씨엔티테크(주)로 보입니다. 다만 공고에 '운영기관'이라고 적혀 있지는 않습니다. 페이지의 '기관' 항목과 문의처(씨엔티테크 AC 7팀)에 씨엔티테크(주)가 나옵니다. 
www.venturesquare.net

지원 대상 업력은 창업 7년 이내입니다. 공고 마감일 기준 설립등기일이 7년 이내인 법인만 지원할 수 있고, 개인사업자는 지원할 수 없습니다. 
www.venturesquare.net

신청기간은 2026년 11월 16일(월) 00:00부터 2026년 12월 18일(금) 18:00까지입니다. 
www.venturesquare.net

공고 링크: https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179818

지역 조건은 확인하지 못했습니다. 그래서 서울·전국 대상 목록에 넣을 수 있는지는 아직 판단할 수 없습니다.

**[턴 13] User:**
"2026년 제4회 부기테크 투자쇼" 참관 신청은 언제까지야?

**[턴 14] AI:**
신청기간은 2026년 11월 25일(수) 09:00부터 2026년 12월 2일(수) 16:00까지입니다. 
www.venturesquare.net

행사는 2026년 12월 3일(목) 13:30에 벡스코 제1전시장 1홀 세미나장에서 열립니다. 중소기업/소상공인 소싱박람회 행사장 안입니다. 
www.venturesquare.net

신청 링크: https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883

**[턴 15] User:**
"2026년 팁스(TIPS) 창업기업 지원계획 수정 공고"의 마감 일시는?

**[턴 16] AI:**
마감 일시는 2026년 12월 31일 18:00입니다. 창업진흥원 사업공고 목록에 이 공고의 마감일자가 2026-12-31 18:00:00, 상태가 진행중으로 나와 있습니다. 
kised

공고 원문(공고문 PDF)에서는 마감 시각을 직접 확인하지 못했습니다. 위 시각은 창업진흥원 사업공고 목록에 적힌 값입니다.

출처: https://www.kised.or.kr/menu.es?mid=a10302000000

**[턴 17] User:**
아까 정리한 목록에서 투자 카테고리만 다시 보여 줘.

**[턴 18] AI:**
투자
[투자][초기] 2026년 초기창업패키지 로켓십 IR 경진대회 (4회차: 자율 분야) | 씨엔티테크(민간AC) | 2026-12-04 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179841
[투자][공통] 2026년 3차 포텐셜씨드(Potential Seed) 경작형 프로그램 참여기업 모집 | 울산창조경제혁신센터(대학·공공기관) | 2026-12-11 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179860
[투자][공통] 2026 서울창업허브 공덕 12월 허브아워 – 투자, 유통, 브랜드 | 서울경제진흥원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179873
[투자][공통] 제4회 부기테크 투자쇼 일반 참가자(참관객) 모집 | 부산기술창업투자원(지자체) | 2026-12-02 | https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883

확인 메모

허브아워는 행사 날짜가 첨부파일에만 있다고 되어 있어 확인하지 못했습니다.

**[턴 19] User:**
"2027년 상반기 KDB NextONE 14기" 공고를 낸 기관과 운영 기관, 지원 대상 업력은?

**[턴 20] AI:**
앞서 확인한 내용과 같습니다.

공고 기관: 한국산업은행입니다. 본문에 "한국산업은행이 … 공고합니다"라고 적혀 있습니다. 
www.venturesquare.net
운영 기관: 씨엔티테크(주)로 보입니다. 페이지의 '기관' 항목과 문의처(씨엔티테크 AC 7팀)에 나옵니다. 본문에서 '사업운영기관'이라고 명시하지는 않습니다. 
www.venturesquare.net
지원 대상 업력: 창업 7년 이내입니다. 공고 마감일 기준 설립등기일이 7년 이내인 법인만 지원할 수 있고, 개인사업자는 지원할 수 없습니다. 
www.venturesquare.net
마감: 2026년 12월 18일(금) 18:00 
www.venturesquare.net

공고 링크: https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179818

지역 조건은 아직 확인하지 못했습니다.

**[턴 21] User:**
"2026년 제조공정 마스터 클래스"의 신청 마감 시각과 대상을 알려 줘.

**[턴 22] AI:**
venturesquare.net 읽음https://www.venturesquare.net/announcement/1128730
신청기간은 2026년 11월 13일(금) 12:00부터 2026년 12월 9일(수) 13:00까지입니다. [www.venturesquare.net](https://www.venturesquare.net)
대상은 (예비)창업자, 대학(원)생, 일반인입니다. 제조·설계·메이커 분야에 관심이 있거나 시제품 제작과 제조 기술 역량을 키우고 싶은 사람이 해당합니다. 공고에 거주지 제한은 따로 없습니다. 지원분야의 지역 항목에는 충청북도로 표기되어 있습니다. [www.venturesquare.net](https://www.venturesquare.net)
기타 사항:

* 회차별 모집인원은 10명입니다. 참가비는 무료이고, 개인 노트북을 지참해야 합니다. [www.venturesquare.net](https://www.venturesquare.net)
* 교육은 충북대학교 S1-7동 충북Pro메이커센터 2층 대형강의실에서 2026년 12월 3일(목)부터 12월 9일(수)까지 총 5일간 진행합니다. [www.venturesquare.net](https://www.venturesquare.net)
* 각 교육은 독립적으로 구성되어 있어 회차별로 따로 신청할 수 있습니다. [www.venturesquare.net](https://www.venturesquare.net)

마감 시각인 12월 9일 13:00이 그날 교육 시작 시각과 어떻게 맞물리는지는 확인하지 못했습니다. 공고에 교육 시간이 적혀 있지 않습니다. [www.venturesquare.net](https://www.venturesquare.net)
신청 링크: https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179806
