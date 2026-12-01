import java.util.ArrayList;
import java.util.List;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;
import vn.medianews.object.Student;

public class WS_Object_Cau_11 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = ""; // Ma cau hoi trong anh: 4vSY5zKb

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach Student tu server
            List<Student> students = port.requestListStudent(studentCode, qCode);
            if (students == null) {
                return;
            }

            // b. Loc va giu lai sinh vien thuoc nhom A (score >= 8.0) va nhom D (score < 5.0)
            List<Student> filtered = new ArrayList<>();
            for (Student s : students) {
                float score = s.getScore();
                if (score >= 8.0f || score < 5.0f) {
                    filtered.add(s);
                }
            }

            // c. Gui danh sach sinh vien nhom A va D ve server
            port.submitListStudent(studentCode, qCode, filtered);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
