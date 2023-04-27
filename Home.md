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
🔔 insertGet
```java
//상품 등록시 url
    @GetMapping("/productInsert")
    public String insertGet(Model model) {

        model.addAttribute("productDto", new ProductDto());
        return "admin/adminProductInsert";
}
```
🔔 insertPost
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
<summary>상품 상세페이지(관리자용)</summary>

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

## 🖥️ View
⚠️ 고객 권한 접근 시(상품 목록)
<details>
<summary>productList.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="UTF-8">
    <title>productList</title>
    <link rel="stylesheet" th:href="@{/css/product/productList.css}">
</head>

<body>
<div th:replace="~{fragments/common/header :: headerFragment}"></div>
</div>
<div class="container">
    <div class="productList">
            <div class="left-menu">
                <h2>IT</h2>
                <ul>
                    <img src="/img/product/it/ListIcon01.png" width="200px" height="100px" alt="img">

                    <h3>UX 기획</h3>
                    <li><a href="#">웹·모바일앱 기획</a></li>
                    <li><a href="#">프로그램·기타 기획</a></li>

                    <h3>웹</h3>
                    <li><a href="#">홈페이지</a></li>
                    <li><a href="#">프론트앤드·퍼블리싱</a></li>

                    <h3>커머스</h3>
                    <li><a href="#">쇼핑몰</a></li>
                    <li><a href="#">쇼핑몰 수정·유지보수</a></li>

                    <h3>모바일</h3>
                    <li><a href="#">앱</a></li>
                    <li><a href="#">앱 수정·유지보수</a></li>
                </ul>
            </div>
        <div class="productList-con">
            <div class="top-menu">
                <h1 class="title">IT</h1>
                <div class="search-menu">
                    <ul>
                        <li>가격순</li>
                        <li>시간순</li>
                        <li>조회순</li>
                        <li class="search">
                            <form th:action="@{/product/productList/search}" method="get">
                                <input type="hidden" name="It" id="It" value="It" readonly>
                                <input type="text" name="search" id="search">
                                <input type="submit" value="검색">
                            </form>
                        </li>
                    </ul>
                </div>
            </div>
            <div class="shop-menu">
                <div class="shop-menu-con">
                    <ul>
                        <th:block th:each="product: ${productList}">
                            <li>
                                <div class="top-con" th:if="${product.attachImg==1}">
                                    <!-- 그림 클릭시 상세페이지로 연결 -->
                                    <!-- <img th:src="@{|/upload/${product.imgNewName}|}" alt=""> -->
                                    <a th:href="@{|/product/detail/${product.productId}|}">
                                        <img th:src="@{|/upload/${product.imgNewName}|}" alt="">
                                    </a>
                                </div>
                                <div class="top-con" th:if="${product.attachImg==0}">
                                    <a th:href="@{|/product/detail/${product.productId}|}">
                                        <img src="https://via.placeholder.com/200x200" alt="">
                                    </a>
                                </div>
                                <div class="bottom-con">
                                    <ul>
                                        <!-- <li>
                                            <span>번호 :</span>
                                            <span th:text="${product.productId}"></span>
                                        </li> -->
                                        <!-- <li>
                                            <span>카테고리 :</span>
                                            <span th:text="${product.productType}"></span>
                                        </li> -->
                                        <li class="name">
<!--                                             <span>상품명 :</span>-->
                                            <span th:text="${product.productName}"></span>
                                        </li>
                                        <!-- <li class="desc">
                                            <span></span>
                                            <span th:text="${product.productDesc}"></span>
                                        </li> -->
                                        <li class="price">
                                            <span>₩</span>
                                            <span th:text="${product.productPrice}"></span>
                                            <span>원</span>
                                        </li>
                                        <!-- <li>
                                            <span>상품등록시간 :</span>
                                            <span
                                                th:text="${#temporals.format(product.productCreate, 'yyyy년MM월dd일 HH시mm분ss초')}"></span>
                                        </li> -->
                                        <li class="review">
                                            <span>리뷰 수</span>
                                            <span th:text="${product.reviewCount}"></span>
                                        </li>
                                        <li class="detail">
                                            <a th:href="@{|/product/detail/${product.productId}|}">상세보기</a>
                                        </li>

                                    </ul>
                                </div>
                            </li>
                        </th:block>
                    </ul>
                </div>
                <div class="page">
                    <ul>
                        <li>
                            <a th:href="${productList.first} ? '#' : @{/product/productList?productType=it&(page=${productList.number-1})}">이전</a>

                            <th:block th:each="page: ${#numbers.sequence(startPage, endPage)}">
                                <span th:if="${page == nowPage}" th:text="${page}" th:classappend="class1"></span>
                                <span th:unless="${page == nowPage}">
                                                        <a th:href="@{/product/productList?productType=it&(page=${page-1})}"
                                                           th:text="${page}"></a>
                                                    </span>
                            </th:block>

                            <a th:href="${productList.last} ? '#' : @{/product/productList?productType=it&(page=${productList.number+1})}">다음</a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>

    </div>
    <div th:replace="~{fragments/common/footer :: footerFragment}"></div>
</body>

