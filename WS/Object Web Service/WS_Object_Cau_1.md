import vn.medianews.object.ObjectService;
import vn.medianews.object.ProductY;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_1 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan doi tuong ProductY tu server
            ProductY product = port.requestProductY(studentCode, qCode);
            if (product == null) {
                return;
            }

            // b. Tinh finalPrice = price * (1 + taxRate / 100) * (1 - discount / 100)
            float finalPrice = product.getPrice()
                    * (1.0f + product.getTaxRate() / 100.0f)
                    * (1.0f - product.getDiscount() / 100.0f);
            product.setFinalPrice(finalPrice);

            // c. Gui doi tuong ProductY da cap nhat ve server
            port.submitProductY(studentCode, qCode, product);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
