# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính/kế toán
Trong các hệ thống thương mại điện tử và tài chính, thứ tự ưu tiên áp dụng các chương trình chiết khấu, giảm giá, phí vận chuyển và thuế giá trị gia tăng (VAT) có ảnh hưởng mang tính quyết định đến số tiền thanh toán cuối cùng:
* **Sai lệch số tiền thực tế:** Nếu áp dụng thuế VAT trước khi chiết khấu mã giảm giá, khách hàng sẽ phải chịu thuế trên khoản tiền họ thực tế không trả, gây ra các vấn đề nghiêm trọng về pháp lý thuế. Ngược lại, nếu tính phí vận chuyển vào trước khi áp dụng mã giảm giá, số tiền được giảm giá có thể bị phóng đại sai lệch.
* **Thất thoát tài chính:** Việc áp dụng giảm giá chồng chéo không theo thứ tự kiểm soát chặt chẽ (ví dụ: áp dụng giảm giá thẻ VIP 10% trên tổng giá gốc trước, sau đó mới trừ mã giảm giá cố định) có thể làm giảm giá trị đơn hàng xuống âm hoặc cực thấp, gây thiệt hại nghiêm trọng cho doanh thu của doanh nghiệp.

Vì vậy, một quy trình tuần tự chuẩn hóa (Chạy thử bằng tay trước - Dry-run) được thiết kế qua prompt CoT sẽ giúp lập trình viên và AI định hình chính xác các bước xử lý nghiệp vụ toán học này.

---

## 2. Nội dung Prompt CoT do bạn thiết kế

```text
Hãy đóng vai trò là Senior Java Developer kiêm Chuyên gia kế toán thương mại điện tử. Tôi cần bạn viết một class Java có tên là OrderCalculator để tính tổng tiền cuối cùng của đơn hàng trên SpeedyCart.

Quy tắc tính toán đơn hàng (Theo thứ tự ưu tiên):
1. Tính tổng tiền gốc các sản phẩm.
2. Áp dụng Giảm giá sản phẩm (Product Discount): Giảm trực tiếp trên từng sản phẩm đang có chương trình khuyến mãi.
3. Áp dụng Mã giảm giá (Coupon Code): Giảm 10% tổng đơn hàng sau giảm giá sản phẩm, tối đa là 100,000 VND. Điều kiện: Chỉ áp dụng cho đơn hàng có giá trị (sau bước 2) đạt tối thiểu 500,000 VND.
4. Áp dụng Chiết khấu thành viên (Loyalty Discount): Hạng Gold giảm 5%, hạng Platinum giảm 10% tính trên tổng tiền sau khi đã trừ coupon ở bước 3.
5. Cộng Thuế VAT: 10% tính trên tổng tiền sau khi đã trừ tất cả các chiết khấu trên (ở bước 4).
6. Cộng Phí vận chuyển (Shipping Fee): Mặc định là 30,000 VND cho khoảng cách dưới 10km. Mỗi km tiếp theo cộng thêm 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau chiết khấu (sau bước 4, trước thuế) lớn hơn 1,000,000 VND.

Nhiệm vụ của bạn:
1. Hãy suy luận và phân tích từng bước (CoT) thứ tự thực hiện đúng của các quy tắc để đảm bảo tính hợp pháp và logic nghiệp vụ.
2. Thực hiện chạy thử bằng tay (Dry-run) bằng văn bản với ca kiểm thử: Giỏ hàng có 2 sản phẩm A (giá gốc 400,000 VND/sản phẩm, đang được giảm giá 10% trực tiếp) và 1 sản phẩm B (giá gốc 300,000 VND, không giảm). Khách hàng có mã coupon giảm 50,000 VND (đơn hàng tối thiểu 500,000 VND - lưu ý coupon của khách hàng này là giảm thẳng 50,000 VND cố định thay vì 10%). Khách hàng hạng Gold (giảm 5%). Khoảng cách giao hàng là 12km.
3. Sinh ra class OrderCalculator chứa phương thức public BigDecimal calculateTotal(Order order) sử dụng kiểu dữ liệu BigDecimal để đảm bảo chính xác tuyệt đối.
```