</html>
```
</details>
<details>
<summary>productList.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/reset.css);
@import url(../common/header.css);
@import url(../common/footer.css);
/*ProductList(It)*/
.header{
  position: static; /*포지션 기본*/
}

.container{
  width: 100%;
  /* background-color: #cccccc; */
}

.container .productList{
  width: 100%;
  display: flex;
  justify-content: center;
}

.container .productList .productList-con{
  flex: 0 1 1600px;
}

/* 옆 메뉴바 */
.container .productList .left-menu{
  width: 250px;
  border: 0px solid #ff0000;
  padding: 30px;
}

.container .productList .left-menu h2{
  font-size: 22px;
  font-weight: 500;
  text-align: center;
  border-bottom: 2px solid #2196f3;
  padding-bottom: 16px;
}

.container .productList .left-menu ul{
  padding: 20px;
  text-align: left;
}

.container .productList .left-menu ul img{
  object-fit: contain;
}

.container .productList .left-menu ul h3{
  padding: 10px;
}

.container .productList .left-menu ul li{
  
}

/* 옆 메뉴바 끝*/

.container .productList .productList-con .top-menu{
  padding: 20px;
  box-sizing: border-box;
}

.container .productList .productList-con .top-menu h1.title{
  background-color: #2196f3;
  color: #ffffff;
  text-align: center;
  padding: 10px;
}

.container .productList .productList-con .top-menu .search-menu{
  display: flex;
  justify-content: flex-end;
}

/* 가격순, 시간순, 조회순, 검색바 */
.container .productList .productList-con .top-menu .search-menu ul{
  flex: 0 1 auto;
  display: flex;
  justify-content: space-evenly;
  background-color: #263bfa;
  color: #ffffff;
  gap: 10px;
  padding: 10px;
  box-sizing: border-box;
}

.container .productList .productList-con .shop-menu{
  width: 100%;
  border: 0px solid;
  box-sizing: border-box;
}

/*밑에 상품등록 버튼(나중에 다른 곳으로 이동?)*/
.container .productList .productList-con .shop-menu ul li.insert{
  text-align: end;
  padding: 10px;
  width: fit-content;
}

.container .productList .productList-con .shop-menu ul{
  /* display: flex; */
  justify-content: flex-end;
}

.container .productList .productList-con .shop-menu ul li{
  flex: 0 1 auto;
  /* display: flex; */
  justify-content: space-evenly;
  text-align: center;
  background-color: rgb(255, 255, 255);
  color: #000000;
  gap: 10px;
  /* padding: 8px; */
  box-sizing: border-box;
}

/*상품 이름*/
.container .productList .productList-con .shop-menu ul li.name{
  font-size: 18px;
  font-weight: bold;
  padding: 10px;
  text-align: left;
}

/*상품 가격*/
.container .productList .productList-con .shop-menu ul li.price{
  padding: 10px;
  text-align: right;

  font-size: 21px;
  font-weight: bold;
}

/*상품 리뷰*/
.container .productList .productList-con .shop-menu ul li.review{
  text-align: right;
  font-weight: normal;
}

/*상품 상세*/
.container .productList .productList-con .shop-menu ul li.detail{
  text-align: right;
  font-weight: normal;
}

.container .productList .productList-con .shop-menu ul li a{
  color: #000000;
  text-align: center;
}

.container .productList .productList-con .shop-menu .shop-menu-con{
  width: 100%;
  border: 0px solid #00ff00;
  box-sizing: border-box;
  padding: 20px;
}

/*이미지 부모*/
.container .productList .productList-con .shop-menu .shop-menu-con .top-con{
  width: 100%;
  border: 0px solid #00ff00;
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  align-items: center;
}

/*이미지*/
.container .productList .productList-con .shop-menu .shop-menu-con img{
  border: 0px solid #ff0000;
  width: 200px;
  height: 200px;
}

/*Grid 4열*/
.container .productList .productList-con .shop-menu .shop-menu-con > ul{
  width: 100%;
  border: 0px solid #ffff00;
  box-sizing: border-box;
  color: #ffffff;

  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr; /*4열*/
  /* grid-template-columns: repeat(4, 1fr)); */
  grid-template-rows: 400px 400px;
  /* grid-template-rows: minmax(0,400px); 행 */
  grid-auto-rows: minmax(0, 400px);
  gap: 40px;
}

.container .productList .productList-con .shop-menu .shop-menu-con > ul > li{
  box-shadow: 1px 2px 5px #4d4d4d;
  padding: 5px;
  box-sizing: border-box;
  
}

.container .productList .productList-con .shop-menu .shop-menu-con > ul >li .top-con img{
   width: 100%;
   display: block;
   
}

.container .productList .productList-con .shop-menu .page ul li{
  background-color: #2196f3;
  color: #ffffff;
  text-align: center;
  padding: 10px;
}

.container .productList .productList-con .shop-menu .page ul li a{
  color: #ffffff;
}
```
</details>
<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_141836_1](https://user-images.githubusercontent.com/116870666/234520535-2a3816e5-6214-47e8-ae87-c72f7bee6338.jpg)
</details>

⚠️ 고객 권한 접근 시(상품 상세 목록)
  
<details>
<summary>productDetail.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org" xmlns:sec="http://www.thymeleaf.org/extras/spring-security5">

<head>
    <meta charset="UTF-8">
    <title>Detail</title>
    <link rel="stylesheet" th:href="@{/css/product/productDetail.css}">
</head>

<body>
<div th:replace="~{fragments/common/header :: headerFragment}"></div>
<div class="container">
    <div class="productDetail">
        <div class="productDetail-con">
            <div class="productDetail-form">
                <div class="left-menu1" th:if="${product.attachImg==1}">
                    <img th:src="@{|/upload/${product.imgNewName}|}" alt="">
                </div>
                <div class="left-menu2" th:if="${product.attachImg==0}">
                    <img src="https://via.placeholder.com/500" alt="">
                </div>
                <div class="right-menu">
                    <ul>
                        <li class="title">
                            <!-- <span>상품명</span> -->
                            <span th:text="${product.productName}"></span>
                        </li>
                        <li class="price">
                            <!-- <span>상품가격</span> -->
                            <span th:text="${product.productPrice}"></span>
                            <span>WON</span>
                        </li>
                        <!-- <li>
                            <span>등록일</span>
                            <span th:text="*{#temporals.format(product.productCreate, 'yyyy년 MM월 dd일')}"></span>
                        </li> -->
                        <li>
                            <span>리뷰 수</span>
                            <span th:text="${product.reviewCount}"></span>
                        </li>
                        <li class="btn1">
                            <!-- <a th:href="@{|/product/update/${product.productId}|}">Update</a> -->
                            <!-- <a href="@{|/product/delete/${product.id}|}">Delete</a>-->
                            <a th:href="@{|/wish/putCart/${product.productId}|}">장바구니</a>
                            <a th:href="@{|/wish/orderList/${product.productId}|}">구매하기</a>
        <!--                            <a href="/product/productList">List</a>-->
                        </li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="Desc">
            <ul>
                <!-- <span>상품설명</span> -->
                <li class="DescSub">
                    <span th:text="${product.productDesc}"></span>
                </li>
                <!-- <li>
                    <img src="https://via.placeholder.com/600x1600" alt="상품설명">
                </li> -->
                <li class="btn2">
                    <a th:href="@{|/wish/orderList/${product.productId}|}">구매하기</a>
                </li>
            </ul>
        </div>
    </div>
    <div class="review">
        <div class="review-con">
            <h2>리뷰</h2>
            <div class="review-list">
                <table>
                    <tr>
                        <th>번호</th>
                        <th>작성자번호</th>
                        <th>내용</th>
                        <th>작성시간</th>
                    </tr>
                    <tr th:each="review: ${reviewDtoList}">
                        <td th:text="${review.reviewId}"></td>
                        <td th:text="${review.userId}"></td>
                        <td th:text="${review.reviewContent}"></td>
                        <td th:text="${#temporals.format(review.reviewDate, 'yyyy-MM-dd HH:mm:ss')}"></td>
                    </tr>
                </table>
            </div>

                <div class="review-write">
                    <form th:action="@{/review/reviewWrite}" method="POST">

                        <input type="hidden" readonly name="productId" th:value="${product.productId}">
                        <ul>
<!--                            <li class="class2">-->
<!--                                <input style="line-height:20px;padding:10px; box-sizing: border-box;" name="userId"-->
<!--                                       id="userId" placeholder="본인의 회원번호를 입력하시오 본인 회원상세정보 확인">-->
<!--                            </li>-->
                            <li>
                                <textarea style="line-height:20px;padding:10px; box-sizing: border-box;"
                                          name="reviewContent" id="reviewContent" cols="30" rows="1"
                                          placeholder="내용을 입력해주세요."></textarea>
                            </li>
                            <li>
                                <input type="submit" value="리뷰작성">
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
<summary>productDetail.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/reset.css);
@import url(../common/header.css);
@import url(../common/footer.css);
/*memberDetail*/
.header{
  position: static; /*포지션 기본*/
}

