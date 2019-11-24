## MelonChartParser API - Parsing Methods (수정중)
###
> 권장 및 주의사항
* 한 클래스에서는 하나의 종류의 파싱만 하는 것을 권장한다.
* 노래 1곡에 대한 상세 정보 파싱 메소드는 커뮤니티 기능 용으로 만들었으므로<br/>차트 리스트를 파싱하여 보여주는 클래스에서 사용을 권장하지 않는다.
* 파싱 메소드들은 반환 형이 `void` 형으로 데이터를 반환하지 않는다. 다른 `get` 메소드 들을 통해 데이터를 얻을 수 있다.
* 메소드가 비정상적으로 작동됐을 때는 콘솔 창에 대략적인 원인 및 이유가 출력된다.
### 
가장 먼저, 클래스 생성과 파싱 메소드 호출이 필요하다. 파싱 함수 전에 다른 `get` 메소드들은 사용하지 못한다.
### 
> 클래스 생성 및 멜론 차트 100곡 파싱 메소드 호출 방법
``` java
MelonChartParser melonParser = new MelonChartParser();
melonParser.chartDataParsing();
```
### 
### 
> 차트 100 파싱 메소드
* `chartDataParsing()` : 차트 순위 1위부터 100위까지 데이터를 파싱하여 한 곡에 대한 정보를 `JSONObject`로 만들고<br/>정보들을 총 합하여 `JSONArray`로 만든다.  `앨범이름, 작은 이미지 링크, 가수 이름, 순위, 제목, 노래 아이디, 좋아요 숫자`를 파싱한다.함.<br/>`JSONObject`의 `key`는 `albumName, smallImageUrl, artist, rank, title, songId, likeNum`로 지정됨.<br/>데이터의 형식은 다음과 같다.
``` java
[{"albumName":"앨범이름","smallImageUrl":"이미지url링크","artist":"가수이름","rank":"순위","title":"노래제목","songId":"노래아이디","likeNum":"좋아요숫자"},
{"albumName":"앨범이름","smallImageUrl":"이미지url링크","artist":"가수이름","rank":"순위","title":"노래제목","songId":"노래아이디","likeNum":"좋아요숫자"},
...]
```
### 
###
> 클래스 생성 및 노래 1곡에 대한 상세 정보 파싱 메소드 호출 방법
###
``` java
MelonChartParser melonParser = new MelonChartParser();
melonParser.songDetailDataParsing(songId); // String

MelonChartParser melonParser = new MelonChartParser();
melonParser.songDetailDataParsing(jsonObject); // JSONObject

MelonChartParser melonParser = new MelonChartParser();
melonParser.songDetailDataParsing(title, chartListData); // String, JSONArray

MelonChartParser melonParser = new MelonChartParser();
melonParser.songDetailDataParsing(rank, chartListData); // int, JSONArray
```

> 노래 1곡에 대한 상세 정보 파싱 메소드
* `songDetailDataParsing(String songId)` : songId는 차트 파싱에서 얻어 올 수 있으므로 따로 저장 후에,<br/>커뮤니티 클래스로 넘겨주는 것을 추천한다.
* `songDetailDataParsing(JSONObject obj)` : 차트 파싱에서 얻은 JSONArray의 1개 원소인 JSONObject를 넣어 사용하면 된다.<br/>이 역시 따로 저장 후에, 커뮤니티 클래스로 넘겨주는 것을 추천한다.
* `songDetailDataParsing(String title, JSONArray chartListData)` : JSONArray인 chartListData에서 title에 해당하는<br/>JSONObject를 찾아, 그 JSONObject 내의 songId 값을 이용하여 파싱한다.
* `songDetailDataParsing(int rank, JSONArray chartListData)` : JSONArray인 chartListData에서 rank - 1 번째에 해당하는<br/>JSONObject 내의 songId 값을 이용하여 파싱한다.
###
* 쉽고 사용하기 편한 `songDetailDataParsing(String songId)`나 `songDetailDataParsing(JSONObject obj)` 를 권장한다.
* 상세 정보 파싱에는 songId 값이 필요하기 때문에 위의 메소드들은 songId를 입력받거나, 찾아서 파싱한다.
* 4개의 메소드 모두 같은 작업을 진행한다.
* 노래 1곡에 대한 상세 정보 파싱 메소드는 노래 1곡에 대한 상세 정보를 파싱하여 `JSONObject`로 만든다.<br/>`큰 이미지 url 링크, 발매일, 장르`를 파싱함.<br/>`JSONObject`의 `key`는 `imageUrl, releaseDate, genre`로 지정됨. 데이터의 형식은 다음과 같다.
``` java
{"imageUrl":"이미지url링크","releaseDate":"발매일","genre":"장르"}
```