---

## 3. Minh chứng thực tế (Prompt & Phản hồi của AI)

```markdown
### Lượt Chat: Giải thuật toán tính khuyến mãi phức tạp CoT

**User Prompt:**
> [Nội dung Prompt CoT thiết kế ở trên]

**AI Response:**
Chào bạn! Tôi sẽ phân tích và giải quyết bài toán tính tiền đơn hàng này bằng Java với độ chính xác tuyệt đối.

### 1. Phân tích thứ tự thực hiện (CoT)
Để tránh các vấn đề thất thoát doanh thu và tuân thủ pháp luật về Thuế, thứ tự thực hiện được quy định như sau:
1. **Giá gốc giỏ hàng** = Tổng (Số lượng * Giá gốc sản phẩm).
2. **Giá sau giảm giá sản phẩm** = Tổng (Số lượng * (Giá gốc - Số tiền giảm trực tiếp)).
3. **Áp dụng Mã giảm giá (Coupon):** Phải kiểm tra tổng tiền sau bước 2 có $\ge$ điều kiện tối thiểu hay không. Coupon được trừ trực tiếp từ tổng tiền sau bước 2.
4. **Áp dụng Chiết khấu thành viên (Loyalty):** Tỷ lệ phần trăm giảm giá của hạng thành viên được tính trên tổng tiền thu được sau bước 3.
5. **Miễn phí vận chuyển (Free Ship check):** Kiểm tra giá trị đơn hàng sau bước 4 để quyết định có miễn phí ship hay không.
6. **Thuế VAT:** Được tính dựa trên giá trị đơn hàng thực tế khách hàng chi trả (sau bước 4, trước khi cộng ship và thuế) để đảm bảo tính pháp lý.
7. **Phí vận chuyển:** Được tính dựa trên khoảng cách địa lý và trạng thái miễn phí ship, cộng vào cuối cùng.

---

### 2. Chạy thử bằng tay (Dry-run) với dữ liệu mẫu
* **Đầu vào:**
  - 2 Sản phẩm A: Giá gốc = 400,000 VND, Giảm giá = 10% (tức giảm 40,000 VND/sản phẩm).
  - 1 Sản phẩm B: Giá gốc = 300,000 VND, Giảm giá = 0%.
  - Coupon: Giảm 50,000 VND (Điều kiện tối thiểu đơn hàng $\ge$ 500,000 VND).
  - Thành viên: Gold (giảm 5%).
  - Khoảng cách: 12km.

* **Thực hiện tính toán từng bước:**
  1. **Tổng giá trị gốc:** $2 \times 400,000 + 1 \times 300,000 = 1,100,000$ VND.
  2. **Tổng sau giảm giá sản phẩm (bước 2):**
     - Sản phẩm A sau giảm: $400,000 \times 0.9 = 360,000$ VND. Tổng A = $720,000$ VND.
     - Sản phẩm B: $300,000$ VND.
     - Tổng bước 2 = $720,000 + 300,000 = 1,020,000$ VND.
  3. **Áp dụng Coupon:**
     - Đơn hàng sau bước 2 là $1,020,000$ VND $\ge 500,000$ VND (Thỏa mãn điều kiện).
     - Áp dụng trừ coupon: $1,020,000 - 50,000 = 970,000$ VND.
  4. **Áp dụng Loyalty (Gold - 5%):**
     - Chiết khấu Gold = $970,000 \times 5\% = 48,500$ VND.
     - Tổng tiền sau chiết khấu thành viên = $970,000 - 48,500 = 921,500$ VND.
  5. **Tính toán Phí vận chuyển:**
     - Đơn hàng sau chiết khấu thành viên ($921,500$ VND) nhỏ hơn $1,000,000$ VND nên **không được miễn phí vận chuyển**.
     - Khoảng cách 12km (> 10km): Phí vận chuyển = $30,000$ (cho 10km đầu) $+ (12 - 10) \times 5,000 = 30,000 + 10,000 = 40,000$ VND.
  6. **Tính Thuế VAT (10%):**
     - VAT = $921,500 \times 10\% = 92,150$ VND.
  7. **Tổng tiền cuối cùng phải thanh toán:**
     - Tổng thanh toán = Tiền sau chiết khấu ($921,500$ VND) $+$ Thuế VAT ($92,150$ VND) $+$ Phí vận chuyển ($40,000$ VND) = **$1,053,650$ VND**.

---

### 3. Mã nguồn Java OrderCalculator hoàn chỉnh sử dụng BigDecimal

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10"); // 10%
    private static final BigDecimal COUPON_MIN_ORDER = new BigDecimal("500000");
    private static final BigDecimal FREE_SHIP_MIN_ORDER = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");

    public BigDecimal calculateTotal(Order order) {
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // Bước 1 & 2: Tính tổng tiền sau khi áp dụng giảm giá trực tiếp trên sản phẩm
        BigDecimal subTotalAfterProductDiscount = BigDecimal.ZERO;
        for (OrderItem item : order.getItems()) {
            BigDecimal originalPrice = item.getOriginalPrice();
            BigDecimal discountPercent = item.getProductDiscountPercent(); // ví dụ: 0.10 cho 10%
            
            BigDecimal finalPricePerProduct = originalPrice.multiply(BigDecimal.ONE.subtract(discountPercent));
            BigDecimal itemTotal = finalPricePerProduct.multiply(new BigDecimal(item.getQuantity()));
            subTotalAfterProductDiscount = subTotalAfterProductDiscount.add(itemTotal);
        }

        // Bước 3: Áp dụng Mã giảm giá (Coupon Code)
        BigDecimal totalAfterCoupon = subTotalAfterProductDiscount;
        if (order.getCoupon() != null && subTotalAfterProductDiscount.compareTo(COUPON_MIN_ORDER) >= 0) {
            BigDecimal couponDiscount = order.getCoupon().getDiscountAmount();
            // Nếu coupon tính theo %, có thể giới hạn max 100k
            if (order.getCoupon().isPercentage()) {
                BigDecimal percentDiscount = subTotalAfterProductDiscount.multiply(order.getCoupon().getDiscountPercent());
                couponDiscount = percentDiscount.min(new BigDecimal("100000"));
            }
            totalAfterCoupon = totalAfterCoupon.subtract(couponDiscount);
        }

        // Bước 4: Áp dụng Chiết khấu thành viên (Loyalty Discount)
        BigDecimal loyaltyDiscountRate = BigDecimal.ZERO;
        if ("GOLD".equalsIgnoreCase(order.getLoyaltyTier())) {
            loyaltyDiscountRate = new BigDecimal("0.05"); // 5%
        } else if ("PLATINUM".equalsIgnoreCase(order.getLoyaltyTier())) {
            loyaltyDiscountRate = new BigDecimal("0.10"); // 10%
        }
        BigDecimal loyaltyDiscountAmount = totalAfterCoupon.multiply(loyaltyDiscountRate);
        BigDecimal totalAfterLoyalty = totalAfterCoupon.subtract(loyaltyDiscountAmount);

        // Bước 5: Tính Phí vận chuyển (Shipping Fee)
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (totalAfterLoyalty.compareTo(FREE_SHIP_MIN_ORDER) < 0) {
            double distance = order.getShippingDistanceKm();
            if (distance <= 10) {
                shippingFee = BASE_SHIPPING_FEE;
            } else {
                double extraKm = Math.ceil(distance - 10);
                BigDecimal extraFee = new BigDecimal(extraKm).multiply(new BigDecimal("5000"));
                shippingFee = BASE_SHIPPING_FEE.add(extraFee);
            }
        }

        // Bước 6: Tính Thuế VAT (10% tính trên tổng tiền sau chiết khấu và trước ship/thuế)
        BigDecimal vatAmount = totalAfterLoyalty.multiply(VAT_RATE);

        // Bước 7: Tính tổng tiền cuối cùng
        BigDecimal finalTotal = totalAfterLoyalty.add(vatAmount).add(shippingFee);

        return finalTotal.setScale(2, RoundingMode.HALF_UP);
    }
}
```
```