.container{
  width: 100%;
}

.container .productDetail{
  width: 100%;
}

.container .productDetail .productDetail-con{
  width: 100%;
  padding: 36px 0;
  box-sizing: border-box;
  height: auto;

  display: flex;
  justify-content: center;
  align-items: center;
}

.container .productDetail .productDetail-con .productDetail-form{
  flex: 0 1 1000px;
  max-height: 500px;
  /* border: 1px solid #00000034; */
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 10px;
  /*x(가로) y(세로) 퍼짐 색상*/
  /* box-shadow: 1px 10px 10pX #000000; */
}



/*왼쪽 메뉴바***************************************************************/
.container .productDetail .productDetail-con .productDetail-form .left-menu1{
  flex: 1;
  border: 0px solid #ff0000;
  width: 600px;
}

/*이미지 크기 설정*/
.container .productDetail .productDetail-con .productDetail-form .left-menu1 img{
  max-width: 100%;
  width: 500px !important;
  height: 500px !important;
  object-fit: cover;
  display: block;
}
.container .productDetail .productDetail-con .productDetail-form .left-menu2 img{
  display: block;
}

/*오른쪽 메뉴바*************************************************************/
.container .productDetail .productDetail-con .productDetail-form .right-menu{
  flex: 0.5;
  border: 0px solid #ffff00;
  width: 300px;
  
  margin-left: 60px;
  
}


