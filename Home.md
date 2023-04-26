![크기변환 logo4](https://user-images.githubusercontent.com/116870666/234500415-310bb686-f328-4bca-8822-abcbe9a74b57.png)
***
# 📌 Product
## ✔️ 상품 
- 상품 등록 시 기본키로 “productId” 를 사용하였고 상품 추가 시 값이 1씩 자동 증가한다.<br>
- 상품명은 null 이 될 수 없고 중복이 불가능 하기 때문에 not null, unique 설정<br>
- 일 대 다 관계로 위시리스트, 주문목록, 댓글, 이미지 구현<br>
- 상품을 가등록 상태이거나 이미지가 없는 상품을 위해서 0일 때 이미지가 없고 1일 때 이미지가 있음<br>
- 카테고리 : it(아이티) / enter(예체능) / design(디자인) / office(사무) / marketing(마케팅) / invest(재테크)<br>
     각각의 카테고리별로 정렬해서 고객 입장에서의 편의성을 살림<br>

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