# NAMU 주택관리 — Claude 작업 안내

이 저장소는 이슬비(관리자 matht2353@gmail.com)가 쓰는 임대 건물·호실·입금 관리 웹앱입니다.
사용자는 코드를 다루지 않고 채팅으로만 수정을 요청합니다. 요청을 받으면 아래 순서대로 직접 고치고 올립니다.

- 앱 주소: https://namu-home.github.io/namu/ (GitHub Pages, `main` 브랜치 루트를 그대로 배포)
- 데이터: Firebase 프로젝트 `namu-hj`, Firestore(서울 asia-northeast3), 무료 Spark 요금제
- 로그인: Firebase Authentication 이메일/비밀번호, 가입 기능 없음. 관리자 + `access/{email}` 승인 목록에 있는 사람만 접근

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 화면·기능 전부 (CSS + 화면 스크립트). 수정은 대부분 여기서 합니다. 이 파일이 원본입니다. |
| `firebase-app.js` | 로그인 화면, 승인 확인, Firestore 연결(화면 코드가 쓰는 `window.claude.use("db" \| "user" \| "downloads")` 모양으로 감쌈), 관리 메뉴(사용자 승인·백업·가져오기), 서비스 워커 등록 |
| `firestore.rules` | 접근 규칙 사본. 바꾸면 사용자가 Firebase 콘솔 → Firestore → 규칙에 붙여넣고 게시해야 반영됩니다(저장소에 올려도 자동 반영 안 됨). |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `namu.ico` | PC·휴대폰 설치(PWA), 앱 아이콘 |
| `logo.png`, `logo-lg.png`, `thumb.png` | 왼쪽 위 로고(흰 테두리), 로그인·불러오는 화면 큰 로고, 사진 없는 건물 카드 그림 |

## 데이터 구조 (Firestore 컬렉션)

