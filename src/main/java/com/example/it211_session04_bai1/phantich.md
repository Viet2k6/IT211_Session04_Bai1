Client nhận về dữ liệu có dạng: [Movie@3a1b2c3d, Movie@4f2e1a0b] thay vì định dạng JSON mong muốn.


Nguyên nhân nằm ở dòng code:
return movies.toString();

Cụ thể: Client nhận về chuỗi không đúng định dạng JSON vì phương thức getMovies() đang trả về kiểu String và sử dụng movies.toString(). Khi gọi toString() trên danh sách đối tượng Movie, Java sẽ sử dụng phương thức toString() mặc định của lớp Object do class Movie chưa ghi đè phương thức này. Vì vậy dữ liệu trả về chỉ là chuỗi mô tả địa chỉ object thay vì dữ liệu JSON để frontend có thể xử lý.



