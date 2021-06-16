[네이버 뉴스 api 이용.](https://developers.naver.com/docs/search/news/)

client에서 api를 호출하려고 했으나 보안 상 막혀있어서 BFF서버를 통해서 네이버 뉴스 api를 호출하고, client에서 BFF서버의 api를 호출해서 뉴스에 관한 정보를 받아오는 방식을 사용.

썸네일은 네이버 api에서 자체적으로 제공하지 않는 정보이기 때문에 네이버 api에서 받아온 뉴스의 링크와 node.js에서 제공하는 모듈인 cheerio를 사용하여 썸네일을 직접 받아오는 방식을 택함.

받아온 정보는 map함수를 이용하여 렌더링.