.container .productDetail .productDetail-con .productDetail-form .right-menu ul{
  width: 300px;
  display: inline-flex;
  flex-direction: column;
  gap: 10px;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li{
  box-sizing: border-box;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li.title{
  margin: 0 0 50px 0;
  font-weight: 600;
  padding: 40px 0 0;
  font-size: 20px;
  border-top: 2px solid #222;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li.desc{
  margin: 0 0 50px 0;
  line-height: 25px;
  font-size: 14px;
  max-width: 550px;
  word-break: keep-all;
  white-space: normal;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li.price{
  font-size: 20px;
  font-weight: bold;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li.btn1{
  display: flex;
  justify-content: space-between;
  gap: 5px;
}

.container .productDetail .productDetail-con .productDetail-form .right-menu ul li.btn1 a{
  background-color: #2196f3;
  color: #ffffff;
  flex: 1;
  text-align: center;
  line-height: 30px;
  padding: 5px;
  box-sizing: border-box;
}

/*밑 상품 설명 시작*/
.container .productDetail .Desc{
  width: 100%;
  float: left;
  padding: 72px 0;
  box-sizing: border-box;

  white-space: normal;
  display: flex;
  justify-content: center;
  align-items: center;
}


.container .productDetail .Desc ul li.DescSub{
  border-top: 2px solid #222;
  display:inline-block;
  word-break: keep-all;
  flex: 1;
  width: 100%;
}

/* 나중에 시간이 된다면 판매자 정보 넣을 자리 */
.container .productDetail .Desc ul li.DescSub2{
  border-top: 0px solid #222;
  display:inline-block;
  word-break: keep-all;
  flex: 0.5;
  width: 400px;
}

.container .productDetail .Desc ul li{
  flex: 0 1 600px;
  height: auto;
  display: flex;
  justify-content: left;
  align-items: center;

  padding: 20px;
  border: 1px #000000;
}

.container .productDetail .Desc ul li.btn2 a{
  background-color: #2196f3;
  color: #ffffff;
  width: 600px;
  text-align: center;
  line-height: 30px;
  padding: 5px;
  box-sizing: border-box;
}

/* 리뷰 */
.container .review{
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.container .review .review-con{
  width: 600px;
  box-sizing: border-box;
  /* header, footer 제외한 높이가 .container 높이로 설정*/
  height: calc(100vh-193px);

  display: inline-block;
  justify-content: left;
  align-items: center;
}

.container .review .blank{
  border-top: 0px solid #222;
  display:inline-block;
  word-break: keep-all;
  /* flex: 0.5; */
  width: 340px;
}

.container .review .review-con h2{
  text-align: left;
  padding: 30px 20px;
  box-sizing: border-box;
  background-color: #2196f3;
  color: #ffffff;
}

.review-con ul {
padding: 20px;
display: block;
justify-content: center;
align-items: center;
}

/*본인의 회원 번호를 입력하시오....*/
.review-con ul li.class2 {
  display: flex;
  justify-content: space-between;
  gap: 5px;
  /*수정한 부분 */
  width: 560px;
}

.review-con input {
  flex: 1;
}

.review-con ul li textarea {
  width: 560px;
  height: 300px;
}

.review-con input[type=submit] {
  background-color: #2196f3;
  color: #ffffff;
  border: 0;
  padding: 10px 20px;
  box-sizing: border-box;
  cursor: pointer;
  transition: all 0.3s;
}

.review-list{
  padding: 10px 0;
  box-sizing: border-box;
}

.review-list table{
  width: 100%;
  border: 1px solid #000000;
  border-collapse: collapse;
}

.review-list table th, td{
  border: 1px solid #000000;
  padding: 10px;
}

.review-con ul li textarea {
  width: 560px;
  height: 300px;
}

.review-con input[type=submit] {
  background-color: #2196f3;
  color: #ffffff;
  border: 0;
  padding: 10px 20px;
  box-sizing: border-box;
  cursor: pointer;
  transition: all 0.3s;
}

.review-list{
  padding: 10px 0;
  box-sizing: border-box;
}

.review-list table{
  width: 100%;
  border: 1px solid #000000;
  border-collapse: collapse;
}

.review-list table th, td{
  border: 1px solid #000000;
  padding: 10px;
}
```
</details>
<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_141836_7](https://user-images.githubusercontent.com/116870666/234521359-de0904b3-21a1-455c-b2c0-9b952a5cebfd.jpg)
</details>

⚠️ 관리자 권한 접근 시 (상품전체목록)

<details>
<summary>adminProductList.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>prodcutList</title>
    <link rel="stylesheet" th:href="@{/css/admin/adminProductList.css}">
</head>
<body>
<div class="container">
    <!-- 레프트메뉴 -->
    <div th:replace="~{fragments/common/adminLeftCon :: adminLeftConFragment}"></div>
    <div class="right-con">
        <!-- 어드민 헤더 -->
        <div th:replace="~{fragments/common/adminHeader :: adminHeaderFragment}"></div>
        <div class="bottom-header">
            <h1>상품관리</h1>
        </div>
        <!-- 어드민 컨테이너 -->
        <div class="con">
            <!-- 회원목록 -->
            <div class="productList">
                <table>
                    <tr>
                        <th>상품이미지</th>
                        <th>id</th>
                        <th>productType</th>
                        <th>productName</th>
                        <th>productDesc</th>
                        <th>productCreate</th>
                        <th>productPrice</th>
                        <th>reviewCount</th>
                        <th>상품상세</th>
                    </tr>
                    <th:block th:each="product : ${productList}">
                        <tr>
                            <td>
                                <a th:href="@{|/admin/productDetail/${product.productId}|}">
                                <span th:if="${product.attachImg==1}">
                                    <img name="imgNewName" th:src="@{|/upload/${product.imgNewName}|}" alt="">
                                </span>
                                    <span th:if="${product.attachImg==0}">
                                    <img src="https://via.placeholder.com/200x200" alt="">
                                </span>
                                </a>
                            </td>
                            <td th:text="${product.productId}"></td>
                            <td th:text="${product.productType}"></td>
                            <td><a th:href="@{|/admin/productDetail/${product.productId}|}" th:text="${product.productName}"></a></td>
                            <td th:text="${product.productDesc}"></td>
                            <td th:text="${#temporals.format(product.productCreate, 'yyyy-MM-dd HH:mm:ss')}"></td>
                            <td th:text="${product.productPrice}"></td>
                            <td th:text="${product.reviewCount}"></td>
                            <td><a th:href="@{|/admin/productDetail/${product.productId}|}">상세</a></td>
                        </tr>
                    </th:block>
                </table>
                <div class="nav">
                    <!-- 페이징 -->
                    <div class="page">
                        <div class="paging">
                            <a th:href="${productList.first} ? '#' : @{/admin/productList(page=${productList.number-1})}">이전</a>
                            <th:block th:each="page : ${#numbers.sequence(startPage,endPage)}">
                                <span th:if="${page == nowPage}" th:text="${page}" style="background-color: yellow;"></span>
                                <span th:unless="${page == nowPage}">
                                    <a th:href="@{/admin/productList(page=${page-1})}" th:text="${page}"></a>
                                </span>
                            </th:block>
                            <a th:href="${productList.last} ? '#' : @{/admin/productList(page=${productList.number+1})}">다음</a>
                        </div>
                        <div class="add">
                            <a th:href="@{/admin/productInsert}">상품추가</a>
                        </div>
                    </div>
                    <!-- 회원검색 -->
                    <div class="search">
                        <form th:action="@{/admin/productSearch}" method="get">
                            <select name="type" id="type">
                                <option value="" selected>::검색기준::</option>
                                <option value="productId">id</option>
                                <option value="productName">상품명</option>
                                <option value="productType">카테고리</option>
                            </select>
                            <input type="text" name="search" id="search">
                            <input type="submit" value="search">
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```
</details>

<details>
<summary>adminProductList.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/adminHeader.css);
@import url(../common/adminLeftCon.css);
@import url(../common/reset.css);

/* admin */

.container{
  width: 100vw;
  height: 100vh;
  display: flex;
  justify-content: space-between;
}

/* right-con */

.container .right-con{
  width: calc(100vw - 250px);
  height: 100%;
}

.container .right-con .top-header{
  display: flex;
  justify-content: flex-end;
  padding: 5px 30px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
}

.container .right-con .top-header .gnb > ul{
  display: flex;
  justify-content: space-between;
  gap: 8px;
}

.container .right-con .top-header .gnb > ul > li a img{
  width: 16px;
  height: 16px;
  font-weight: bold;
}

.container .right-con .bottom-header{
  width: 100%;
  height: 100px;
  border-bottom: 1px solid navy;
  box-sizing: border-box;
  display: flex;
  align-items: center;
}

.container .right-con .bottom-header h1{
  line-height: 100%;
  padding-left: 30px;
  box-sizing: border-box;
}

/* 어드민 컨테이너 */

.container .right-con .con{
  height: calc(100vh - 150px);
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.container .right-con .con span img {
  width: 100px;
  height: 100px;
  display: inline-block;
}

.container .right-con .con .productList{
  width: 95%;
  height: auto;
  padding: 10px;
  box-sizing: border-box;
  border: 1px ;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.container .right-con .con .productList table{
  width: 100%;
  border-top: navy 2px solid;
}


.container .right-con .con .productList table tbody{
  width: 100%;
  height: 100%;
  
}


.container .right-con .con .productList table tbody tr{
  padding: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid #8080806b;
}

.container .right-con .con .productList table tbody tr:nth-child(1){
  border: none;
  font-weight: bold;
}

.container .right-con .con .productList table tbody tr th{
  width: 150px;
  text-align: center;
}

.container .right-con .con .productList table tbody tr td{
  width: 150px;
  text-align: center;
}

.nav{
  width: 100%;
  border-bottom: 2px solid navy;
  display: flex;
  justify-content: space-between;
  padding: 10px
}

.nav .page{
  width: auto;
  display: flex;
  justify-content: space-between;
  gap: 20px;
}
```
</details>

<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_150419_1](https://user-images.githubusercontent.com/116870666/234730451-9cd13b21-6b62-4ee4-ae3b-8c3d10bfefda.jpg)
</details>

⚠️ 관리자 권한 접근 시 (상품상세)

<details>
<summary>접기/펼치기</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>memberDetail</title>
    <link rel="stylesheet" th:href="@{/css/admin/adminProductDetail.css}">
</head>
<body>
    <div class="container">
        <!-- 레프트메뉴 -->
        <div th:replace="~{fragments/common/adminLeftCon :: adminLeftConFragment}"></div>
        <div class="right-con">
            <!-- 어드민 헤더 -->
            <div th:replace="~{fragments/common/adminHeader :: adminHeaderFragment}"></div>
            <div class="bottom-header">
                <h1>상품상세</h1>
            </div>
            <!-- 어드민 컨테이너 -->
            <div class="con">
                <!-- 회원상세 -->
                <div class="productDetail">
                  <!-- 회원정보 -->
                  <div class="img">
                    <span th:if="${product.attachImg==1}">
                      <img name="imgNewName" th:src="@{|/upload/${product.imgNewName}|}" style="width: 400px; height: 400px;" alt="">
                    </span>
                    <span th:if="${product.attachImg==0}">
                      <img src="https://via.placeholder.com/400" alt="">
                    </span>
                  </div>
                    <ul>
                      <li>
                        <label th:for="productId">상품번호</label>
                        <span th:text="${product.productId}"></span>
                      </li>
                      <li>
                        <label th:for="productCreate">상품등록일</label>
                        <span th:text="${#temporals.format(product.productCreate, 'yyyy-MM-dd HH:mm:ss')}"></span>
                      </li>
                      <li>
                        <label th:for="productPrice">상품가격</label>
                        <span th:text="${product.productPrice}"></span>
                      </li>
                      <li>
                        <label th:for="productName">상품명</label>
                        <span th:text="${product.productName}"></span>
                      </li>
                      <li>
                        <label th:for="productDesc">상품내용</label>
                        <span th:text="${product.productDesc}"></span>
                      </li>
                      <li>
                        <label th:for="reviewCount">리뷰 수</label>
                        <span th:text="${product.reviewCount}"></span>
                      </li>
                      <li>
                        <a th:href="@{/admin/productList}">상품목록</a>
                        <a th:href="@{|/admin/productUpdate/${product.productId}|}">상품수정</a>
                        <a th:href="@{|/admin/productDelete/${product.productId}|}">상품삭제</a>
                      </li>
                    </ul>
                </div>
            </div>
        </div>
</body>
</html>
```
</details>

<details>
<summary>접기/펼치기</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/adminHeader.css);
@import url(../common/adminLeftCon.css);
@import url(../common/reset.css);

/* admin */

.container{
  width: 100vw;
  height: 100vh;
  display: flex;
  justify-content: space-between;
}

/* right-con */

.container .right-con{
  width: calc(100vw - 250px);
  height: 100%;
}

/* 
.container .right-con .top-header{
  width: 100%;
  height: 50px;
  border: 1px solid red;
  box-sizing: border-box;
}

.container .right-con .top-header{
  display: flex;
  justify-content: flex-end;
  padding: 5px 30px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
} */

.container .right-con .top-header .gnb > ul{
  display: flex;
  justify-content: space-between;
  gap: 8px;
}

.container .right-con .top-header .gnb > ul > li a img{
  width: 16px;
  height: 16px;
  font-weight: bold;
}

.container .right-con .bottom-header{
  width: 100%;
  height: 100px;
  box-sizing: border-box;
  border-bottom: 1px solid navy;
  display: flex;
  align-items: center;
}

.container .right-con .bottom-header h1{
  line-height: 100%;
  padding-left: 30px;
  box-sizing: border-box;
}

/* 어드민 컨테이너 */

.container .right-con .con{
  height: calc(100vh - 150px);
  display: flex;
  justify-content: center;
  align-items: center;
}

.container .right-con .con .productDetail{
  border: 1px solid navy;
  padding: 10px;
  box-sizing: border-box;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.container .right-con .con .productDetail .img{
  padding: 10px;
  box-sizing: border-box;
}

/* .container .right-con .con .memberDetail > ul{
} */

.container .right-con .con .productDetail > ul > li{
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 10px;
}

.container .right-con .con .productDetail > ul > li:nth-child(7){
  padding-top: 20px;
}

.container .right-con .con .productDetail > ul > li label{
  background-color: navy;
  color: white;
  padding: 5px 10px;
}

.container .right-con .con .productDetail > ul > li span{
  border: 1px solid navy;
  flex: 8;
  padding: 5px 10px;
}

.container .right-con .con .productDetail > ul > li a{
  border: 1px solid navy;
  padding: 5px 10px;
}
```
</details>

<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_151437_1](https://user-images.githubusercontent.com/116870666/234730409-3e3ad3d9-0a66-4f72-9fb0-69817af17a33.jpg)
</details>

***
## ✔️ 상품 수정
- 상품 수정 시 처음 수정페이지를 구성할 때 상품 쪽 Controller에 있었는데 <br>
상품 수정은 권한이 있는 사람만 가능하기 때문에 AdminController로 변경

## 💻 code
<details>
<summary>ProductEntity</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품수정(이미지 없을 때)
    public static ProductEntity toProductUpdateEntity(ProductDto productDto){
        ProductEntity productEntity=new ProductEntity();

        // id 정보 필요 O
        productEntity.setProductId(productDto.getProductId());
        productEntity.setProductType(productDto.getProductType());
        productEntity.setProductName(productDto.getProductName());
        productEntity.setProductDesc(productDto.getProductDesc());
        productEntity.setProductPrice(productDto.getProductPrice());
        productEntity.setReviewCount(productDto.getReviewCount());
        productEntity.setAttachImg(0);

        return productEntity;
    }

// 상품수정(이미지 있을 때)
		public static ProductEntity toProductUpdateEntity2(ProductDto productDto){
        ProductEntity productEntity=new ProductEntity();

        // id 정보 필요 O
        productEntity.setProductId(productDto.getProductId());
        productEntity.setProductType(productDto.getProductType());
        productEntity.setProductName(productDto.getProductName());
        productEntity.setProductDesc(productDto.getProductDesc());
        productEntity.setProductPrice(productDto.getProductPrice());
        productEntity.setReviewCount(productDto.getReviewCount());
        productEntity.setAttachImg(1);

        return productEntity;
		}
```
</details>

<details>
<summary>ProductService</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
// 상품 수정 시
    @Transactional
    public void productUpdateDo(ProductDto productDto) {
        if (productDto.getImgNewName().isEmpty()) {
            ProductEntity productEntity = ProductEntity.toProductUpdateEntity(productDto);
            productRepository.save(productEntity);
        }else {
            ProductEntity productEntity = ProductEntity.toProductUpdateEntity2(productDto);
            productRepository.save(productEntity);
        }

    }
```
</details>


<details>
<summary>ProductController →AdminController</summary>

🔔 updateGet
<!-- summary 아래 한칸 공백 두어야함 -->
```java
//상품 수정
    @GetMapping("/productUpdate/{id}")
    public String productUpdate(@PathVariable("id") Long productId, Model model) {

        ProductDto product = productService.findByProduct(productId);
        model.addAttribute("product", product);
        return "admin/adminProductUpdate.html";

    }
```

🔔 updatePost
<!-- summary 아래 한칸 공백 두어야함 -->
```java
@PostMapping("/productUpdate")
    public String productUpdateDo(@RequestParam(value = "imgNewName") String imgNewName, @ModelAttribute ProductDto productDto) {
        productService.productUpdateDo(productDto);

        return "redirect:/admin/productList";

    }
```
</details>

## 🖥️ View

⚠️ 관리자 권한 접근 시 (상품 상세)
<details>
<summary>adminProductDetail.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>memberDetail</title>
    <link rel="stylesheet" th:href="@{/css/admin/adminProductDetail.css}">
</head>
<body>
    <div class="container">
        <!-- 레프트메뉴 -->
        <div th:replace="~{fragments/common/adminLeftCon :: adminLeftConFragment}"></div>
        <div class="right-con">
            <!-- 어드민 헤더 -->
            <div th:replace="~{fragments/common/adminHeader :: adminHeaderFragment}"></div>
            <div class="bottom-header">
                <h1>상품상세</h1>
            </div>
            <!-- 어드민 컨테이너 -->
            <div class="con">
                <!-- 회원상세 -->
                <div class="productDetail">
                  <!-- 회원정보 -->
                  <div class="img">
                    <span th:if="${product.attachImg==1}">
                      <img name="imgNewName" th:src="@{|/upload/${product.imgNewName}|}" style="width: 400px; height: 400px;" alt="">
                    </span>
                    <span th:if="${product.attachImg==0}">
                      <img src="https://via.placeholder.com/400" alt="">
                    </span>
                  </div>
                    <ul>
                      <li>
                        <label th:for="productId">상품번호</label>
                        <span th:text="${product.productId}"></span>
                      </li>
                      <li>
                        <label th:for="productCreate">상품등록일</label>
                        <span th:text="${#temporals.format(product.productCreate, 'yyyy-MM-dd HH:mm:ss')}"></span>
                      </li>
                      <li>
                        <label th:for="productPrice">상품가격</label>
                        <span th:text="${product.productPrice}"></span>
                      </li>
                      <li>
                        <label th:for="productName">상품명</label>
                        <span th:text="${product.productName}"></span>
                      </li>
                      <li>
                        <label th:for="productDesc">상품내용</label>
                        <span th:text="${product.productDesc}"></span>
                      </li>
                      <li>
                        <label th:for="reviewCount">리뷰 수</label>
                        <span th:text="${product.reviewCount}"></span>
                      </li>
                      <li>
                        <a th:href="@{/admin/productList}">상품목록</a>
                        <a th:href="@{|/admin/productUpdate/${product.productId}|}">상품수정</a>
                        <a th:href="@{|/admin/productDelete/${product.productId}|}">상품삭제</a>
                      </li>
                    </ul>
                </div>
            </div>
        </div>
</body>
</html>
```
</details>

<details>
<summary>adminProductDetail.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/adminHeader.css);
@import url(../common/adminLeftCon.css);
@import url(../common/reset.css);

/* admin */

.container{
  width: 100vw;
  height: 100vh;
  display: flex;
  justify-content: space-between;
}

/* right-con */

.container .right-con{
  width: calc(100vw - 250px);
  height: 100%;
}

/* 
.container .right-con .top-header{
  width: 100%;
  height: 50px;
  border: 1px solid red;
  box-sizing: border-box;
}

.container .right-con .top-header{
  display: flex;
  justify-content: flex-end;
  padding: 5px 30px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
} */

.container .right-con .top-header .gnb > ul{
  display: flex;
  justify-content: space-between;
  gap: 8px;
}

.container .right-con .top-header .gnb > ul > li a img{
  width: 16px;
  height: 16px;
  font-weight: bold;
}

.container .right-con .bottom-header{
  width: 100%;
  height: 100px;
  box-sizing: border-box;
  border-bottom: 1px solid navy;
  display: flex;
  align-items: center;
}

.container .right-con .bottom-header h1{
  line-height: 100%;
  padding-left: 30px;
  box-sizing: border-box;
}

/* 어드민 컨테이너 */

.container .right-con .con{
  height: calc(100vh - 150px);
  display: flex;
  justify-content: center;
  align-items: center;
}

.container .right-con .con .productDetail{
  border: 1px solid navy;
  padding: 10px;
  box-sizing: border-box;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.container .right-con .con .productDetail .img{
  padding: 10px;
  box-sizing: border-box;
}

/* .container .right-con .con .memberDetail > ul{
} */

.container .right-con .con .productDetail > ul > li{
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 10px;
}

.container .right-con .con .productDetail > ul > li:nth-child(7){
  padding-top: 20px;
}

.container .right-con .con .productDetail > ul > li label{
  background-color: navy;
  color: white;
  padding: 5px 10px;
}

.container .right-con .con .productDetail > ul > li span{
  border: 1px solid navy;
  flex: 8;
  padding: 5px 10px;
}

.container .right-con .con .productDetail > ul > li a{
  border: 1px solid navy;
  padding: 5px 10px;
}
```
</details>

<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_123220_1](https://user-images.githubusercontent.com/116870666/234731810-72a59c30-d9b8-4da7-a54e-eeca96ecd914.jpg)
</details>

⚠️ 관리자 권한 접근 시 (상품 수정)
<details>
<summary>adminProductUpdate.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>productUpdate</title>
    <link rel="stylesheet" th:href="@{/css/admin/adminProductUpdate.css}">
</head>
<body>
<div class="container">
    <!-- 레프트메뉴 -->
    <div th:replace="~{fragments/common/adminLeftCon :: adminLeftConFragment}"></div>
    <div class="right-con">
        <!-- 어드민 헤더 -->
        <div th:replace="~{fragments/common/adminHeader :: adminHeaderFragment}"></div>
        <div class="bottom-header">
            <h1>상품수정</h1>
        </div>
        <!-- 어드민 컨테이너 -->
        <div class="con">
            <!-- 상품수정페이지 -->
            <div class="productUpdate">
                <!-- 상품수정 -->
                <form th:action="@{/admin/productUpdate}" method="post" enctype="multipart/form-data">
                    <ul>
                        <li>
                            <label th:for="imgFile">상품이미지</label>
                            <input type="text" name="imgNewName" th:value="${product.imgNewName}" readonly>
                        </li>
                        <li>
                            <label th:for="productId">ID</label>
                            <input type="text" name="productId" id="productId" th:value="${product.productId}" readonly>
                        </li>
                        <li>
                            <input type="hidden" name="productType" th:value="${product.productType}">
                        </li>
                        <li>
                            <label th:for="productName">상품명</label>
                            <input type="text" name="productName" th:value="${product.productName}">
                        </li>
                        <li>
                            <label th:for="productPrice">가격</label>
                            <input type="text" name="productPrice" th:value="${product.productPrice}">
                        </li>
                        <li>
                            <label th:for="productDesc">상품설명</label>
                            <textarea name="productDesc" id="productDesc" th:text="${product.productDesc}" th:value="${product.productDesc}" cols="100" rows="30"></textarea>
                        </li>
                        <li>
                            <input type="submit" value="수정완료">
                            <a th:href="@{|/admin/productDetail/${product.productId}|}">취소</a>
                        </li>
                    </ul>
                </form>
            </div>
        </div>
    </div>
</body>
</html>
```
</details>

<details>
<summary>adminProductUpdate.css</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```css
@import url(../common/adminHeader.css);
@import url(../common/adminLeftCon.css);
@import url(../common/reset.css);
/*product insert*/

.container{
   width: 100vw;
   height: 100vh;
   display: flex;
   justify-content: space-between;
 }

 /* right-con */

 .container .right-con{
   width: calc(100vw - 250px);
   height: 100%;
 }


 .container .right-con .bottom-header{
  width: 100%;
  height: 100px;
  box-sizing: border-box;
  border-bottom: 1px solid navy;
  display: flex;
  align-items: center;
}

 .container .right-con .bottom-header h1{
   line-height: 100%;
   padding-left: 30px;
   box-sizing: border-box;
 }

 /* 어드민 컨테이너 */

 .container .right-con .con{
   height: calc(100vh - 150px);
   display: flex;
   justify-content: center;
   align-items: center;
   margin: 100px;

 }

 .container .right-con .con .productUpdate{
   border: 1px solid navy;
   height: 700px;
   padding: 10px;
   justify-content: center;
   align-items: center;
 }

 /* .container .right-con .con .productInsert > ul{
 } */

 .container .right-con .con .productUpdate > form > ul > li{
  /* display: flex;*/
   justify-content: space-between;
   gap: 10px;
   padding: 10px;
   display: inline-block;
 }

 .container .right-con .con .productUpdate > form > ul > li:nth-child(7){
   padding-top: 20px;
 }

 .container .right-con .con .productUpdate > form >  ul > li label{
   background-color: navy;
   color: white;
   flex: 2;
   padding: 5px 10px;
 }

 .container .right-con .con .productUpdate > form >  ul > li input{
   border: 1px solid navy;
   padding: 5px 10px;
 }
  .container .right-con .con .productUpdate > form >  ul > li span img{
    width: 100px;
    height: 100px;
    display: block;
  }
```
</details>

<details>
<summary>Image</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_123220_2](https://user-images.githubusercontent.com/116870666/234731852-bb59231e-4f5a-4325-beeb-0b70ff0e9470.jpg)

![20230417_123220_3](https://user-images.githubusercontent.com/116870666/234731921-4bf8d17b-e932-41da-b9dd-13ed1c4028ae.jpg)
</details>

## ✔️ 상품 목록

## 💻 code
<details>
<summary>ProductService</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
//상품 삭제 시
    @Transactional
    public void productDeleteDo(Long productId) {
        productRepository.deleteById(productId);
    }
```
</details>

<details>
<summary>ProductController →AdminController</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
//상품 삭제
    @GetMapping("/productDelete/{id}")
    public String productDelete(@PathVariable(value = "id") Long productId) {
        productService.productDeleteDo(productId);
        return "redirect:/admin/productList";
    }
```
</details>

## 🖥️ View
<details>
<summary>접기/펼치기</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
![20230417_153229_1](https://user-images.githubusercontent.com/116870666/234732317-6474ad78-f5c5-45ad-96e1-eb36f44197d0.jpg)
</details>