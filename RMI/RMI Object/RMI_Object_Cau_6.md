import RMI.ObjectService;
import RMI.Order;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_6 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Order
            Order order = (Order) service.requestObject(studentCode, qCode);
            if (order == null) {
                return;
            }

            // b. Tao orderCode: [2 ky tu dau shippingType][3 ky tu cuoi customerCode][ddMM]
            String shipping = order.getShippingType() == null ? "" : order.getShippingType().trim();
            String shippingPrefix = shipping.length() >= 2
                    ? shipping.substring(0, 2).toUpperCase()
                    : shipping.toUpperCase();

            String customerCode = order.getCustomerCode() == null ? "" : order.getCustomerCode().trim();
            String customerSuffix = customerCode.length() >= 3
                    ? customerCode.substring(customerCode.length() - 3)
                    : customerCode;

            String orderDate = order.getOrderDate() == null ? "" : order.getOrderDate().trim();
            String[] dateParts = orderDate.split("-");
            String dateCode = dateParts.length == 3 ? (dateParts[2] + dateParts[1]) : "";

            // c-d. Cap nhat orderCode va gui ve server
            order.setOrderCode(shippingPrefix + customerSuffix + dateCode);
            service.submitObject(studentCode, qCode, order);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
