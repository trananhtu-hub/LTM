import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import javax.xml.datatype.XMLGregorianCalendar;
import vn.medianews.object.CustomerY;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_10 {
    private static LocalDate toLocalDate(XMLGregorianCalendar cal) {
        return LocalDate.of(cal.getYear(), cal.getMonth(), cal.getDay());
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach CustomerY tu server
            List<CustomerY> customers = port.requestListCustomerY(studentCode, qCode);
            if (customers == null) {
                return;
            }

            // b. Loc khach hang khong co giao dich trong 6 thang qua
            LocalDate sixMonthsAgo = LocalDate.now().minusMonths(6);
            List<CustomerY> inactiveCustomers = new ArrayList<>();

            for (CustomerY c : customers) {
                if (c.getLastTransactionDate() == null) {
                    inactiveCustomers.add(c);
                    continue;
                }
                LocalDate lastTx = toLocalDate(c.getLastTransactionDate());
                if (lastTx.isBefore(sixMonthsAgo)) {
                    inactiveCustomers.add(c);
                }
            }

            // c. Gui danh sach khach hang khong hoat dong ve server
            port.submitListCustomerY(studentCode, qCode, inactiveCustomers);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
