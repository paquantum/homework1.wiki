**1. products.jsp에서 제품 상세 페이지로 이동하는 버튼을 추가한다.**

**2. ProductController에서 @PathVariable을 이용해 넘어온 {productId} 파라미터로 DB에서 해당하는 정보를
가져오고 viewProduct를 리턴한다.**

**3. viewProduct.jsp는 넘어온 정보를 바탕으로 ${product.name}.jpg를 사용해 해당하는 image를 불러온다.
그 후, Grid 방식으로 오른편에 image에 대한 정보인 제품명, 설명, 제조업체, 카테고리와 가격을 표시한다.**

![scr4](https://user-images.githubusercontent.com/22573366/55545505-517cd080-5708-11e9-82ff-3f17470d7bb7.jpg)

**4. 홈페이지의 Products 메뉴화면으로 상세설명 페이지로 넘어가는 버튼이 추가된 것을 확인할 수 있다.**


![scr5](https://user-images.githubusercontent.com/22573366/55545512-5477c100-5708-11e9-926a-91e664f08c75.jpg)

**5. 노트북의 상세설명 버튼을 눌렀을 경우 나타나는 제품 상세 페이지이다.**