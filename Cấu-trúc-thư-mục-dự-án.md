# danh sách các thư mục:

1. public chứa các file static trong folders: css, js, images
2. model chứa các model mô tả đối tượng tương đương với bảng
3. router chứa các bộ router
4. views sử dụng Nunjuck để render page
5. crawling chứa các scrip để crawling
6. test chứa các unit test
7. postgresql_backup: chứa script để back up cơ sở dữ liệu

```
.
├── config
├── data
├── models
├── nightmare
│   ├── config
│   └── images
│       ├── phukien
│       └── product
├── public
│   ├── bootstrap
│   ├── css
│   ├── fonts
│   ├── images
│   │   ├── phukien
│   │   └── products
│   ├── js
│   ├── owlcarousel
│   └── svg
├── routes
└── views
```