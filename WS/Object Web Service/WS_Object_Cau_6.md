import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import javax.xml.datatype.XMLGregorianCalendar;
import vn.medianews.object.ObjectService;
import vn.medianews.object.OrderY;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_6 {
    private static LocalDate toLocalDate(XMLGregorianCalendar cal) {
        return LocalDate.of(cal.getYear(), cal.getMonth(), cal.getDay());
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach OrderY tu server
            List<OrderY> orders = port.requestListOrderY(studentCode, qCode);
            if (orders == null) {
                return;
            }

            // b. Loc don hang "pending" hoac "processing" va orderDate trong 30 ngay tro lai
            LocalDate today = LocalDate.now();
            LocalDate cutoff = today.minusDays(30);
            List<OrderY> priorityOrders = new ArrayList<>();

            for (OrderY order : orders) {
                String status = order.getStatus() == null ? "" : order.getStatus().trim();
                boolean validStatus = "pending".equalsIgnoreCase(status)
                        || "processing".equalsIgnoreCase(status);
                if (!validStatus || order.getOrderDate() == null) {
                    continue;
                }
                LocalDate orderDate = toLocalDate(order.getOrderDate());
                if (!orderDate.isBefore(cutoff) && !orderDate.isAfter(today)) {
                    priorityOrders.add(order);
                }
            }

            // c. Gui danh sach don hang uu tien ve server
            port.submitListOrderY(studentCode, qCode, priorityOrders);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
