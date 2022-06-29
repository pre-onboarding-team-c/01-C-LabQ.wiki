# Open API 필수값
* KEY(인증키) default 키값 지정
* TYPE(요청파일타입) default json 지정
* SERVIE(서비스명) default DrainpipeMonitoringInfo, ListRainfallService 지정
* START_INDEX(요청시작위치) default 1 지정
* END_INDEX(요청종료위치) default 100 지정

# 요구사항 분석
* 데이터 JSON 전달
* 기본 서울시 하수관로 수위 현황 데이터 수집
  - 하수관로 수위 현황 데이터 얻는 함수 구현
* 기본 서울시 강우량 데이터 수집
  - 강우량 데이터 얻는 함수 구현
* 하수관로 수위, 강우량 데이터를 결합
  - GUBN_NAM(구분명), GU_NAME(구청명) 기준으로 데이터를 결합하는 함수 구현
* GUBN(구분코드)로 조회하는 REST API 구현
  - 하수관로 수위 조회
  - 하수관로 GUBN_NAM(구분명) 기준으로 강우량 조회 후 데이터 결합
---
* 하수관로 수위 목록 조회 REST API 구현
* 강우량 목록 조회 REST API 구현
* GUBN(구분코드), MEA_YMD(측정일자1), MEA_YMD2(측정일자2)로 강우량 조회하는 REST API 구현
* "some_url?gu_name='강남구'"로 조회하는 REST API 구현
* OpenAPI 문제로 xml 형식 문자열 파악하는 함수 구현
  - json 형식인데 xml 형식으로 넘어오는 경우가 있음

# API 설계
<table>
<tr>
    <th>Method</th><th>Endpoint</th><th>기 능</th><th>URL</th>
</tr>
<tr>
    <td>GET</td>
    <td>/drainpipes</td>
    <td>하수관로 수위 조회</td>
    <td>http://localhost:8081/drainpipes</td>
</tr>
<tr>
    <td>GET</td>
    <td>/drainpipes/:gubn</td>
    <td>하수관로 수위, 강우량 데이터 결합 조회</td>
    <td>http://localhost:8081/drainpipes/01</td>
</tr>
<tr>
    <td>GET</td>
    <td>/rainfalls</td>
    <td>강우량 조회</td>
    <td>http://localhost:8081/rainfalls</td>
</tr>
<tr>
    <td>GET</td>
    <td>/rainfalls?gu_name='구청명'</td>
    <td>강우량 강남구 조회</td>
    <td>http://localhost:8081/rainfalls?gu_name='강남구'</td>
</tr>
<tr>
    <td>GET</td>
    <td>/drainpipes/:gubn/:mea_ymd/:mea_ymd2</td>
    <td>하수관로 수위, 강우량 데이터 결합 조회</td>
    <td>http://localhost:8081/drainpipes/01/2022010106/2022010112</td>
</tr>
</table>
