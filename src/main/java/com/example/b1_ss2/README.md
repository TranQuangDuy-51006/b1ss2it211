Phần 1 - Phân tích logic

Nguyên nhân gốc rễ là do phương thức:

return products.toString();

đã chuyển danh sách products thành một chuỗi String thông thường, chứ không phải JSON hợp lệ.

Trong khi đó, frontend/mobile mong đợi dữ liệu JSON để có thể parse thành object.

Spring Boot với @RestController có khả năng tự động chuyển object Java thành JSON, nhưng chỉ khi trả về trực tiếp object hoặc List. Vì code đang trả về String, nên Spring chỉ gửi text thường (text/plain) thay vì JSON (application/json).


Phan 2:
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.ArrayList;
import java.util.List;

@RestController
public class ProductController {
static class Product {
private String id; private String name; private double price;
public Product(String id, String name, double price) { this.id = id; this.name = name; this.price = price; }
public String getId() { return id; }
public void setId(String id) { this.id = id; }
public String getName() { return name; }
public void setName(String name) { this.name = name; }
public double getPrice() { return price; }
public void setPrice(double price) { this.price = price; }
}

    @GetMapping("/hot-products")
    public String getHotProducts() {
        List<Product> products = new ArrayList<>();
        products.add(new Product("HP001", "Áo thun 'Code is Life'", 199.000));
        products.add(new Product("HP002", "Móc khóa 'Bug Free'", 99.000));
        // Giả sử muốn trả về JSON nhưng lại quên chuyển đổi
        return products; // <--- sửa ở đây
    }
}