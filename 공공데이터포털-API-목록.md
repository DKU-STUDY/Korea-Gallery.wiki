이미지 정보를 제공하는 api 를 모아보았습니다. 

## [한국관광공사 관광사진 정보](https://www.data.go.kr/data/15024675/openapi.do)
- [API DOCS 한국관광공사_관광사진갤러리_TourAPI활용매뉴얼_v1.1_20170706.docx](https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000001403628&fileDetailSn=0)

- 신청가능 트래픽 10000001 / 운영계정은 활용사례 등록시 신청하면 트래픽 증가 가능


활용승인 절차 개발단계 : 허용 / 운영단계 : 미허용

![image](https://user-images.githubusercontent.com/31977543/90034551-c0eed100-dcfb-11ea-999d-ff13da35180f.png)

### 사진갤러리 목록을 조회
제목으로 중복 콘텐츠를 제거하여 그룹화하고, 사진의 URL경로, 촬영월, 촬영장소 등의 내용을 목록으로 제공합니다.


- 서비스URL http://api.visitkorea.or.kr/openapi/service/rest/PhotoGalleryService/galleryList

![image](https://user-images.githubusercontent.com/31977543/90034073-21314300-dcfb-11ea-8c1b-e8dd83cc1fc7.png)

### 키워드검색을 통해 사진갤러리 목록을 조회
* 서비스URL http://api.visitkorea.or.kr/openapi/service/rest/PhotoGalleryService/gallerySearchList

![image](https://user-images.githubusercontent.com/31977543/90035163-76218900-dcfc-11ea-9d63-aacbb612f400.png)


### 사진갤러리 상세 목록을 조회
사진갤러리 목록 조회를 통해 제목에 해당하는 그룹화된 목록이며, 사진의 URL경로, 촬영월, 촬영장소 등의 내용을 목록으로 제공합니다.

- 서비스URL http://api.visitkorea.or.kr/openapi/service/rest/PhotoGalleryService/galleryDetailList

![image](https://user-images.githubusercontent.com/31977543/90035059-568a6080-dcfc-11ea-9e1f-70d7c613ab8b.png)


## [한국관광공사 생태관광 정보](https://www.data.go.kr/data/15016069/openapi.do)
친환경관광 및 지역경제 활성화을 위한 공정관광 정보 제공 지역별, 테마별 생태관광 정보 제공

- [TourAPI_GreenTour_Guide_v1.1_20170922.zip](https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000001391042&fileDetailSn=0)

### 지역 코드 조회
지역코드, 시군구코드 목록을 조회하는 기능입니다. 
지역기반 생태관광정보를 통해 지역별로 목록을 보여줄 경우, 지역코드를 이용하여 지역명을 매칭하기 위한 기능입니다.

- 서비스URL http://api.visitkorea.or.kr/openapi/service/rest/GreenTourService/areaCode

![image](https://user-images.githubusercontent.com/31977543/90036268-c8af7500-dcfd-11ea-8e55-c26fec3f64e0.png)


### 지역 및 시군구를 기반으로 생태관광정보 목록을 조회
파라미터에 따라 제목순, 수정일순(최신순), 등록일순, 인기순 정렬검색을 제공합니다.

![image](https://user-images.githubusercontent.com/31977543/90036521-1c21c300-dcfe-11ea-87fb-dc15307e6450.png)

![image](https://user-images.githubusercontent.com/31977543/90037006-a407cd00-dcfe-11ea-8001-1ddbec7777d7.png)


## [한국관광공사 무장애 여행 정보](https://www.data.go.kr/data/15012900/openapi.do)
주제와 가깝지는 않지만 추후. 이런 정보도 아이콘으로 표시해주면 좋을듯

## [대전광역시 문화관광(모범음식점)](https://www.data.go.kr/data/15000863/openapi.do)
- [대전광역시청_문화관광(음식점)_API활용가이드_v3.docx](https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000001513364&fileDetailSn=0)

음식 테마로 넣으면 괜찮을듯

## [대전광역시 문화관광(관광지)](https://www.data.go.kr/data/15000881/openapi.do)

## [대전광역시 문화관광(숙박정보)](https://www.data.go.kr/data/15001021/openapi.do)

## [대전광역시 문화관광(쇼핑)](https://www.data.go.kr/data/15000867/openapi.do)




