import java.time.DayOfWeek;
import java.time.LocalDate;
import javax.xml.datatype.XMLGregorianCalendar;
import vn.medianews.object.Employee;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_2 {
    private static LocalDate toLocalDate(XMLGregorianCalendar cal) {
        return LocalDate.of(cal.getYear(), cal.getMonth(), cal.getDay());
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan doi tuong Employee tu server
            Employee employee = port.requestEmployee(studentCode, qCode);
            if (employee == null || employee.getStartDate() == null || employee.getEndDate() == null) {
                return;
            }

            // b. Tinh so ngay lam viec (loai tru thu Bay va Chu Nhat)
            LocalDate start = toLocalDate(employee.getStartDate());
            LocalDate end = toLocalDate(employee.getEndDate());
            int workingDays = 0;
            for (LocalDate d = start; !d.isAfter(end); d = d.plusDays(1)) {
                DayOfWeek dow = d.getDayOfWeek();
                if (dow != DayOfWeek.SATURDAY && dow != DayOfWeek.SUNDAY) {
                    workingDays++;
                }
            }
            employee.setWorkingDays(workingDays);

            // c. Gui doi tuong Employee da cap nhat ve server
            port.submitEmployee(studentCode, qCode, employee);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
