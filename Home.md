# Open API 필수값
**하수관로 수위**
* KEY(인증키) default 키값 지정
* TYPE(요청파일타입) default json 지정
* SERVIE(서비스명) default DrainpipeMonitoringInfo, ListRainfallService 지정
* START_INDEX(요청시작위치) default 1 지정
* END_INDEX(요청종료위치) default 구분코드의 고유번호에 따라 지정
* GUBUN(구분코드) default 01 지정
* 측정일자1는 요청시간 내림 - 1 / 측정일자2는 요청시간 내림

**강우량**
* START_INDEX(요청시작위치) default 1 지정
* END_INDEX(요청종료위치) default 10 지정

# 요구사항 분석
* 데이터 JSON 전달
* 기본 서울시 하수관로 수위 현황 데이터 수집
  - 하수관로 수위 현황 데이터 얻는 함수 구현
* 기본 서울시 강우량 데이터 수집
  - 강우량 데이터 얻는 함수 구현
* 하수관로 수위, 강우량 데이터를 결합
  - GUBN_NAM(구분명), GU_NAME(구청명) 기준으로 데이터를 결합하는 함수 구현
* 하수관로 수위 목록 조회 REST API 구현
* 강우량 목록 조회 REST API 구현
* GUBN(구분코드), MEA_YMD(측정일자1), MEA_YMD2(측정일자2), 페이지로 하수관로 조회하는 REST API 구현
  - GET /drainpipes?gubn=01&limit=1&meaYmd={MEA_YMD}&meaYmd2={MEA_YMD2}
* 페이지, GU_NAME(구청명)로 조회하는 REST API 구현
 - GET /rainfalls?limit=1&guName=강남구
* OpenAPI 문제로 xml 형식 문자열 파악하는 함수 구현
  - json 형식인데 xml 형식으로 넘어오는 경우가 있음

# API 설계
<table>
<tr>
    <th>Method</th><th>Endpoint</th><th>기 능 설 명</th><th>URL</th>
</tr>
<tr>
    <td>GET</td>
    <td>/drainpipes?gubn={01}&limit={1}&meaYmd={2022063009}&meaYmd2={2022060310}</td>
    <td>하수관로 수위 조회</td>
    <td>http://localhost:8081/drainpipes?gubn=01&limit=1&meaYmd={날짜시간}&meaYmd2={날짜시간}</td>
</tr>
<tr>
    <td>GET</td>
    <td>/rainfalls?limit={1}&guName={강남구}</td>
    <td>강우량 조회</td>
    <td>http://localhost:8081/rainfalls?limit={1}&guName={강남구}</td>
</tr>
<tr>
    <td>GET</td>
    <td>/combinations</td>
    <td>하수관로 수위, 강우량 데이터 결합 조회</td>
    <td>http://localhost:8081/combinations</td>
</tr>
</table>