- `buildings/{bid}`: 건물 (name, addr, order, price·loan(만원), rate, land, bldg, gfa, parking, approved(사용승인일), usage(건축물 용도), zone(용도지역), structure(구조), floors(층수), comp, memo, footer, 허그: hugAppr(감정평가액), hugPub(공시가격) — 예전 hugPrice+hugSrc도 읽음, hugDate(감정평가일자), hugPrelim(예비 감정평가 — 실제는 공시가격×140%로 계산, '예비 감정평가로 예상 계산' 버튼으로 예상치 보기), hugLord·hugTen(적용 %, 기본 100·90), hugMort(근저당 채권최고액 합계), hugUnit(계약 호실 uid), hugDep(계약 보증금, 0이면 그 호실 보증금), hugLordIssued·hugLordDate(임대인 보증 발급 여부·발급일), hugMulti(다세대 호실별 계산 — 현화리 290-4), hugRefUnit·hugRefPrice(기준 호실과 그 감정평가금액 → 1㎡당 금액; 다세대면 건물 감정평가액 = 1㎡당 × 전체 면적 합으로 자동))
- `units/{uid}`: 호실 (bid, ho, order, name, phone, deposit, rent, mgmt, payDay, moveIn, expiry, term, carry, limit, memo, type, autoBill, terminate·termExpiry·termBase·termMode·noticeDate·termRenewed, implied·prevExpiry·origExpiry, newContract·newAt·moveInPlan, foreign(외국인 — 허그 선순위 계산에 최우선변제금 4,800만), area(전용면적 ㎡, 다세대 허그 계산용), next(새 계약 때 들어올 임차인 {name, phone, deposit, rent, mgmt, payDay, expiry, memo} — 호실 화면 '입주 처리'로 지금 임차인 자리에 옮김), umemo(호실 화면 비고 — 전체 현황 비고 memo와 따로, 전체 현황엔 안 보임), prevTenants(옛 형식 — 열면 meta/departed로 옮겨짐), chg(같은 임차인 재계약 기록 [{key, at, from, prev:{deposit,rent,mgmt,payDay,expiry,start,term}, next:{…}, memo}]), rnPend(시작일이 앞인 재계약 예약 — 그날 관리자가 앱을 열 때 `rnAuto`가 적용), conStart(이번 계약 시작일 — 확인서 계약기간에 씀), jeonip(전입신고일, 비면 moveIn)·fixDate(확정일자) — 허그 후순위 판단용, movedOut·movedOutAt(이사 나감 — 보증금은 아직 못 돌려줌: 임차인·보증금 그대로 두고 공실로 표시(`nmHtml`), 자동 청구 멈춤, 입주 세대·월세 합계(`totals`)·추이 수입에서 빠짐, 보고 공실에 포함; 퇴실 처리·입주 처리 때 풂), doorPw(공실 비밀번호 — 호실 화면 `moHtml`, 공실이거나 이사 나감일 때 보임), pub(호실 공시가격 — 다세대는 호실별 합이 건물 공시가격, 호실 주택가격 = pub×140%))
- `ledgers/{uid}`: `{rows:[{due, rent, mgmt, rDate, rType, rAmt, mDate, mType, mAmt, note, sub?}]}` — 입금은 rDate/rAmt 한 칸에 적음(mDate/mAmt는 옛 자료 호환용), `sub:true` = 위 청구에 딸린 추가 입금 줄
- `market/{bid}`: 매물장 시세 (price, loan, rate, rows:[{floor, ho, dep, rent, type, note}], footer) — 단위 만원
- `meta/loans`: `{rows:[{bid, label, bank, amount, rate, rates, kind, loanDate, grace, months, start, memo}]}` 이자계산 (`bid:"etc"` = 기타 대출; kind `int`=이자만 · `eq`=원리금균등 · `pr`=원금균등). **원금 방식**(loanDate 있을 때): amount=최초 원금, loanDate=대출일, grace=거치 개월, months=거치 뒤 상환 횟수 → 대출일부터 달마다 그때 금리로 따라가며 잔액 계산(원리금균등은 금리 바뀌면 남은 원금으로 상환액 다시 계산). rate=처음 금리(소수), rates=[{from, rate}] 금리 변경 내역, extra=[{date, amount}] 원금 추가 상환(중도상환). due=만기일(남은 원금 일시상환 — 남은 원금 칸 아래 표시, 3개월 안이면 Home 다가오는 일정에 "대출 만기"). loanDate 없고 start 있는 줄은 예전 잔액 방식(amount=잔액, months=남은 횟수, start=상환 시작일).
- `meta/expenses`: `{rows:[{bid, name, amount, cycle:"m"|"y"|"v", memo, mon?}], jong:[{label, amount, memo}×3](옛 종부세 — 화면에서 안 씀, 지우지 않음), (cycle "v"=매달 입력: mon{"YYYY-MM":금액}, 그달 없으면 바로 전 달 금액, 그것도 없으면 amount — `expVal`/`expM(r,E)`/`expMonthly(bid,E)`, 추이 `trAt`도 그달 금액; 📅 달별 금액 12칸 `S.exOpen`; 건물별 공과금 제목 옆 **📥 달별 금액 불러오기**(`exImport`): {kind:"namu-exp-mon", items:[{bid,name,memo,mon}]} json — 같은 건물·이름 항목을 매달 입력으로 바꾸고 빈 달만 채움, 없으면 새 항목. 사용자 고지서 엑셀은 Claude가 채팅에서 이 json으로 정리해 줌(저장소에 넣지 않음); 같은 버튼이 {kind:"namu-tax", items:[{kind,bid,year,date,amount,inst,memo,payer}]}도 받아 세금 납부 기록에 추가(`taxImport`, 종류·건물·납세자·연도·납부일·금액 같으면 건너뜀 — 공동명의는 사람마다 같은 금액이라 납세자도 비교)) tax:[{id, kind:"jong"|"propB"(재산세 7월분)|"propL"(재산세 9월분)|"propT"(토지분 — 땅만 있는 곳)|"etc", bid(""=건물 없음), year(귀속), date(납부일), amount, inst:""|"1"|"2"(분납), memo}]}` 건물별 공과금·관리 비용과 **세금 납부 기록**(`taxCard`, 지출 탭 #jong): 같은 종류·건물·귀속연도끼리 합쳐 첫 납부 달부터 다음 해 같은 세금 첫 납부 전 달까지(최대 12개월) 합계÷12를 매달 지출에(`taxGroups`/`taxM(E,bid)` — Home·지출·건물·추이 `trAt` 모두), 지난 달은 그대로. 다음 납부 기록이 없으면 0원 + 경고·보고 해결 방안. 처음 열 때 jong 금액이 있으면 그해 12월 납부로 옮김(`taxMigrate`, 2026-12-29). 새 납부로 반영이 끝난 예전 기록(같은 묶음의 다음 납부가 있고 끝난 것)은 표에서 숨기고 "지난 기록 n건 보기"(`S.txOld`)로 펼침, 연도별 합계에는 그대로. 연도별 합계·작년 대비 표 — 둘 다 **지출** 탭(`#costs`)에서 입력, 이자는 이자계산(`#loans`)에서 가져와 한 달 지출 정리. 순수익 = 월세+관리비(자동 청구 되는 호실만, `totals().ia`) − 이자 − 지출(1년 금액은 ÷12). 자동 청구 안 하는 호실 금액은 "포함 시"로 따로 표시. **화면에 크게 보이는 월 순수익은 세금(재산세·종부세) 빼기 전**(= 순수익 + taxM), 세금 포함 순수익은 작게: Home 타일, 건물 카드·건물 KPI, 지출 탭 표·네모 칸, 추이 그래프·한눈에 보기·달마다 숫자(trAt R.tax·R.pnet, 예전 기록은 trMonths가 pnet을 inc−int−지금 공과금으로 채움, 지출 다시 계산이 tax·pnet 저장) — 2026-12-29 사용자 요청. 보고·변화 보고 글은 아직 세금 포함 net 기준 · `meta/autobill`: 자동 청구 잠금
- `meta/hug`: 허그 기준 비율 `{lm:.6, ld:.9, tm:.6, tp:.8, td:1}` (임대인 담보·부채, 임차인 담보·선순위채권·부채). 건물별 화면 **허그 보증보험 확인** 카드: 선순위 보증금 = 계약 호실 뺀 나머지 보증금, 외국인은 max(보증금, 4,800만), 101호 공실은 1,000만, 그 밖의 공실은 4,800만(따로 표시). 주택가격 = 감정평가액(있고 유효하면), 아니면 공시가격×140% — 임대인·임차인 같음(2026-12-11 한때 임차인만 공시가격 우선으로 나눴다가 사용자 요청으로 되돌림, `srcT`=src). 임대인 ×100%·부채비율 90%, 임차인 ×90%(주택가액). 감정평가 유효기간 = 평가일+6개월(임대인 보증 발급 시 평가일+2년, 연장) → 허그 칸과 Home 다가오는 일정에 표시. 원본 엑셀 '허그 보증보험 계산.xlsx'와 같은 식. 후순위는 허그 카드 **후순위 계산** 체크(buildings.hugLate, 기본 꺼짐 — 새 임차인은 맨 뒤라 모두 선순위)일 때만 계산하고 호실별 보기에 전입일·확정일자 칸이 나옴. 후순위: `hugRank`(전입일+1일과 확정일자 중 늦은 날)이 계약 호실보다 늦은 호실은 임차인 부채비율(td, 보증한도 = 주택가액 − 선순위)에서 빼고(`priorD`, `debtT`), 선순위 채권 비율 80%(tp)와 임대인 쪽에는 그대로 넣음(허그 안내 "후순위·공실 최우선변제금 포함"). 전입일·확정일자가 비면 입주일(moveIn)로, 입주일도 없으면 선순위. 호실별 보기 표에서 전입일·확정일자 입력, 인쇄에 "후순위 제외 합계". 검토 인쇄 아래 표: 주택가액 / 부채 4줄(담보 금액·선순위 채권 금액(후순위 포함)·사업장 부채 금액(임대인 debt, 임차인 debtT)·계약 호실) / 비율은 임대인·임차인 각각 비율|기준 두 칸(`table.hb`, `td.std`). **🧪 가상 계산**(`S.hugSim[bid]`, 저장 안 함, `hugU`가 호실 값을 바꿔 끼움): 켜면 호실별 보기 표에서 다른 호실 거주/외국인/공실과 보증금을 바꿔 계산, 전입일·확정일자도 가상으로 바꿀 수 있음(끝내기·원래대로 하면 되돌아감, 저장 안 함), 바꾼 줄 파란 배경, 인쇄 제목에 "(가상)". 인쇄(검토 서류)는 **임차인 이름 숨기기** 버튼(기본 켜짐, 이 기기 localStorage `namu-hug-name`)으로 이름 대신 '거주'/'공실' 표시
- `meta/hugform`: 허그 **확인서**([별지서식 제C03-02호], 허그 카드 📄 확인서 → `confSheet`) 확인자 칸 {lName, lRrn, lAddr, lPhone, bName, bReg, bAddr, bRep} — 모든 건물 공통, 인쇄 화면에서 칸을 눌러 고침(focusout 저장, 문서 통째로 set). 계약체결일 = units.signDate, 주소지 = buildings.confAddr(없으면 addr+번지). 행 = 임차인 있는 호실 + 계약 호실(hugUnit, 기타 "계약호실"), 외국인은 기타 "외국인", 5세대마다 한 장(빈 줄 채움). 양식 글자·배치는 원본 그대로 둘 것. 틀(`confPage`, CSS `.hwp`)은 원본 HWP(별지서식 C03-02)의 표 크기·글자 크기·자간을 옮기고 원본 스캔과 겹쳐 위치를 맞춘 것(794×1123px = A4, 요소는 절대 위치). 글꼴은 Google Fonts 나눔고딕·나눔명조·Black Han Sans(HY울릉도B 대신)를 확인서 열 때 불러옴(`cfFonts`), PDF는 장마다 A4 전체(0,0,210,297). 칸이 넘치면 `confFit`이 글자 크기·자간을 줄임. 밑줄 칸(data-hf·data-sd·data-ca: 계약체결일·주소지·확인자)은 항상 눌러 고치고 저장. **✏ 수정 모드**(`cfEdit`)를 켜면 나머지 글(계약기간·보증금·성명·기타 등 td·p·.ln)도 고칠 수 있고 그 출력에만 반영
- `meta/apikeys`: `{vworld}` 브이월드 인증키(관리자가 허그 카드 **🏛 공시가격 불러오기**에서 처음 한 번 넣음, 저장소에는 넣지 않음). 불러오기(`pubLoad`): 주소(confAddr/addr, 앞에 시도 없으면 "경기도 ") → 검색 API(category=parcel)로 PNU → 단독·다가구는 `ned/data/getIndvdHousingPriceAttr`의 housePc → buildings.hugPub, 다세대(hugMulti)는 `getApartHousingPriceAttr`의 pblntfPc를 호수 숫자가 같은 units.pub에. 올해 없으면 1·2년 전. 모두 JSONP(callback)로 부름(`vwGet`), domain=location.origin. buildings.pubYear·pubAt·pubPnu 기록. 5월 1일이 지났는데 pubYear가 올해보다 앞인 건물은 Home 다가오는 일정에 "공시가격 — 올해 주택가격 새로 불러오기"(날짜 5/1, 불러오면 사라짐)
- `meta/trend`: `{m:{"YYYY-MM":{dep, loan, rate, un, inc, int, ex, net, est, b:{bid:{…같은 칸, ex=그 건물 공과금(종부세 제외)}}}}, at}` **추이** 탭(`#trend`, `viewTrend`) 지난달 기록. `trAt(말일)`이 그달 말일 기준으로 계산(보증금·월세+관리비 = 그때 살던 임차인: 지금 호실 + chg 이전 조건 + 나간 임차인 기록, 기록 없는 호실은 지금 조건으로 추정 `est`; 미납 = 말일까지 청구 − 말일까지 입금; 대출 잔액·이자·가중평균 금리 = TODAY를 잠시 말일로 바꿔 loanCalc; 지출 = 지금 expMonthly+종부세/12; 순수익 = 월세+관리비(자동 청구 끈 호실 뺌) − 이자 − 지출). `trendSnap()`이 관리자가 앱을 열 때·추이 화면에서 지난 12개월 중 기록 없는 달만 기록 — 한 번 기록한 달은 바꾸지 않음(호실 조건 변경·입주·퇴실 처리는 이번 달부터 반영, 2026-12-29 사용자 확인). 예외: 추이 화면 "달마다 숫자" 카드의 **🔄 지출 다시 계산**(`trRecalcEx`) — 지난달 기록의 ex·net(전체·건물별)만 지금 지출 기록(그달 매달 입력 금액·세금)으로 다시 계산, 확인 창 뒤 저장(2026-12-29 사용자 요청). 건물별 추이 `#trend-{bid}`(`trAt(E,bid)`, 추이 화면 칩·오른쪽 위 건물 선택은 건물 탭으로 가지 않고 그 건물 추이로). Home 이번 달 수금 아래 **변화 보고**(`chgReport`, `trAnalyze`): 미납은 **말일끼리**(그 전달 말 → 지난달 말, 호실별 `trUn`), 순수익은 **지난달 말 → 지금**(QP/QN, 월세+관리비·이자·지출 영향과 건물별 변화, 지난달 말 뒤 입주·퇴실·재계약) — 2026-12-29 사용자 요청. **보고** 탭(`#report`, `#report-{bid}`, `viewReport` — 추이 화면 맨 아래 "보고 보기 ›", Home "자세한 보고 ›")의 **○월 보고**(`trReport(bid)`, 호실·건물 목록은 줄마다 점 목록, 평균은 끝난 달만·연도 표시 `trYm`): 순수익·미납·보증금·대출을 글로 자세히 + **해결 방안**(장기 미납 2개월↑, 새 미납, 공실, 해지 예정인데 다음 임차인 없음, 만기 미결정, 평균보다 금리 높은 대출, 6개월 안 대출 만기, 자동 청구 끈 호실, 적자). 그래프는 SVG 직접(`trChart`, 칸 너비 `trW`에 맞춤, 순수익은 막대) — 왼쪽 금액 눈금·점선, 짧은 단위 라벨은 마지막 점(이번 달)에만(`trSh`), 나머지는 말풍선, 추정 달은 연하게, 마우스 올림/누름 말풍선(`.tr-box` data-tip, `trTip`). 화면 구성: 순수익(넓게) → 미납(넓게, **지난달 말까지만** 그림 — 오늘 미납은 제목 옆 글로) → 보증금 그래프 + **한눈에 보기** 숫자 칸(월 순수익·지난달 말 미납·대출 잔액·한 달 이자·평균 금리). 기간 버튼 최근 6개월/1년(S.trRange, 7·13칸).
- `private/bank`: `{day:"end"|1~28, accts:[{id:"a1",name}…](기본 3개, **+ 통장 추가**로 a4·a5…, 이름 칸 ✕로 지움 — 그 통장 잔액도 지워지니 확인 창), m:{"YYYY-MM":{date, memo, b:{a1:잔액, a2, a3}}}}` **통장 잔액**(통장 3개 — 합계·통장별 버튼 `S.bankSel`, ✏ 통장 이름·추가 버튼(`S.bankEd`) 칸에서 이름 바꿈·추가·✕ 지움; 예전 m[ym].bal은 a1로 읽음 `bankM`) — 관리자(isOwner)만: 규칙 `match /private/{docId}`는 isOwner만 읽고 쓰며 일반 규칙에서 private 제외(2026-12-29 규칙 바뀜 — 사용자가 콘솔에 붙여넣어야 반영). 맨 끝(보고 오른쪽) **통장** 탭(`#bank`, `viewBank`, 관리자만 탭이 보임) `bankCard`(기준일·달마다 잔액·메모·그래프). 기준일이 지났는데 안 적은 달(`bankEv`: 이번 달은 기준일 지난 뒤 빈 통장, 지난달은 전에 적은 적 있는 통장이 비었을 때) → 통장 탭 숫자로만 알림(앱 열 때 알림은 사용자 요청으로 뺌). 다가오는 일정에는 넣지 않음(사용자 요청). 관리자가 백업하면 백업 파일 cols.private.bank로 들어가고(firebase-app.js `backup`), 가져오기는 관리자일 때만 private/bank를 되돌림(지우지는 않음). 세금 납부 기록 tax[].payer(납세자 — 같은 종류·건물·납세자·연도끼리 묶음, 종부세 사람별).
- `meta/departed`: `{rows:[{uid, bid, ho, name, phone, deposit, rent, mgmt, moveIn, expiry, out}]}` 나간 임차인(입주 처리 때 추가, `ledger`=그 임차인의 입금내역 줄 — 입주 처리 때 옮기고 호실 입금내역은 비움; 만기 알림 아래 나간 임차인 표에서 "n개월 보기"). 만기 알림 화면 아래에 모아 보여주고, 퇴실일+3개월 지나면 앱을 열 때 자동 삭제
- `photos/{bid}`: 건물 사진 `{data: JPEG data URI, w, h, at}` — 화면에서 최대 1280px로 줄여 약 700KB 이하로 저장. Firebase Storage는 결제 요금제가 필요해서 쓰지 않음
- `meta/docs`: `{rows:[{id, bid, name, type, size, parts, at}]}` 건물 서류(감정평가서 등) 목록 + `files/{id}_{k}`: `{d}` 파일 data URI를 90만 자씩 나눈 조각. 건물 화면 건물 정보 카드 아래 **서류** (📎 첨부 = 사진·PDF, 사진은 최대 2200px JPEG 약 1.5MB 안으로, PDF는 6MB까지 / ⤓ 내려받기 / ✕). 백업 파일에는 안 들어감(용량)
- `access/{email}`: `{role: "edit" | "view", at}` 승인 목록 (관리자만 쓰기)
- `meta/backup`: `{at, by}` 마지막 백업 시각. 머리글 **⤓ 백업** 버튼(관리자만)이 30일 지나면 진하게 바뀜

## 예전 버전 화면 막기 (2026-12-30)

2026-12-30 지출(meta/expenses)의 세금 납부 기록·달별 금액이 사라진 일이 있었음 — 업데이트 전 열어 둔 예전 버전 화면(세금 기록을 모르는 saveExp)이 지출 문서를 통째로 덮어쓴 것으로 봄. 대책: (1) `APPV`(sw CACHE 숫자와 같게 올릴 것) + `meta/appver` {v}: 새 버전이 열리면 v를 올리고, 그보다 낮은 화면은 `S.stale` → save()가 저장을 멈추고 빨간 띠 "⟳ 새로고침"(`staleBar`). **sw CACHE 숫자를 올릴 때 APPV도 같이 올림.** (2) 규칙 `keepsTax`: meta/expenses에 tax가 있으면 tax 없는 쓰기는 거절. (3) 가져오기 목록에 항목별 체크(`IM.skip`, 모두 체크/모두 빼기) — 지출만 골라 되돌릴 수 있음.

## 백업

머리글 ⤓ 백업 = 관리 → 백업 파일 내려받기: buildings·units·ledgers·market·meta(loans·expenses·hug·departed)·photos(+관리자면 private/bank 통장 잔액)를 `NAMU_backup_YYYY-MM-DD_HHMM.json` `{id, at, cols}`로 받음. 가져오기는 사진까지 되돌림(사진은 파일에 없어도 지우지 않음).
사용자가 이 파일을 채팅에 올리고 "백업해줘"라고 하면 claude.ai 프로젝트 "희재 작업장"의 `백업/` 폴더에 `project_write`(local_path)로 원래 이름 그대로 저장하고 건물·호실·입금내역·사진 수를 알린다. 자세한 절차는 프로젝트 문서 `claude/NAMU 앱 수정 안내.md`. 저장한 뒤 `백업/`에는 새 파일과 바로 이전 백업 1개만 남기고 더 오래된 백업은 `project_delete`로 지운다(사용자 요청 — 단, 새 백업의 호실·입금내역이 크게 줄었으면 지우기 전에 확인). 백업 파일은 이 저장소에 절대 넣지 않는다.

화면: 첫 화면은 **오늘의 요약**(`#sum`, 빈 주소도 여기) — 간단한 핵심 지표 7칸, 이번 달 수금(지난달 같은 날 비교), 3개월 안 일정(만기·해지 퇴실·입주 예정), 건물 카드. 전체 현황은 `#home`.

전체 현황 칩(건물·미납·만기 등)은 이미 고른 칩을 다시 누르면 전체로 돌아감.

전체 현황 표 머리줄: 가로 스크롤 상자 안이라 CSS sticky가 안 되어 `stHead()`가 머리줄 복사본(.sthead)을 건물·필터 줄 바로 아래에 붙이고(가로 스크롤·칸 너비 맞춤), 원래 머리줄이 화면 위로 지나가면 `stOn()`이 보이게 함. render 때마다 다시 만듦.

날짜 칸: PC(pointer:fine)에서는 `dateToText()`가 date 입력을 글자 칸(.dt)으로 바꿔 20260115처럼 이어서 쓰고 2026-01-15로 맞춤. 휴대폰은 달력 그대로.

입력 중 화면 갱신: `sched()`는 30ms 뒤 포커스를 보고 입력 칸에 있으면 미룸(칸을 옮기는 순간 다시 그려 다음 칸 입력이 날아가던 문제 방지). 이자계산의 대출 줄은 건물을 바꿔도 그 줄을 다 채우고 나갈 때 건물 묶음으로 옮김(`S.lfz`).

묵시적갱신 체크(만기 알림 "갱신"): prevExpiry=예전 만기, expiry=새 만기로 저장하지만, `nextExp`는 예전 만기(이번 주기 끝)가 지나기 전까지 그 날짜·남은 날을 그대로 보여 줌(`pend`=새 만기, 현재 만기 칸 아래 "지나면 …", Home 일정 "만기 (갱신 예정)"). 지나면 새 만기.

만기 알림 탭 숫자 = 만기 3개월 안인데 묵시적갱신도 계약 해지도 고르지 않은 호실(`expList` todo). Home 타일 "만기·계약 해지"와 전체 현황 만기 칩 = 그 호실 + 계약 해지 호실(`expAlert`). 만기 알림 제목 옆 글 없음.

계약 해지: 남은 기간과 상관없이 terminate 호실은 만기 알림 화면의 **계약 해지 예정** 표(`termCard`)와 전체 현황 **계약 해지** 칩(filter `term`)에 모임. 해지 종료일이 지나면 만기 알림 목록·개수에서는 빠지고(묵시적갱신 없음, 만기일 그대로) 계약 해지 예정 표에만 "종료 n일 지남"으로 남음 → 입주 처리 때 새 임차인 조건으로 바뀜. 만기일이 지난 뒤 해지를 체크하면(묵시적갱신된 것으로 봄) 해지 시점 3가지: termMode `orig`=원래 만기일(u.expiry, 만기 전에 나가기로 한 경우) · `notice`=통지일+3개월 · `expiry`=갱신된 만기일(termBase).

입금내역 비고 옮기기(`moveNotes`, 버튼 없음) — 줄 비고(자동 청구·추가 입금 제외)를 units.umemo 끝에 줄바꿈으로 붙이고 비움, units.notesMoved=true. `moveNotesOnce()`가 2026-10-30 요청 6개 호실(b1-202, b1-301, b2-202, b6-301, b6-302, b6-303)을 관리자가 앱을 열 때 한 번 자동 처리(이미 memo로 옮겨졌으면 umemo로 나눔, b2-202는 memo '공실' 유지).

퇴실 처리(보증금 반환 · 공실, `vacHtml`/`vacDo`, S.vac): 호실 화면(새 계약 카드 또는 따로 카드)과 계약 해지 예정 표의 🔑 퇴실 처리 → 퇴실일(기본: 해지 종료일이 지났으면 그날, 아니면 오늘)·돌려준 보증금·메모 → 지금 임차인을 meta/departed에 {…, ret, retMemo, vacated:true, ledger}로 옮기고 입금내역 비움, 호실은 이름·연락처·보증금·월세·관리비·만기·해지·갱신 등 비워 공실(units.vacAt=퇴실일). next(들어올 임차인)는 그대로. 나간 임차인 표 보증금 칸 아래 "반환 ○원".

새 계약 표시: 입주 처리 때 입주일이 오늘이거나 지났으면 바로 풀고, 입주일이 앞이면 켜 둠. `newAutoClear()`가 관리자가 앱을 열 때(나간 임차인 목록을 받은 뒤 한 번 더) 입주 처리로 들어온 호실(나간 임차인 기록 퇴실일 = newAt)은 입주일이 되면, 그 밖에는 새 임차인 입주일(체크한 날 newAt보다 이르면 newAt)이 지난 호실의 newContract를 풂. 들어올 임차인(next)이나 입주 예정(moveInPlan)이 남아 있으면 그대로.

재계약(같은 임차인 조건 변경): 호실 화면 **재계약 · 조건 변경** → 🔄 같은 임차인 재계약(`renewHtml`/`rnApply`/`rnDo`). 시작일·보증금·월세(전세면 0)·관리비·차임일·새 만기일·메모. 적용하면 임대 조건·만기·계약기간(term)·conStart를 바꾸고 묵시적갱신·해지 표시를 지우며 바뀌기 전·후를 chg에 남김. 지난 청구·입금은 그대로, 다음 청구부터 새 금액.

입출금 내역 뽑기: 호실 화면 입금 현황 카드의 **🖨 내역 뽑기** → 인쇄 창 kind `led`(`ledSheet`, PM.uid·from·to). 기간 버튼(전체·올해·작년·최근 3/6/12개월, `ledRange`)과 시작·끝 날짜. 줄은 청구일(추가 입금 줄은 입금일) 기준으로 고르고, 기간 전 미납(이월 포함) → 줄마다 미납 누계(`rowUnpaid`와 같은 식, 음수는 "선납"), 합계. 22줄(첫 장)·32줄마다 A4 한 장.

연락처: `fmtPhone()`이 숫자만 적어도 010-0000-0000(02, 10자리, 8자리 대표번호도)으로 바꿔 저장·표시. 글자가 섞이면 그대로 둠.

주요 계산: 미납 = 월세+관리비−입금(청구일이 지난 줄만, sub 줄은 입금만 뺌). 만기는 계약기간(입주일~만기일)만큼 묵시적갱신. 자동 청구는 차임일 당일, 마지막 청구 후 92일 넘으면 멈춤. 계약 해지 종료일이 지나도 입주 처리 전까지는 계속 청구(자동 청구를 끈 호실만 멈춤). 청구 줄이 하나도 없으면(새 임차인) 선납이라 입주일(92일 안)에 첫 청구(`firstDue`). 입주 처리는 이름·연락처·보증금·월세·관리비(빈칸=0)·차임일(빈칸=입주일의 날)·비고·이월·미납 기준·외국인을 새 임차인 것으로 모두 바꾸고(호실 화면 비고 umemo, 방 구조, 면적은 유지) 바로 자동 청구를 돌림. 자동 청구 잠금 이름(ABH)은 화면마다 하나. 자동 청구 줄 비고는 비워 둠(예전 "자동 청구" 글은 화면에서 숨김). 중복 입금: 같은 호실에 입금일·입금액이 같은 줄이 둘 이상이면 줄을 표시(`dupRows`, "같은 입금 또 있음" + [2회 입금 맞음] 버튼)하고 칸 입력 때 알림, 빠른 입금은 확인 창(`dupWarn`). 확인하면 그 줄 비고에 "2회 입금"(`dupConfirm`) → 비고에 2회 입금이 있는 짝은 표시 안 함.

## 수정하는 순서

1. `git pull` 후 `index.html`(필요하면 `firebase-app.js`)을 고칩니다. 바꾼 곳 외에는 건드리지 않습니다.
2. 스크립트 문법을 확인합니다: `index.html`의 각 `<script>` 블록을 꺼내 `node --check`, `firebase-app.js`는 `node --check --input-type=module`.
3. 화면을 봅니다: `python3 -m http.server 8765 &` 후 `node dev/smoke-test.js` (Firebase SDK를 `dev/fbstub/`의 가짜 모듈로 바꿔 끼워 관리자 로그인까지 확인, `BACKUP=<백업 json 경로>`를 주면 가져오기까지). 백업 json은 사용자에게 받은 것을 작업 폴더 밖에만 두고 저장소에 넣지 않습니다. PC 폭과 휴대폰 폭(390px), 밝은/어두운 화면을 봅니다.
4. 커밋 메시지는 한국어로 무엇을 바꿨는지 씁니다. `main`에 바로 push 하면 1~2분 뒤 앱에 반영됩니다.
5. `sw.js`가 화면 파일을 저장해 두므로, 큰 변경 뒤에는 `CACHE` 이름 숫자를 올려(`namu-shell-v2` …) 새 버전을 바로 받게 합니다.

## 꼭 지킬 것

- 세입자 데이터(이름·연락처·입금, 백업 json, 단독 html, 엑셀)를 저장소에 절대 올리지 않습니다. 저장소는 공개입니다.
- 저장 형식이 바뀌는 수정(필드 이름 변경, 구조 변경)은 먼저 사용자에게 알리고, 기존 데이터를 새 형식으로 읽거나 옮기는 코드를 함께 넣습니다. 데이터를 지우는 변경은 사용자 확인 없이 하지 않습니다.
- `firebase-app.js`의 `OWNER`와 `firestore.rules`의 관리자 이메일은 항상 같아야 합니다. 규칙을 바꾸면 사용자에게 붙여넣을 전체 규칙을 채팅으로 줍니다.
- 결제(Blaze) 요금제가 필요한 기능(Cloud Functions, Storage 등)은 쓰지 않습니다.
- 화면 글은 한국어, 숫자는 가운데 정렬, 색은 CSS 토큰(`--accent`, `--renew-bg`, `--term-bg`, `--new-bg` 등)만 씁니다. 묵시적갱신=초록 배경, 계약 해지=빨강 배경, 새 계약=파랑 배경입니다.
- 사용자에게 설명할 때는 코드 용어 대신 화면에서 보이는 말로 짧게 말합니다.
