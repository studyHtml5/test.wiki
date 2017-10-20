# 20170802
### 1. ****qualified_col_name vs column_name****

qualified_col_name indicates full column path for XML tables. Basically it stores the expression for this column. For regular columns it will be equal to column_name.

If you run:
<pre><code>   
select owner, table_name, column_name, data_type, qualified_col_name 
  from all_tab_cols 
 where column_name <> qualified_col_name;
</code></pre>
you will see returned columns from XML tables in XDB schema.

For example:

OWNER  TABLE_NAME       COLUMN_NAME   DATA_TYPE           QUALIFIED_COL_NAME
XDB    XDB$SIMPLE_TYPE  SYS_NC00074$  XDB$APPINFO_LIST_T  "XMLDATA"."RESTRICTION"."MIN_INCLUSIVE"."ANNOTATION"."APPINFO"
Update: For object tables qualified_col_name stores expression of type casting and accessing to attribute. For example:

create or replace type test1_obj as object(
   n1 number,
   n2 number,
   s1 varchar2(10),
   s2 varchar2(20)
)
not final;

create or replace type test2_obj under test1_obj(
  d1 date,
  d2 date
)
not final;

create table object_table of test1_obj;

select column_name, data_type, qualified_col_name 
  from user_tab_cols
where table_name = 'OBJECT_TABLE'
 order by internal_column_id;
For last 2 hidden system columns reserved for instances of type test2_obj we can see:

COLUMN_NAME     DATA_TYPE   QUALIFIED_COL_NAME
SYS_NC00010$    DATE        TREAT(SYS_NC_ROWINFO$ AS "TEST"."TEST2_OBJ")."D1"
SYS_NC00011$    DATE        TREAT(SYS_NC_ROWINFO$ AS "TEST"."TEST2_OBJ")."D2"

XDB -> XML DB





# 20171010
은숙씨 요청
날짜원장변경CSR요청
자금수지표 - 지급은행별:집금액:신한은행 확인요청  
>>> 테스트데이터때 없었던 신한집금 데이터가 앞에 영문자가 포함되서 들어옴    테스트데이터 : 신한집금   현재데이터 : AAC신한집금
자금수지표 - 자금운용:MMDA2차 금액확인요청
>>> 재확인 결과 정상
자금수지표 - 세금, 급여 확인요청
>>> 9월경에 이미 반영했음

신한은행 55590119269750   572,000,000원   삼성화재(주)202-81-45617
데이터 확인요청 - 즉시이체지급처리화면에서 처리 후    이체오류(계좌변경대상) : 정상처리   메세지뜬다고함
>>> 확인결과 펌취소건으로 판단하여 취소 요청건 확인

시재확인

경남은행통해서 일괄이체 나가는 대상이 실제로 0건인지 은숙씨에게 요청.

집금이체 정액출금 분할처리, 집금이체 안전비밀번호, 빨간버튼 권한처리, 경리계약관리 엑셀업로드, AAC신한집금 테스트 쿼리 반영
안전비밀번호 디자인을 조직별이체처리제어랑 같게 해달라고 요청.


유경씨 요청
자료추출 대상 엑셀 파일과 함께 자료추출 요청.
지급내역조회에 해당 거래처 및 대리점 코드로 조회하여 2013-2015년 데이터 조회하여 전달예정
2011-2012년 데이터는 차세대 이전 데이터라 발생전표 확인이 어려워 돈규과장님께 도움 요청 예정


# 20171011
시재확인
지급내역조회 2013-2015 데이터 조회 전달완료
광현씨 - HKAG26SERVER 10시이후 로그 요청(동욱차장님요청)
돈규과장님 - 자료추출 대상목록 암호화 해제 요청
어제 처음 경남은행으로 이체할 건수가 0으로 파일생성 비정상 종료되어 어제 오후의 수신 스케쥴러가 오늘 아침까지 모니터링하고 있어 이부분에 대해서 배치 파일 모니터링에 대해서 상황실에 확인.
>>> 확인결과 모니터링 특정 시간 설정가능 및 특정시간 대기 이후 비정상종료로 처리 가능. 추후 협의하에 처리.

수동과장님 요청 - 예금주조회(예금관리)
약관대출 - 전표승인 (자동전표처리) 건수가 많아서 timeout 확인됨. 배치로 처리해야할듯
지급내역 자료추출 - 고객코드로 나오는 부분을 사업자 번호로 변경 요청. 고객테이블 참조.

