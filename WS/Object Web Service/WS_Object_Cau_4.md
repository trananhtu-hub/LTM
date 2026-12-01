import java.util.ArrayList;
import java.util.List;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;
import vn.medianews.object.Student;

public class WS_Object_Cau_4 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach Student tu server
            List<Student> students = port.requestListStudent(studentCode, qCode);
            if (students == null) {
                return;
            }

            // b. Phan nhom sinh vien theo muc diem: A (>=8.0), B (6.5-<8.0), C (5.0-<6.5), D (<5.0)
            List<Student> groupA = new ArrayList<>();
            List<Student> groupB = new ArrayList<>();
            List<Student> groupC = new ArrayList<>();
            List<Student> groupD = new ArrayList<>();

            for (Student s : students) {
                float score = s.getScore();
                if (score >= 8.0f) {
                    groupA.add(s);
                } else if (score >= 6.5f) {
                    groupB.add(s);
                } else if (score >= 5.0f) {
                    groupC.add(s);
                } else {
                    groupD.add(s);
                }
            }

            // c. WSDL hien tai cung cap submitListStudent(studentCode, qCode, List<Student>)
            // Gop theo thu tu nhom A -> B -> C -> D (neu de cu the chi giu nhom A hoac D, thay bằng groupA/groupD)
            List<Student> grouped = new ArrayList<>(students.size());
            grouped.addAll(groupA);
            grouped.addAll(groupB);
            grouped.addAll(groupC);
            grouped.addAll(groupD);

            port.submitListStudent(studentCode, qCode, grouped);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
