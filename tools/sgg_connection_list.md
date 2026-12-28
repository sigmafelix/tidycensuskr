# 시군구 해상 교량·해저터널 연결과 공간가중행렬

자료 확인일: 2026-11-03.

## 판정 및 기준 시점

각 연도(2010, 2015, 2020, 2025) **12월 31일**까지 개통한, 서로 다른 시군구를 직접
잇는 해상 도로 교량·해저터널을 추가한다. 해상 만·하구 횡단 교량도 포함한다.
일반 내륙 하천 교량, 철도·수로 터널, 제방·매립도로는 별도 간선으로 추가하지 않는다.
이는 교통망 최단경로나 모든 자동차 통행 가능성을 나타내는 행렬이 아니다.

`w_mat_o_YYYY`는 `sf::st_touches()`의 Queen 인접과 확인된 공유 꼭짓점 보정을 사용하며 해상 교량은 포함하지 않는다.
`w_mat_YYYY`는 이에 해상 연결을 합집합한다. 대칭 정수 0/1, 대각선 0이며,
같은 시군구 안의 시설과 동일 쌍의 평행 시설은 추가 간선을 만들지 않는다.
연도 내 정확한 개통일이 필요한 시설은 아래 비고에 기록했다. 연도만 확인된
오래된 시설에 임의의 날짜를 부여하지 않았다. 시설 전수대장과 대조한 완전성 보장은 아니다.

행·열은 경계 객체의 기존 순서를 유지하며 `adm2_code`를 이름으로 가진다.
2020년에는 수정 GeoJSON의 도형만 기존 패키지 sf 객체에 코드로 맞춰 교체했다.
2010·2015·2025년에는 `tidycensuskr.sf/inst/extdata/adm2_sf_YYYY.rds`를 입력으로 삼아
각 연도 도형의 겹침을 수정·검증한 후 패키지에 포함했다. 미래 빈티지로 과거를 바꾸지 않았다.
2025년 코드는 해당 경계 빈티지로 별도 매핑했다. 2010년 서해대교의 당진 종점은
시 승격 전 당진군 `34390`이며, 2015·2020년 당진시 `34080`을 소급 적용하지 않았다.

## 시설 목록

기계 판독 가능한 원본은 `sgg_marine_connections.csv`이다. 첫 연결연도는 같은 쌍의
연속 접근이 성립한 시점이며, 노량대교 등 후속 평행 시설의 개통연도와 구별한다.

