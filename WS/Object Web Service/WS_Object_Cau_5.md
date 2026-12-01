import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import vn.medianews.object.ObjectService;
import vn.medianews.object.Order;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_5 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach Order tu server
            List<Order> orders = port.requestListOrder(studentCode, qCode);
            if (orders == null || orders.isEmpty()) {
                return;
            }

            // b. Tim khach hang co tong gia tri don hang cao nhat va loc hoa don cua khach hang do
            Map<String, Double> totalByCustomer = new HashMap<>();
            for (Order order : orders) {
                totalByCustomer.put(
                        order.getCustomerId(),
                        totalByCustomer.getOrDefault(order.getCustomerId(), 0.0) + order.getAmount());
            }

            String topCustomerId = null;
            double maxTotal = -1.0;
            for (Map.Entry<String, Double> entry : totalByCustomer.entrySet()) {
                if (topCustomerId == null || entry.getValue() > maxTotal) {
                    maxTotal = entry.getValue();
                    topCustomerId = entry.getKey();
                }
            }

            List<Order> filtered = new ArrayList<>();
            for (Order order : orders) {
                if (topCustomerId != null && topCustomerId.equals(order.getCustomerId())) {
                    filtered.add(order);
                }
            }

            // c. Gui danh sach hoa don da loc ve server
            port.submitListOrder(studentCode, qCode, filtered);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
