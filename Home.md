![크기변환 logo4](https://user-images.githubusercontent.com/116870666/234500415-310bb686-f328-4bca-8822-abcbe9a74b57.png)
***
# 📌 Product
## ✔️ 상품 
- 상품 등록 시 기본키로 “productId” 를 사용하였고 상품 추가 시 값이 1씩 자동 증가한다.<br>
- 상품명은 null 이 될 수 없고 중복이 불가능 하기 때문에 not null, unique 설정<br>
- 일 대 다 관계로 위시리스트, 주문목록, 댓글, 이미지 구현<br>
- 상품을 가등록 상태이거나 이미지가 없는 상품을 위해서 0일 때 이미지가 없고 1일 때 이미지가 있음<br>
- 카테고리 : it(아이티) / enter(예체능) / design(디자인) / office(사무) / marketing(마케팅) / invest(재테크)<br>
     각각의 카테고리별로 정렬해서 고객 입장에서의 편의성을 살림
***
<details>
<summary>💻 code(ProductEntity)</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
## 접은 제목
접은 내용
</details>