![크기변환 logo4](https://user-images.githubusercontent.com/116870666/234500415-310bb686-f328-4bca-8822-abcbe9a74b57.png)
***
# 📌 Product
## ✔️ 상품 Entity, Dto, Repository
- 상품 등록 시 기본키로 “productId” 를 사용하였고 상품 추가 시 값이 1씩 자동 증가한다.<br>
- 상품명은 null 이 될 수 없고 중복이 불가능 하기 때문에 not null, unique 설정<br>
- 일 대 다 관계로 위시리스트, 주문목록, 댓글, 이미지 구현<br>
- 상품을 가등록 상태이거나 이미지가 없는 상품을 위해서 0일 때 이미지가 없고 1일 때 이미지가 있음<br>

## 💻 code
<details>
<summary>ProductEntity</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
package org.project.omwp.entity;

import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.project.omwp.dto.ProductDto;
import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@ToString
@Entity
@Table(name = "product")
public class ProductEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // id 자동 1씩 증가
    @Column(name = "product_id")
    private Long productId;

    //  카테고리 : it / enter(예체능) / design(디자인) / office(사무) / marketing(마케팅) / invest(재테크)
    @Column(name = "product_type", nullable = false)
    private String productType;

    //  상품명 => not null, unique
    @Column(name = "product_name" ,nullable = false, unique = true)
    private String productName;

    //  상품설명
    @Column(name = "product_desc" ,nullable = false)
    private String productDesc;

    //  상품가격
    @Column(name = "product_price", nullable = false)
    private int productPrice;

    //  상품등록일
    @CreationTimestamp
    @Column(name = "product_create", updatable = false)
    private LocalDateTime productCreate;

    //  리뷰 수
    @Column(name = "review_count")
    private int reviewCount;

    @OneToMany(mappedBy = "productEntity", cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<WishEntity> wishEntities = new ArrayList<>();

    @OneToMany(mappedBy = "productEntity", cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<OrderlistEntity> orderlistEntities = new ArrayList<>();

    @OneToMany(mappedBy = "productEntity", cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<ReviewEntity> reviewEntities = new ArrayList<>();

    @OneToMany(mappedBy = "productEntity", cascade = CascadeType.REMOVE, orphanRemoval = true)
    private List<ImgEntity> imgEntities = new ArrayList<>();

    @Column(nullable = false)
    private int attachImg; //이미지 유무(1,0)
```
</details>

<details>
<summary>ProductDto</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class ProductDto {

    private Long productId;

    private String productType;

    private String productName;

    private String productDesc;

    private int productPrice;

    private LocalDateTime productCreate;

    private int reviewCount;

    private MultipartFile imgFile;

    private String imgOldName;
    private String imgNewName;
    private int attachImg; //이미지 유무(1,0)
```
</details>
<details>
<summary>ProductRepository</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
package org.project.omwp.repository;

import org.project.omwp.entity.ProductEntity;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface ProductRepository extends JpaRepository<ProductEntity, Long> {
    List<ProductEntity> findByProductType(String productType);

    List<ProductEntity> findByProductNameContaining(String search);

    @Query(value = " select p.* from product p where p.product_type = :product_type and p.product_name like '%:search%' ", nativeQuery = true)
    List<ProductEntity> findByProductTypeAndProductNameContaining(@Param("product_type") String productType, @Param("search") String search);

    List<ProductEntity> findByProductNameContainingAndProductTypeContaining(String search, String productType);
    Page<ProductEntity> findByProductNameContainingAndProductTypeContaining(String search, String productType,Pageable pageable);

    Page<ProductEntity> findAllByProductType(String productType, Pageable pageable);

    @Query(value = "select * from product where product_type =:type order by product_create desc",nativeQuery = true)
    List<ProductEntity> findByProductTypeDesc(@Param("type") String productType);

    @Modifying
    @Query(value = "update product p set p.review_count=p.review_count+1 " +
            "where p.product_id=:productId ",nativeQuery = true)
    void upReviewCount(@Param("productId") Long productId);

    Page<ProductEntity> findByProductId(Long productId, Pageable pageable);

    Page<ProductEntity> findByProductNameContaining(String search,Pageable pageable);

    Page<ProductEntity> findByProductTypeContaining(String search, Pageable pageable);

    Page<ProductEntity> findByProductPriceLike(int search, Pageable pageable);

    // 구매내역 페이징
    Page<ProductEntity> findAll(Pageable pageable);
}
```
</details>

***
## ✔️ 상품 등록
- it(아이티) / enter(예체능) / design(디자인) / office(사무) / marketing(마케팅) / invest(재테크)<br>
각각의 카테고리별로 상품을 세분화해서 고객 입장에서의 편의성을 살림
- 처음 구성시에는 상품쪽 Controller에 있었는데 상품 등록은 권한이 있는 사람만 등록이 가능하기
때문에 AdminController로 이동
- 상품을 등록시 상품의 이미지가 있는 것이 맞지만 상품이 아직 가등록되었거나 이미지가 없는<br>
상품도 있을 수 있다고 생각되어 이미지가 없으면 0으로 있으면 1로 설정함<br>

## 💻 code
<details>
<summary>ProductEntity</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품등록(이미지 없을 때)
    public static ProductEntity toProductEntity(ProductDto productDto){
        ProductEntity productEntity = new ProductEntity();
        // id 정보 필요 X
        productEntity.setProductType(productDto.getProductType());
        productEntity.setProductName(productDto.getProductName());
        productEntity.setProductDesc(productDto.getProductDesc());
        productEntity.setProductPrice(productDto.getProductPrice());
        productEntity.setAttachImg(0);
        productEntity.setReviewCount(0);  // 기본 리뷰수 0으로 설정 (int 타입은 null 허용시 에러)
        return productEntity;
    }

// 상품등록(이미지 있을 때)
public static ProductEntity toProductEntityGoImgInclude(ProductDto productDto) {
        ProductEntity productEntity = new ProductEntity();
        // id 정보 필요 X
        productEntity.setProductType(productDto.getProductType());
        productEntity.setProductName(productDto.getProductName());
        productEntity.setProductDesc(productDto.getProductDesc());
        productEntity.setProductPrice(productDto.getProductPrice());
        productEntity.setAttachImg(1);

        return productEntity;
    }
```
</details>
<details>
<summary>Product Service</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품등록 추가시
    @Transactional //추가, 삭제, 수정시 적용
    public void insertProduct(ProductDto productDto) throws IOException {

//        System.out.println(productDto.getProductDesc()+ " <<");
        //이미지가 없을 때
        if (productDto.getImgFile().isEmpty()){

            ProductEntity productEntity = ProductEntity.toProductEntity(productDto);
            productRepository.save(productEntity);
        }
        //이미지가 있을 때
        else {

            //1. 이미지 받아오기

            MultipartFile multipartFile = productDto.getImgFile();
            String originalImgName = multipartFile.getOriginalFilename(); //원본파일이름
            UUID uuid = UUID.randomUUID(); // 랜덤 이미지 이름

            String newImgName = uuid + "_" +originalImgName; //새로운 이미지 이름
            String filePath = "C:/saveFiles/" + newImgName; //이미지 경로

            multipartFile.transferTo(new File(filePath)); // 이미지 경로 탐색

            ProductEntity productEntity = ProductEntity.toProductEntityGoImgInclude(productDto);
            Long productId = productRepository.save(productEntity).getProductId();

            Optional<ProductEntity> productEntity1 = productRepository.findById(productId);
            ProductEntity productEntity2 = productEntity1.get(); //id에 해당하는 상품

            ImgEntity imgEntity = ImgEntity.toImgEntity(productEntity2, originalImgName, newImgName);
            imgRepository.save(imgEntity); // 파일저장
        }
    }
```
</details>
<details>
<summary>Product Controller → AdminController</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
### 🔔 insertGet
```java
//상품 등록시 url
    @GetMapping("/productInsert")
    public String insertGet(Model model) {

        model.addAttribute("productDto", new ProductDto());
        return "admin/adminProductInsert";
}
```
### 🔔 insertPost
```java
@PostMapping("/productInsert")
public String insertPost(@RequestParam("imgFile") MultipartFile files, ProductDto productDto) throws IOException {

        productService.insertProduct(productDto);
        return "redirect:/admin/productList";
}
```
</details>

## 🖥️ View
<details>
<summary>productinsert.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>Product Insert</title>
    <link rel="stylesheet" th:href="@{/css/product/productInsert.css}">
</head>

<body>
<div th:replace="~{fragments/common/header :: headerFragment}"></div>
<div class="productInsert">
    <div class="productInsert-con">
        <div class="productInsert-form">
            <form th:action="@{/product/productInsert}" method="POST" th:object="${productDto}" enctype="multipart/form-data">

                <ul>
                    <h2>상품 등록</h2>

                    <li class="s2">

                        <label th:for="productType">카테고리</label>
                        <input type="radio" th:field="*{productType}" value="It">아이티
                        <input type="radio" th:field="*{productType}" value="Enter">예체능
                        <input type="radio" th:field="*{productType}" value="Design">디자인
                        <input type="radio" th:field="*{productType}" value="Office">사무
                        <input type="radio" th:field="*{productType}" value="Marketing">마케팅
                        <input type="radio" th:field="*{productType}" value="Invest">재태크
                    </li>

                    <li class="s2">
                        <label th:for="productName">상품명</label>
                        <input type="text" th:field="*{productName}" placeholder="상품명을 입력하세요.">
                    </li>

                    <li class="s2">
                        <label th:for="productPrice">상품가격</label>
                        <input type="text" th:field="*{productPrice}" placeholder="가격을 입력하세요.">
                    </li>

                    <li class="s2">
                        <label th:for="productDesc">상품설명</label> <br>
                        <textarea name="productDesc" id="productDesc" cols="100" rows="30"></textarea>
                    </li>

                    <li class="s2">
                        <label th:for="imgFile">이미지 첨부</label> <br>
                        <input type="file" name="imgFile">
                    </li>


                    <li class="s3">
                        <input type="submit" value="상품등록" class="s3Sub">
                        <a th:href="@{/}" class="s3Sub">HOME</a>
                    </li>
                </ul>

            </form>
        </div>
    </div>
</div>
<div th:replace="~{fragments/common/footer :: footerFragment}"></div>
</body>
</html>
```
</details>
<details>
<summary>productinsert.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/reset.css);
@import url(../common/header.css);
@import url(../common/footer.css);
/*product insert*/

.error{
    color:#ff0000;
    font-size:8px;
    font-weight:bold;
 }

 .productInsert{
    width: 100%;
    height: auto;
    background: url(../img/shop1.jpg) no-repeat 50%/cover;
    /*흑백처리*/
    filter: grayscale(80%);
 }

 .productInsert .productInsert-con{
    width: auto;
    height: 900px;
    display: flex;
    justify-content: center;
    align-items: center;
 }

 .productInsert .productInsert-con .productInsert-form{
    flex:0 1 500px;
    border: 0px solid;
    padding: 20px;
    box-sizing: border-box;
    box-shadow: 0 0 5px #222222;
    border-radius: 5px 20px 5px 2px;
    background-color: #ffffff;
 }

 .productInsert .productInsert-con .productInsert-form ul{
    border-radius: 5px 20px 0px 0px;
    display: flex;
    flex-direction: column;
    border: 0px solid #ff0000;
    box-sizing: border-box;
    gap: 10px;
    background-color: rgb(194, 203, 255);
    /* padding: 0 20px; */
 }

 .productInsert .productInsert-con .productInsert-form ul li{
    border: 0px solid #faa453;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s1{
    border-radius: 5px 20px 0px 0px;
    background-color: rgb(83, 83, 255);
    color: #ffffff;
    font-size: 25px;
    font-weight: bold;
    padding: 10px 20px;
    box-sizing: border-box;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s2{
    padding: 5px 10px;
    box-sizing: border-box;
    display: flex;
    justify-content: space-between;
    gap: 5px;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s2 label{
    flex: 90px;
    background-color: rgb(83, 83, 255);
    color: #ffffff;
    padding: 5px 10px;
    box-sizing: border-box;
    line-height: 20px;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s2 input{
    flex: 4;
    /* background-color: #ffffff; */
    padding: 5px 10px;
    box-sizing: border-box;
    border: 1px solid #cccccc;
    line-height: 20px;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s3{
    padding: 5px 10px;
    box-sizing: border-box;
    display: flex;
    justify-content: space-between;
    gap: 5px;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s3 .s3Sub{
    flex: 1;
    text-align: center;
    border: 0;
    background-color: rgb(83, 83, 255);
    color: #ffffff;
    padding: 8px 0;
    cursor: pointer;
    transition: all 0.3s;
 }

 .productInsert .productInsert-con .productInsert-form ul li.s3 .s3Sub:hover{
    background-color: rgb(41, 41, 248);
    color: #ffffff;
    font-weight: bold; 
 }
```
</details>
<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_092916_1](https://user-images.githubusercontent.com/116870666/234516416-fa3de3f0-f9f2-4513-889f-42e442626488.jpg)
</details>

***
## ✔️ 상품 목록
- 카테고리  : it / enter(예체능) / design(디자인) / office(사무) / marketing(마케팅) / invest(재테크) 분리하여 가져올 수 있게끔 구현
- 상품 목록, 상품 상세 목록을 고객용, 관리자용을 따로 구별
- 상품 목록 고객의 편의성을 위해 상품 배치를 Grid이용
- 상품 상세페이지 (고객용) 구매하기 윗 공간에는 상품 상세 설명 이미지 삽입가능

## 💻 code (ProductService)
<details>
<summary>상품 목록 페이지</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품 목록
    // 상품 카테고리 별 페이지 가져오기(It)
    public List<ProductDto> ItProductListDo(String productType) {

        List<ProductEntity> ItProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> ItProductDtoList = new ArrayList<>();

        for(ProductEntity productEntity : ItProductEntityList){
            ItProductDtoList.add(ProductDto.toProductDto(productEntity));
        }


        return ItProductDtoList;

    }

    // 상품 카테고리 별 페이지 가져오기(Design)
    public List<ProductDto> DesignProductListDo(String productType) {
        List<ProductEntity> DesignProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> DesignProductDtoList = new ArrayList<>();

        for (ProductEntity productEntity : DesignProductEntityList){
            DesignProductDtoList.add(ProductDto.toProductDto(productEntity));
        }

        return  DesignProductDtoList;
    }

    // 상품 카테고리 별 페이지 가져오기(Enter)
    public List<ProductDto> EnterProductListDo(String productType) {
        List<ProductEntity> EnterProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> EnterProductDtoList = new ArrayList<>();

        for (ProductEntity productEntity : EnterProductEntityList){
            EnterProductDtoList.add(ProductDto.toProductDto(productEntity));
        }
        return EnterProductDtoList;
    }

    // 상품 카테고리 별 페이지 가져오기(Office)
    public List<ProductDto> OfficeProductListDo(String productType) {
        List<ProductEntity> OfficeProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> OfficeProductDtoList = new ArrayList<>();

        for (ProductEntity productEntity : OfficeProductEntityList){
            OfficeProductDtoList.add(ProductDto.toProductDto(productEntity));
        }
        return OfficeProductDtoList;

    }

    // 상품 카테고리 별 페이지 가져오기(Marketing)
    public List<ProductDto> MarketingProductListDo(String productType) {
        List<ProductEntity> MarketingProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> MarketingProductDtoList = new ArrayList<>();

        for (ProductEntity productEntity : MarketingProductEntityList){
            MarketingProductDtoList.add(ProductDto.toProductDto(productEntity));
        }
        return MarketingProductDtoList;
    }

    // 상품 카테고리 별 페이지 가져오기(Invest)
    public List<ProductDto> InvestProductListDo(String productType) {
        List<ProductEntity> InvestProductEntityList = productRepository.findByProductTypeDesc(productType);
        List<ProductDto> InvestProductDtoList = new ArrayList<>();

        for (ProductEntity productEntity : InvestProductEntityList){
            InvestProductDtoList.add(ProductDto.toProductDto(productEntity));
        }
        return InvestProductDtoList;

    }
```
</details>
<details>
<summary>상품 목록 페이징</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품 목록 페이징
    public Page<ProductDto> ProductPagingList(String productType,Pageable pageable) {

        //Page<ProductEntity> ItProductEntityList = productRepository.findAll(pageable);
        Page<ProductEntity> ProductEntityList = productRepository.findAllByProductType(productType,pageable);
        Page<ProductDto> ProductDtoList = ProductEntityList.map(ProductDto::toProductDto);

        return ProductDtoList;
    }
```
</details>
<details>
<summary>상품 상세 페이지</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품 목록 상세 페이지 가져오기
    public ProductDto findByProduct(Long id) {

        Optional<ProductEntity> optionalProductEntity = productRepository.findById(id);


        if (optionalProductEntity.isPresent()) {
            return ProductDto.toProductDto(optionalProductEntity.get());
        } else {
            return null;
        }
    }
```
</details>
<details>
<summary>관리자용 페이지 모든 상품 리스트</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
//관리자용 페이지 모든 상품 리스트
    public List<ProductDto> productListDo() {
        List<ProductEntity> productEntityList = productRepository.findAll();
        List<ProductDto> productDtoList = new ArrayList<>();

        for (ProductEntity productEntity : productEntityList) {
            productDtoList.add(ProductDto.toProductDto(productEntity));
        }
        return productDtoList;
    }
```
</details>
<details>
<summary>관리자용 페이지 모든 상품 리스트 페이징</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
//관리자용 페이징
    public Page<ProductDto> ProductAllPagingList(Pageable pageable) {
        Page<ProductEntity> ProductEntityList = productRepository.findAll(pageable);
        Page<ProductDto> ProductDtoList = ProductEntityList.map(ProductDto::toProductDto);

        return ProductDtoList;
    }
```
</details>

## 💻 code (ProductController)
<details>
<summary>상품 목록 페이지</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
@GetMapping("/productList")
    public String pagingList(@RequestParam("productType") String productType,
                             @PageableDefault(page = 0,size = 8, sort = "productId",
                                     direction = Sort.Direction.DESC) Pageable pageable,
                             Model model){


        if(productType.equals("It")||productType.equals("it")){
            List<ProductDto> productDtoList = productService.ItProductListDo(productType);
            model.addAttribute("productList",productDtoList);

            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList";
        }
        if(productType.equals("Design")||productType.equals("design")){
            List<ProductDto> productDtoList = productService.DesignProductListDo(productType);
            model.addAttribute("productList",productDtoList);

            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList2";
        }
        if(productType.equals("Enter")||productType.equals("enter")){
            List<ProductDto> productDtoList = productService.EnterProductListDo(productType);
            model.addAttribute("productList",productDtoList);

            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList3";
        }
        if(productType.equals("Office")||productType.equals("office")){
            List<ProductDto> productDtoList = productService.OfficeProductListDo(productType);
            model.addAttribute("productList",productDtoList);

            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList4";
        }
        if(productType.equals("Marketing")||productType.equals("marketing")){
            List<ProductDto> productDtoList = productService.MarketingProductListDo(productType);
            model.addAttribute("productList",productDtoList);

            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList5";
        }
        if(productType.equals("Invest")||productType.equals("invest")){
            List<ProductDto> productDtoList = productService.InvestProductListDo(productType);
            model.addAttribute("productList",productDtoList);
            Page<ProductDto> productList=productService.ProductPagingList(productType,pageable);

            Long total=productList.getTotalElements();
            int bockNum=4;
            int nowPage=productList.getNumber()+1;
            int startPage=Math.max(1,productList.getNumber()-bockNum);
            int endPage=productList.getTotalPages();

            model.addAttribute("total",total);
            model.addAttribute("productList",productList);
            model.addAttribute("nowPage",nowPage);
            model.addAttribute("startPage",startPage);
            model.addAttribute("endPage",endPage);

            return "product/productList6";
        }

        return null;
    }
```
</details>
<details>
<summary>상품 상세페이지</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
@GetMapping("/productDetail/{id}")
    public String detail(@PathVariable("id") Long productId, Model model) {

        ProductDto product = productService.findByProduct(productId);

        if (product != null) {
            model.addAttribute("product", product);
            return "admin/adminProductDetail";
        } else {
            return "redirect:/admin/productInsert";
        }
    }
```
</details>