#20171012
약관대출 배치 처리 관련하여 지급조직이 회계팀으로 들어가는 문제 소스 확인
약관대출 배치 지급 처리 이후 후속처리 에러 김종중과장님께 확인 요청함
신문로 오즈사용법? 교육.
조직별이체처리제어, 지급내역조회 금액이 가끔 다른 경우 발생 형석차장님 요청
많았는데... 기억이 안남... 하루지나서 쓰려니..ㅠ

# 20171013
약관대출 경남은행 WINCMS내역 예금원장 비교 내역 5400건 누락 한번에 가능한지 제임씨 문의
 >>> 확인결과 timeout 가능성 높음. 건수가 많아 한번에 처리가 안됨

오즈툴 사용 교육 2-4시
유경씨 지급내역조회 리스트 자료추출 재요청(대리점코드 추가) 2013-2015년
종중과장님 약관대출 지급 이후 후속처리 에러 관련 로그메세지 요청
우리은행 - 입금,출금테스트 및 예금주조회, 이체결과조회 테스트 요청.
     잔액조회 에러로 인해 대외계 현준과장님께 확인 요청 : 우리은행까지 전문은 잘 보내지나 90초간 응답이 없어 자체 timeout발생
     우리은행 내부 확인요청 이후 연락안됨....
수수료내역관리.......

# 20171014-20171015(주말)
오즈 출력물 테스트 (토요일밤, 월요일-16일 새벽)...... 원복됨.         


# 20171016
종중과장님 - 신한으로 빠지는 10만원 대출지급금 후속처리 에러 확인요청 > 처리됨
유경씨 - 2015년도 지에스홈쇼핑, 우리홈쇼핑 지급내역 확인요청
은숙씨 자금수지표 및 자금신청 및 결과 수정요청(이전에 요청했고 CSR PL결제를 이날 받음)
제임씨 수수료내역관리 추가개발건으로 CSR 요청(CSR PL결제 이날 받음)
시재확인
금액 3049355원에 해당하는 데이터가 해당일자 거래내역 없읍니다 라는 에러 메세지를 뱉어낸다고
은숙씨가 지급오류건 지급오류원인 확인 요청함 > 확인결과 이체결과재조회 버튼을 누른 것으로 보임
이체처리결과조회 전문 요청으로 인한 에러 메세지임(해당은행에 확인)
원인 요청 이후 직접 지급이체 한것으로 지급 테이블 확인.
수수료내역관리.......

# 20171017
예금원장 WINCMS내역 비교 - 예금원장(대략 5천건) 결제 상신
 >>> Insert 이후 Update해야 함. 아직 Insert 결제 중.
석재차장님 - 대출수납취소 관련 운영전표 개발계로 이관 요청
             이관 후 취소 시 에러 발생 사유 요청
동욱차장님 배치서버 파일 확인요청
수수료내역관리.......

# 20171018
시재확인
은숙씨 펌취소 2건, 지급완료 1건 확인요청
  >>> 실제 은행 데이터는 지급취소되어서 지급되면 안되는데 지급된 건이라고 은행데이터에 표시됨 결과 재조회 요청으로 처리함
제임씨 분기별로 영업예산 사업비집행내역 2017.07-2017.09 데이터 요청 내일 오전중
소연대리님 약대에서 약18000건 정도 이체됐을 때 해당 수수료 확인 요청 내일 오전중
TOBESOFT - XPLATFORM 교육 11월 중순으로 연기.
수수료내역관리.......

# 20171019
시재확인
약대 이체 해당건 수수료내역 데이터 추출
영업예산 사업비 집행내역 돈규과장님께 검증요청 후 참고하여 다시 데이터 추출하여 제임씨에게 전달
형석차장님 기업은행(고객은행)으로 한달에 이체되는 건수 요청. 3개월 평균. 3개월치 추출함
경남은행 파일 생성 에러(오전) - 요청 파일에 실제 DB조회 결과보다 데이터가 적게 들어가 있었고, 종료표시가 없어 배치소스 오류인듯?
기존에 배치 운영에 있는 파일을 삭제한 후 배치를 다시 돌려야해서 삭제 요청 메일을 보낸후 오후 2시에 처리되어
다시 배치 수행 결제 완료 이후 배치 수행.  이후 30분뒤에 경남은행에 지급 확인한 뒤 파일을 받아서 후속처리. 끝!
수수료내역관리.......

# 20171020
시재확인
경남은행 ksnet 어제와 같은 오류발생.... 배치파일 수정 필요할 듯. .같은 방법으로 처리함
서비스계정신청 - 운영 배치 긴급상황시 파일 삭제 권한요청
수수료내역관리 개발.
우리은행 이체 테스트 잔액조회 테스트 성공.
월요일 실제 이체 진행 예정.