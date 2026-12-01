import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import javax.xml.datatype.XMLGregorianCalendar;
import vn.medianews.object.ObjectService;
import vn.medianews.object.Project;
import vn.medianews.object.SoapObjectService;

public class WS_Object_Cau_8 {
    private static LocalDate toLocalDate(XMLGregorianCalendar cal) {
        return LocalDate.of(cal.getYear(), cal.getMonth(), cal.getDay());
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach Project tu server
            List<Project> projects = port.requestListProject(studentCode, qCode);
            if (projects == null) {
                return;
            }

            // b. Loc du an co completionPercentage >= 80% va dueDate trong 15 ngay toi
            LocalDate today = LocalDate.now();
            LocalDate limit = today.plusDays(15);
            List<Project> priorityProjects = new ArrayList<>();

            for (Project p : projects) {
                if (p.getCompletionPercentage() < 80.0f || p.getDueDate() == null) {
                    continue;
                }
                LocalDate dueDate = toLocalDate(p.getDueDate());
                if (!dueDate.isBefore(today) && !dueDate.isAfter(limit)) {
                    priorityProjects.add(p);
                }
            }

            // c. Gui danh sach du an uu tien ve server
            port.submitListProject(studentCode, qCode, priorityProjects);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
