import java.time.LocalDate;
import java.util.Comparator;
import java.util.List;
import javax.xml.datatype.XMLGregorianCalendar;
import vn.medianews.object.EmployeeY;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_3 {
    private static LocalDate toLocalDate(XMLGregorianCalendar cal) {
        return LocalDate.of(cal.getYear(), cal.getMonth(), cal.getDay());
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach EmployeeY tu server
            List<EmployeeY> employees = port.requestListEmployeeY(studentCode, qCode);
            if (employees == null) {
                return;
            }

            // b. Sap xep theo tham nien giam dan (startDate som nhat dung dau, bang nhau giu nguyen thu tu)
            employees.sort(Comparator.comparing(e -> toLocalDate(e.getStartDate())));

            // c. Gui danh sach da sap xep ve server
            port.submitListEmployeeY(studentCode, qCode, employees);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
