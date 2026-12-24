# Trả lời N4

## 1. Kích thước ở 390 px

- Thẻ 1: rộng 171 px, cao 109.2 px.
- Thẻ 2: rộng 171 px, cao 109.2 px.
- Thẻ 3: rộng 358 px, cao 86.8 px.

Hai thẻ đầu nằm cùng một hàng, thẻ thứ ba xuống dòng.

## 2. Kích thước ở 1280 px

- Thẻ 1: rộng 405.3 px, cao 86.8 px.
- Thẻ 2: rộng 405.3 px, cao 86.8 px.
- Thẻ 3: rộng 405.3 px, cao 86.8 px.

Ba thẻ nằm cùng một hàng.

## 3. Vì sao hai thẻ cùng hàng cao bằng nhau?

Vì align-items mặc định của Flexbox là stretch. Các thẻ cùng hàng tự giãn theo chiều ngang trục phụ để có chiều cao bằng thẻ cao nhất trong hàng, nên không cần đặt height.

## 4. Giải thích cách bố trí

- flex-wrap: wrap giúp thẻ tự xuống dòng khi hết chỗ.
- flex: 1 1 10rem đặt kích thước cơ sở 10rem và chia đều phần chỗ thừa.
- justify-content: space-between đưa tiêu đề lên trên và nút xuống dưới trong hộp cột.
- align-items: flex-start giúp nút không bị giãn ngang.