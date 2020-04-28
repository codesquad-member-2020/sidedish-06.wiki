# API Document



## 로그인 화면

- 로그인 링크

https://github.com/login/oauth/authorize/?client_id=4946b46078dcaa5adfa6&scope=user%20public_repo




## Get method 요청 URL

### URL 표시

- URL 출력:  /api/banchan-url

```json
{
    "sideUrl": "http://IP주소/side",
    "mainUrl": "http://IP주소/main",
    "soupUrl": "http://IP주소/soup"
}
```



### 밑반찬

- 밑반찬 Api: /api/menu/side

``` json
{
    "menuIndex": 0,
    "menuType": "밑반찬",
    "menuTypeTitle": "언제 먹어도 든든한 밑반찬",
    "data": [
        {
            "hash": "HBBCC",
            "image": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
            "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[마샐미디쉬] 유자소스 연근무침 250g",
            "description": "향긋한 유자향과 아삭한 연근",
            "originPrice": null,
            "salePrice": "6,500원",
            "badge": [{
                "badgeName":"론칭특가",
                "badgeHexa": "#9676F7"
                },
                {
                "badgeName":"이벤트특가",
                "badgeHexa": "#E48276"
            }],
            "hash": "HB9C1",
            "image": "http://public.codesquad.kr/jk/storeapp/data/043cf496f07899e7515f761e29d1ffa9.jpg",
            "alt": "[너의반찬] 미소된장 고추무침 200g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[너의반찬] 미소된장 고추무침 200g",
            "description": "고소한 양념 때문에 손이 자꾸 가요",
            "originPrice": null,
            "salePrice": "4,500원",
            "badge": []
        }
    ]
}
```



### 든든한 반찬

- 든든한 반찬 Api: /api/menu/main

```json
{
    "menuIndex": 1,
    "menuType": "밥과 함께",
    "menuTypeTitle": "언제 먹어도 든든한 반찬",
    "data": [
        {
            "hash": "HBDEF",
            "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
            "alt": "[미노리키친] 규동 250g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[미노리키친] 규동 250g",
            "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
            "originPrice": "6,500원",
            "salePrice": "7,000원",
            "badge": [{
                "badgeName":"론칭특가",
                "badgeHexa": "#9676F7"
                },
                {
                "badgeName":"이벤트특가",
                "badgeHexa": "#E48276"
            }]
        },
        {
            "hash": "HEDFB",
            "image": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
            "alt": "[빅마마의밥친구] 비빔오징어 150g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[빅마마의밥친구] 비빔오징어 150g",
            "description": "달콤한 신야초발효액이 포인트!",
            "originPrice": null,
            "salePrice": "5,000원"
        }
    ]
}
```



### 국. 반찬

- 국. 반찬 Api: /api/menu/soup

```json
{
    "menuIndex": 2,
    "menuType": "국.찌개",
    "menuTypeTitle": "김이 모락모락 국, 찌개",
    "data": [
        {
            "hash": "H72C3",
            "image": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
            "alt": "[수하동] 특곰탕 850g",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[수하동] 특곰탕 850g",
            "description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
            "originPrice": "15,000",
            "salePrice": "14,200원",
            "badge": [
                "이벤트특가"
            ]
        },
        {
            "hash": "HFFF9",
            "image": "http://public.codesquad.kr/jk/storeapp/data/2416b58044d49f0d3a24256f8e76163b.jpg",
            "alt": "[마더앤찬] 명란감자국  630ml",
            "delivery_type": [
                "새벽배송",
                "전국택배"
            ],
            "title": "[마더앤찬] 명란감자국 630ml",
            "description": "간간한 저염명란과 고소한 감자가 조화로운 국이에요",
            "originPrice": "7,000",
            "salePrice": "6,300원",
            "badge": [
                "론칭특가"
            ]
        }
    ]
}
```



### 상세페이지

- 상세페이지 출력: api/detail/해시값

``` json
{
    "hash": "HBDEF",
    "title": "[미노리키친] 규동 250g",
    "top_image": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
    "thumb_images": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/6ef14155afc5b47e8c9efd762f7a6096.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/8744504ff3bc315f901dca1f26fe63a1.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/e30bd6de9340fc05db3cd1d1329b2c56.jpg"
    ],
    "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
    "point": "52원",
    "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
    "originPrice": "7,000원",
    "salePrice": "6,500원",
    "detail_section": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/9c2c53b40a11b79c90549a058c2da4b7.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/70b0c77d3ef5cdd6269588685bbefe43.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/72f1049b047f65f42a267d5bbd1e6204.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/768afd17faa8bf3461b8160ba0aa26bf.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/95816f09d3294641f2e0feacaa739991.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/2450219a4686d9d6d579fc04020929b4.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4971475295545ec336c9479fabb25364.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/a8c434715709fe855f3ea1554ec362b6.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/b2b3d0d2107ab91b16e0eb804cd84bc9.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/c0dd6887c9d9368604fc70d7fc3c4598.jpg"
    ]
}
```



### JSON 속성 설명

| 속성           | 키                                     |
| -------------- | -------------------------------------- |
| menuIndex      | 상품 인덱스                              |
| menuType       | 상품 종류                              |
| menuTypeTitle  | 상품 종류 이름                         |
| hash           | 상품 해시값                            |
| image          | 상품 화면노출용 사진                   |
| alt            | 상품 사진대체용 타이틀                 |
| delivery_type  | 배송 타입                              |
| title          | 상품 이름                              |
| description    | 상품 설명                              |
| originPrice    | 상품 세일이전 가격 (없으면 null값표시) |
| salePrice      | 상품 세일가격 (없으면 null값표시)      |
| badge          | 상품 상태표시                          |
| badgeName       | 상태 표시 이름                              |
| badgeHexa       | 상태 표시 색깔                              |
| top_image      | 상세페이지 탑 이미지                   |
| thumb_image    | 상세페이지 썸네일 이미지               |
| point          | 상품 적립포인트                        |
| delivery_info  | 배송 정보                              |
| delivery_fee   | 택배비                                 |
| detail_section | 상세페이지 함께하면 맛있는 상품 사진   |