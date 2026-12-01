import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import vn.medianews.object.ObjectService;
import vn.medianews.object.SoapObjectService;
import vn.medianews.object.StudentY;

public class WS_Object_Cau_7 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            ObjectService service = new ObjectService();
            SoapObjectService port = service.getSoapObjectServicePort();

            // a. Nhan danh sach StudentY tu server
            List<StudentY> students = port.requestListStudentY(studentCode, qCode);
            if (students == null) {
                return;
            }

            // b. Tim diem cao nhat theo tung mon hoc va giu lai sinh vien dat diem cao nhat do
            Map<String, Float> maxScoreBySubject = new HashMap<>();
            for (StudentY s : students) {
                String subject = s.getSubject();
                Float currentMax = maxScoreBySubject.get(subject);
                if (currentMax == null || s.getScore() > currentMax) {
                    maxScoreBySubject.put(subject, s.getScore());
                }
            }

            List<StudentY> topStudents = new ArrayList<>();
            for (StudentY s : students) {
                Float maxScore = maxScoreBySubject.get(s.getSubject());
                if (maxScore != null && Float.compare(s.getScore(), maxScore) == 0) {
                    topStudents.add(s);
                }
            }

            // c. Gui danh sach sinh vien dat diem cao nhat theo tung mon ve server
            port.submitListStudentY(studentCode, qCode, topStudents);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
