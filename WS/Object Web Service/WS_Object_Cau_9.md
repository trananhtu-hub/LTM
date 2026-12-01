import java.util.ArrayList;
import java.util.List;
import vn.medianews.object.Customer;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_9 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach Customer tu server
            List<Customer> customers = port.requestListCustomer(studentCode, qCode);
            if (customers == null) {
                return;
            }

            // b. Loc khach hang co totalSpent > 5000 va purchaseCount >= 5
            List<Customer> potentialCustomers = new ArrayList<>();
            for (Customer c : customers) {
                if (c.getTotalSpent() > 5000.0f && c.getPurchaseCount() >= 5) {
                    potentialCustomers.add(c);
                }
            }

            // c. Gui danh sach khach hang tiem nang ve server
            port.submitListCustomer(studentCode, qCode, potentialCustomers);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
