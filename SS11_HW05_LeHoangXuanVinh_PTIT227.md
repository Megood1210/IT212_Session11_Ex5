# Thiết kế luồng
## Input
- Hàm tính điểm thưởng cần các dữ liệu sau:

  | Input        | Kiểu dữ liệu | Ý nghĩa                  |
  | ------------ | ------------ | ------------------------ |
  | orderAmount  | BigDecimal   | Tổng giá trị đơn hàng    |
  | purchaseDate | LocalDate    | Ngày mua hàng            |
  | vipCustomer  | boolean      | Khách hàng VIP hay không |

## Output
- int loyaltyPoints
  - Ý nghĩa: Tổng số điểm thưởng cuối cùng sau khi áp dụng toàn bộ quy tắc nghiệp vụ.
## Logic xử lý
- Business Rules
- Cứ 100.000 VNĐ = 1 điểm.
  - Nếu mua vào:
  - Saturday
  - Sunday
nên Điểm được nhân đôi.
- Nếu khách hàng VIP: cộng thêm 20% sau khi đã nhân đôi.
- Nếu giá trị đơn hàng:
  - âm
  - bằng 0
thì ném IllegalArgumentException.
## Sơ đồ xử lý (ASCII)

```      
                +----------------------+
                |   Input Order Data   |
                +----------+-----------+
                           |
                           v
           orderAmount <= 0 ?
                /           \
             YES             NO
             |               |
             v               v
 Throw IllegalArgumentException
                             |
                             v
      BasePoints = amount / 100000
                             |
                             v
        Weekend (Sat/Sun)?
               /      \
            YES        NO
             |          |
      BasePoints*=2     |
             \          /
              \        /
               v      v
          VIP Customer?
             /      \
          YES        NO
           |          |
   Points*=1.2        |
           \          /
            \        /
             v      v
      Return Final Points
```
# Workflow / Mega Prompt
Đóng vai trò là Senior Java Developer, Software Architect và Senior QA Engineer.

## Mục tiêu
Xây dựng hoàn chỉnh module Loyalty Points cho hệ thống TechShop.

## Bối cảnh nghiệp vụ
Business Rules:
1. Cứ mỗi 100.000 VNĐ chi tiêu được 1 điểm.

2. Nếu đơn hàng được tạo vào Thứ 7 hoặc Chủ Nhật thì tổng điểm được nhân đôi.

3. Nếu khách hàng là VIP thì sau khi áp dụng tất cả ưu đãi phía trên sẽ được cộng thêm 20% điểm.

Ví dụ:

100 điểm
Weekend thì 200
VIP thì 240 điểm

## Input

- BigDecimal orderAmount
- LocalDate purchaseDate
- boolean vipCustomer

## Output

int loyaltyPoints

## Ràng buộc
- Java 17
- BigDecimal
- Không dùng Spring Boot
- Clean Code
- SOLID
- Tách logic rõ ràng
- Không hardcode magic number
- Có constant

Nếu:

orderAmount <=0

thì ném IllegalArgumentException.

## Javadoc

Sinh đầy đủ Javadoc cho:

- class
- constructor
- method
- parameter
- return
- exception

Thêm comment cho các đoạn logic quan trọng.

## Unit Test

Viết JUnit 5 bao phủ toàn bộ các trường hợp sau:

Đơn hàng thông thường
 Đơn hàng cuối tuần
 VIP
 VIP + Weekend
 Đơn hàng =100000
 Đơn hàng không đủ 100000
 Đơn hàng bằng 0 
 Đơn hàng âm 
 Đơn hàng rất lớn

Sử dụng @ParameterizedTest nếu phù hợp.

## Định dạng Output

Bước 1

Phân tích thuật toán.

Bước 2

Sinh class LoyaltyPointCalculator.

Bước 3

Sinh JUnit 5 Test.

Không giải thích ngoài các phần trên.
# Minh chứng chạy thực tế
## User
"Đóng vai trò là Senior Java Developer, Software Architect và Senior QA Engineer.

Xây dựng module Loyalty Points cho TechShop theo các quy tắc:

- 100.000 VNĐ = 1 điểm.
- Mua cuối tuần nhân đôi.
- VIP cộng thêm 20% sau cùng.
- orderAmount <=0 ném IllegalArgumentException.

Sinh:
1. Phân tích thuật toán.
2. Class LoyaltyPointCalculator bằng Java 17.
3. Javadoc đầy đủ.
4. JUnit 5 Test bao phủ Edge Cases."
## AI
"Phân tích thuật toán

1.
Kiểm tra orderAmount.

Nếu <=0 thì IllegalArgumentException.

2.
Tính điểm cơ bản:

points = orderAmount / 100000

3.
Nếu Saturday hoặc Sunday

points *=2

4.
Nếu VIP

points*=1.2

5.
Làm tròn xuống về int.

6.
Trả kết quả.
```java
public class LoyaltyPointCalculator {

    public int calculate(BigDecimal amount,
                         LocalDate purchaseDate,
                         boolean vipCustomer){
        
    }

}
```
```java
class LoyaltyPointCalculatorTest {

    @ParameterizedTest
    void shouldCalculateNormalOrder(){}

    @Test
    void shouldCalculateWeekend(){}

    @Test
    void shouldCalculateVip(){}

    @Test
    void shouldCalculateVipWeekend(){}

    @Test
    void shouldThrowExceptionWhenAmountNegative(){}

    @Test
    void shouldThrowExceptionWhenAmountZero(){}

    @Test
    void shouldCalculateLargeOrder(){}

}
```
"
