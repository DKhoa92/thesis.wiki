# Tổng quan

## Các công nghệ sử dụng ở Backend
| **Công nghệ**         | **Link tham khảo**                                                                                                       | **Ghi chú**                                                                                                                                                                                             |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NestJS                | https://docs.nestjs.com/                                                                                                 | Backend framework cho JavaScript                                                                                                                                                                        |
| NestJS/CRUD           | Github: https://github.com/gid-oss/dataui-nestjs-crud </br> Documentation: https://gid-oss.github.io/dataui-nestjs-crud/ | Thư viện hỗ trợ tạo các tác vụ CRUD cho NestJS: </br> - Tạo tự động các endpoint CRUD </br> - Hỗ trợ các chức năng filtering, sorting, pagination, relation,  </br> - Cung cấp tài liệu Swagger tự động |
| OpenAPI Specification | https://swagger.io/specification/                                                                                        | Xây dựng tài liệu hướng dẫn dùng API                                                                                                                                                                    |
| MySQL                 | https://dev.mysql.com/doc/                                                                                               | Cơ sở dữ liệu chính                                                                                                                                                                                     |
| MinIO                 | https://min.io/docs/minio/kubernetes/upstream/                                                                           | Quản lý lưu trữ file. Dùng cho lưu media (hình ảnh, âm thanh, video)                                                                                                                                    |


## Thiết kế cơ sở dữ liệu

* Người dùng

![er1](https://github.com/DKhoa92/thesis/assets/42344711/4951dd2d-70f4-46e2-8de9-740cddb5c9d3)

* Từ điển (cho người dùng chọn)

![er2](https://github.com/DKhoa92/thesis/assets/42344711/490c007f-6407-4f2e-90fa-03b4f9d1059e)

* Quản lý câu hỏi, bộ đề thi, kỳ thi, ca thi, kết quả học tập

![er3](https://github.com/DKhoa92/thesis/assets/42344711/8d960a16-837d-4e80-a416-0aa475a6bd9a)