| 시설 | 종류 | 시군구 종점 | 연결 시작연도 | 근거 및 비고 |
| --- | --- | --- | --- | --- |
| 강화대교·초지대교 | bridge | 김포시–강화군 | 1970 | [자료](https://www.ganghwa.go.kr/open_content/main/bbs/bbsMsgDetail.do?bcd=report&msg_seq=4081&pgno=1634) 강화대교 구교 1970, 신교 1997; 초지대교 2002 |
| 영종대교 | bridge | 인천 중구–서구 | 2000 | [자료](https://www.codil.or.kr/filebank/original/MA/OTKCMA211234/OTKCMA211234.pdf)  |
| 인천대교 | bridge | 인천 중구–연수구 | 2009 | [자료](https://www.incheon.go.kr/world/wd020302/3056254)  |
| 선재대교 | bridge | 안산 단원구–옹진군 | 2000 | [자료](https://www.incheon.go.kr/world/wd020302/3056254) 영흥대교(2001)는 양 끝 모두 옹진군; 실제 시군구 간 교량은 선재대교 |
| 거제대교 | bridge | 통영시–거제시 | 1971 | [자료](https://www.codil.or.kr/filebank/original/EC/OTKCEC240468/OTKCEC240468.pdf)  |
| 남해대교·노량대교 | bridge | 하동군–남해군 | 1973 | [자료](https://www.namhae.go.kr/portal/Index.do?c=WW0501060000) 노량대교 2018; 같은 쌍 중복 처리 |
| 창선·삼천포대교 | bridge | 사천시–남해군 | 2003 | [자료](https://www.namhae.go.kr/tour/00007/00017/00099.web?amode=view&idx=13)  |
| 진도대교 | bridge | 해남군–진도군 | 1984 | [자료](https://theme.archives.go.kr/next/daily/viewMain.do?selectDay=20141018)  |
| 완도교·완도대교 | bridge | 해남군–완도군 | 1969 | [자료](https://theme.archives.go.kr/next/chronology/searchArchive.do?page=313)  |
| 압해대교 | bridge | 목포시–신안군 | 2008 | [자료](https://www.jeonnam.go.kr/contentsView.do?menuId=jeonnam0606030700)  |
| 김대중대교 | bridge | 무안군–신안군 | 2013 | [자료](https://cn.shinan.go.kr/download/etc1/2016/02.pdf) 1975 해제–지도 연결은 제방이므로 별도 교량 간선 아님 |
| 거가대교 | bridge | 부산 강서구–거제시 | 2010 | [자료](https://www.busan.go.kr/nbtnews/164612) 2010-12-14 개통; 가덕해저터널과 동일 시군구 쌍 |
| 원산안면대교 | bridge | 보령시–태안군 | 2019 | [자료](https://www.molit.go.kr/USR/NEWS/m_71/dtl.jsp?id=95083261&lcmspage=107) 2019-12-26; 칠산대교와 함께 발표된 개통 자료 |
| 고금대교 | bridge | 강진군–완도군 | 2007 | [자료](https://www.codil.or.kr/filebank/original/EC/OTKCEC240468/OTKCEC240468.pdf)  |
| 이순신대교 | bridge | 여수시–광양시 | 2013 | [자료](https://m.yeosu.go.kr/tour/leisure/bridge/yisunsin_bridge) 2013 정식 개통; 2012 임시 개통은 대상 연도 판정에 영향 없음 |
| 팔영대교 | bridge | 여수시–고흥군 | 2016 | [자료](https://www.codil.or.kr/filebank/original/EC/OTKCEC240468/OTKCEC240468.pdf) 2016-12-27 |
| 영도대교·부산대교 | bridge | 부산 중구–영도구 | 1934 | [자료](https://bpa.localityarchives.org/collections/show/11) 영도대교 1934; 2007–2013 공사 중에는 1980 개통 부산대교로 동일 쌍 연결 유지 |
| 남항대교 | bridge | 부산 서구–영도구 | 2008 | [자료](https://www.bisco.or.kr/image/down/present_form.pdf)  |
| 부산항대교 | bridge | 부산 남구–영도구 | 2014 | [자료](https://www.busan.go.kr/news/snsbusan01/view?dataNo=44721&gugun=Prev) 2014-05-23 통행 개시 |
| 광안대교 | bridge | 부산 수영구–해운대구 | 2003 | [자료](https://www.busan.go.kr/news/snsbusan02/view?dataNo=8161&gugun=Next) 시 공식 자료의 남천동–우동 종점 |
| 을숙도대교 | bridge | 부산 강서구–사하구 | 2009 | [자료](https://www.busan.go.kr/news/snsbusan01/view?dataNo=44721&gugun=Prev) 해안 하구 횡단 |
| 서해대교 | bridge | 평택시–당진시 | 2000 | [자료](https://www.pa.go.kr/portal/contents/stroll/publication/publicationDetail.do?artid=1295401&catid=c_pa020518) 2000-11-10; 아산만 횡단; 2010년은 당진군 34390, 2012년 시 승격 이후 34080 |
| 칠산대교 | bridge | 무안군–영광군 | 2019 | [자료](https://www.molit.go.kr/USR/NEWS/m_71/dtl.jsp?id=95083261&lcmspage=107) 2019-12-18 |
| 동백대교 | bridge | 군산시–서천군 | 2018 | [자료](https://www.molit.go.kr/USR/NEWS/m_71/dtl.jsp?id=95081712&lcmspage=1) 2018-12-27; 금강 하구 횡단 |
| 가덕해저터널 | subsea_tunnel | 부산 강서구–거제시 | 2010 | [자료](https://www.busan.go.kr/nbtnews/164612) 거가대로 2010-12-14, 거가대교 쌍과 중복 |
| 북항해저터널 | subsea_tunnel | 인천 중구–서구 | 2017 | [자료](https://www.newswire.co.kr/newsRead.php?no=846908) 2017-03-23; 신흥동–원창동 종점. 동구 경유를 동구 출입 연결로 오인하지 않음; https://www.igex.co.kr/html/company/company02.html |
| 보령해저터널 | subsea_tunnel | 보령시 내부 | 2021 | [자료](https://www.molit.go.kr/USR/NEWS/m_71/dtl.jsp?id=95086259&lcmspage=69) 2021-12-01; 2020 미개통, 2025에도 동일 시군구로 추가 간선 없음 |
| 통영해저터널 | subsea_tunnel | 통영시 내부 | 1932 | [자료](https://www.utour.go.kr/01198/01963/01214.web) 동일 시군구로 추가 간선 없음 |
| 제3연륙교 | bridge | 인천 중구–서구 | 2026 | [자료](https://www.incheon.go.kr/mayor_8/MA040101/view?curPage=1&repSeq=DOM_0000000013859567) 2026-01-05; 모든 대상 연도 제외 |
| 신도평화대교 | bridge | 인천 중구–옹진군 | 2026 | [자료](https://isum.incheon.go.kr/spot/list.do?isChangeDistrict=N&isRandom=N&key=2407020020&sc_districtCd=124&sc_isleSn=187) 2026-07-14; 모든 대상 연도 제외 |

## 중요 제외 및 중복 판정

- 해제–지도는 1975년 **제방** 연륙이며 지도대교(2004)는 지도–사옥도 사이로 양 끝이
  신안군이다. 이를 2010년 무안–신안 교량 간선으로 잘못 넣지 않았다.
  [해양경찰청의 제방 설명](https://www.kcg.go.kr/seohaecgh/na/ntt/selectNttInfo.do?nttSn=33332).
- 영흥대교(2001)의 양 끝은 옹진군이다. 안산 단원구–옹진군 간선은 **선재대교(2000)**다.
- 영도대교 공사 기간에도 부산대교(1980)가 부산 중구–영도구 연결을 유지했다.
- 북항해저터널은 2017년 개통한 인천 중구 신흥동–서구 원창동 간 연결이다.
  동구 아래를 통과한다는 이유로 동구 진출입 간선을 만들지 않았다. 영종대교와 같은
  시군구 쌍이어서 이 터널로 추가되는 새 간선은 없다.
- 가덕해저터널은 거가대로의 일부이며 부산 강서구–거제시 쌍을 중복 계산하지 않는다.
- 보령해저터널은 2021년 12월 1일 개통하여 2020년에는 제외한다. 2025년에도 양 끝이
  모두 보령시이므로 대각선이나 보령–태안의 별도 터널 간선을 만들지 않는다.
  보령–태안 직접 쌍은 원산안면대교(2019)가 만든다.
- 제3연륙교(2026년 1월)와 신도평화대교(2026년 7월)는 모든 대상 연도에서 제외한다.
  2026년 개편된 인천 행정구역 코드를 과거 경계에 소급하지 않았다.

## 결과

| 데이터셋 | 시군구 수 | 비방향 연결 쌍 | 고립 시군구 수 |
| --- | ---: | ---: | ---: |
| w_mat_o_2010 | 251 | 641 | 7 |
| w_mat_2010 | 251 | 655 | 1 |
| w_mat_o_2015 | 252 | 652 | 8 |
| w_mat_2015 | 252 | 666 | 1 |
| w_mat_o_2020 | 250 | 640 | 8 |
| w_mat_2020 | 250 | 659 | 1 |
| w_mat_o_2025 | 252 | 646 | 8 |
| w_mat_2025 | 252 | 664 | 1 |

2020년에는 Queen 640쌍에 해상 연결 **19쌍**이 추가된다. 시설 목록 행 수와 새 간선 수는
같지 않다. 시설별·연도별 `connections_YYYY.csv`의 `status`에서 `added`, `already_queen`,
`duplicate_pair`, `same_district`, `not_open_by_cutoff`를 구별한다.

## 경계 위상과 해석의 한계

2010·2015년 원본 경계망을 평면 분할하여 겹친 면의 소속을 수정했다. 단독 소속인 면은
고정하고, 겹친 면은 단독 영역과 공유하는 경계가 가장 긴 시군구에 귀속했다. 동점은
코드 순서로 결정하고 모든 동점과 면적 변화를 감사표에 남겼다. 전체 육지 합집합과
기존의 정확한 Queen 접촉을 보존했다. 원본의 구멍·해협은 오류라는 독립 근거 없이
메우지 않았다. 유효한 coverage에도 구멍이 있을 수 있으므로, 이것을 전국 수역의 완전한
복원이나 모든 실제 이웃의 전수 확인으로 해석하지 않는다.

2025년 원본 도형은 겹침·공유 경계 판정상 유효하고, 단순화 전 원본과 기하학적 Queen
645쌍이 일치한다. 사용자가 확인한 구로·영등포·동작·관악의 공유 꼭짓점은 두 행렬에
보정했다. 기존에 빠진 구로–동작 1쌍을 더해 Queen 646쌍, 해상 연결 포함 664쌍이다.
경계 도형은 유지하며 queen_adjacency_overrides.csv와 queen_overrides_2025.csv로 추적한다.
`repair_topology_summary.csv`와 `repair_YYYY_provenance.json`에서 연도별 결과를 확인할 수 있다.
추가 수정의 허용 범위는 원본 겹침 면이며, GEOS로 측정한 차이의 수치 잔여는 전국 합계
0.001m² 미만이고 1mm 확장 진단 마스크 밖에서는 0.00001m² 미만이다. 이 마스크는 검증에만 쓰며
실제 경계를 버퍼링하거나 스냅하지 않는다. 원본 속성·행 순서·코드 형식을 유지했다.

2020년은 2015년의 역사적 증거 및 2020년 도형만으로 수정했고, 2025년으로 끼워 맞추지
않았다. 250개 도형이 유효하고 폴리곤 겹침이 없으며, 구로·영등포·동작·관악의 한 점
공유를 복원했다. 2015년 참고 이웃 8쌍은 미복원이며 2020년만의 2쌍은 역사 확인 대상으로
유지했다. `unrestored_reference_pairs.csv`와 `contacts_requiring_historical_review.csv`를
함께 제공한다. 상세 수정 방법과 면적 변화는 `repair_provenance_2020.json` 및 소스 저장소의
`tools/adm2_topology_2020/README.md`를 참조한다.

Queen 계산은 GEOS 접촉 판정과 위의 확인된 공유 꼭짓점 보정을 사용하며 소프트웨어 버전과 입력 해시는
`*_order.json`에 있다. 과거 tools 결과와 2010·2015년 링크 수가 각각 1쌍씩 달라진 것은
현 환경에서 원본 경계를 다시 판정한 결과이며 과거 출력의 숫자를 재사용하지 않았다.

## 저장·재현

- `tidycensuskr/data/`: 2020년 경계·행렬 및 기존 통계·격자 데이터.
- `tidycensuskr.sf/data/`: 2010·2015·2025년 경계 3개 및 행렬 6개를 정식 데이터셋으로 등록.
- `w_mat_YYYY.rda`, `w_mat_o_YYYY.rda`: 해당 연도 담당 패키지에서 같은 이름으로 호출.
- `inst/extdata/spatial_weights/`: 코드 순서, 시설 목록, 판정 감사표, 요약, 수정 이력.
- pycensuskr `pycensuskr/data/`: 같은 8개 `.npy`와 `*_order.json`, 수정·검증된 GPKG의 네 ADM2 레이어.
- `tools/repair_adm2_topology_all_years.R`: 2010·2015·2025년 수정·독립 GEOS 검증 후보 생성.
- `tools/create_w_mat.R`: 기본 실행은 tools 아래 후보만 저장, `--publish`로 R data 교체.
- `tools/export_w_mat_numpy.py`: 기본 실행은 tools 아래 배열 후보만 저장.
- `tools/stage_python_spatial_weights.py`: Python 변경안을 tools 아래에 준비.
- pycensuskr `examples/v06_spatial_weights_moran.ipynb`: 배열을 읽어 코드로 관측치를
  정렬하고 libpysal W로 변환한 뒤 2020년 총인구의 log(1+인구)에 대한 Moran’s I 계산.
