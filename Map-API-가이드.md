## **Map API가 필요한 요구사항**

**Must Have:** 

- 검색 필터
    - 출발지, 도착지 Map에서 장소 선택
- 코스 상세 정보 조회
    - 유저는 추천 코스에 대해 가시적으로 받아들이기 위해서 지도를 원한다.
    - 코스 사이는 기본적으로 직선으로 표시하고 나중에 추가적으로 수정
    - 유저는 여행 장소의 기본 정보를 얻기 위해서 장소 이름을 누르면 관련 링크(장소 상세 정보)로 이동하기 를 원한다.
- 장소 상세 정보 조회
    - 유저는 장소의 위치를 지도를 통해 확인할 수 있기를 원한다.
- 유저의 코스 등록
    - ⚠(보류) 유저는 코스 작성의 편리함을 위해 장소를 검색하여 선택하기를 원한다.

**Should Have:**

- 코스 조회
    - 현재 위치에서 코스를 추천받기 원하는 유저는 자신의 현재 위치를 기반으로 추천받기를 원한다.
    

## Map API 제공 기능

Kakao

- [[다른 이미지로 마커 생성하기](https://apis.map.kakao.com/web/sample/basicMarkerImage/)](https://apis.map.kakao.com/web/sample/basicMarkerImage/)
- [[여러개 마커 표시하기](https://apis.map.kakao.com/web/sample/multipleMarkerImage/)](https://apis.map.kakao.com/web/sample/multipleMarkerImage/) → 코스에 출발지, 경유지, 도착지 표시
- [[여러개 마커에 이벤트 등록하기2](https://apis.map.kakao.com/web/sample/multipleMarkerEvent2/)](https://apis.map.kakao.com/web/sample/multipleMarkerEvent2/) → 장소 선택에 활용 가능
- [[선의 거리 계산하기](https://apis.map.kakao.com/web/sample/calculatePolylineDistance/)](https://apis.map.kakao.com/web/sample/calculatePolylineDistance/) → 코스에 선긋기 및 거리, 시간 계산
- [[닫기가 가능한 커스텀 오버레이](https://apis.map.kakao.com/web/sample/removableCustomOverlay/)](https://apis.map.kakao.com/web/sample/removableCustomOverlay/) → 장소 장세 정보 확인 가능
- [[다양한 이미지 마커 표시하기](https://apis.map.kakao.com/web/sample/categoryMarker/)](https://apis.map.kakao.com/web/sample/categoryMarker/) → 지도에서 장소 카테고리 별로 조회 가능
- [[draggable 마커 이벤트 적용하기](https://apis.map.kakao.com/web/sample/addDraggableMarkerDragEvent/)](https://apis.map.kakao.com/web/sample/addDraggableMarkerDragEvent/) → 출발지, 경유지, 도착지 등록에 활용 가능
- [[지도 영역 밖의 마커위치 추적하기](https://apis.map.kakao.com/web/sample/markerTracker/)](https://apis.map.kakao.com/web/sample/markerTracker/) → 코스 영역이 가변적일 경우 활용 가능

Naver

## 사용할만한 기능

Kakao

- [[키워드로 장소 검색](https://developers.kakao.com/docs/latest/ko/local/dev-guide#search-by-keyword)](https://developers.kakao.com/docs/latest/ko/local/dev-guide#search-by-keyword)
- [[카테고리로 장소 검색](https://developers.kakao.com/docs/latest/ko/local/dev-guide#search-by-category)](https://developers.kakao.com/docs/latest/ko/local/dev-guide#search-by-category)

Naver

## 참고자료

- **[[React에서 지도 API 사용하기(카카오맵) - Codestates 수료생 김지윤](https://www.youtube.com/watch?v=73BPjRKCBBs&t=105s)](https://www.youtube.com/watch?v=73BPjRKCBBs&t=105s)**
- ****[[[sw분석] 카카오맵 Vs 네이버지도, 더 좋은 지도 앱은?](https://velog.io/@chy0428/sw%EB%B6%84%EC%84%9D-%EC%B9%B4%EC%B9%B4%EC%98%A4%EB%A7%B5-Vs-%EB%84%A4%EC%9D%B4%EB%B2%84%EC%A7%80%EB%8F%84)](https://velog.io/@chy0428/sw%EB%B6%84%EC%84%9D-%EC%B9%B4%EC%B9%B4%EC%98%A4%EB%A7%B5-Vs-%EB%84%A4%EC%9D%B4%EB%B2%84%EC%A7%80%EB%8F%84)****