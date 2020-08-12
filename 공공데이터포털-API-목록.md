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

