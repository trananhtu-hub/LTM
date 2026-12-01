import RMI.ObjectService;
import RMI.Student;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_4 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Student
            Student student = (Student) service.requestObject(studentCode, qCode);
            if (student == null) {
                return;
            }

            // b. Tao ma code va chuan hoa name
            String rawName = student.getName() == null ? "" : student.getName().trim();
            if (!rawName.isEmpty()) {
                String[] words = rawName.toLowerCase().split("\\s+");
                String lastName = words[words.length - 1];

                StringBuilder initials = new StringBuilder();
                StringBuilder normalizedName = new StringBuilder();
                for (int i = 0; i < words.length; i++) {
                    String word = words[i];
                    if (i > 0) {
                        normalizedName.append(" ");
                    }
                    if (i < words.length - 1) {
                        initials.append(Character.toUpperCase(word.charAt(0)));
                    }
                    // Neu server yeu cau tu cuoi viet hoa toan bo nhu vi du "TUAN", dung word.toUpperCase() cho i == words.length - 1
                    normalizedName.append(Character.toUpperCase(word.charAt(0)))
                            .append(word.substring(1));
                }

                String yearCode = String.format("%02d", Math.abs(student.getEnrollmentYear()) % 100);
                String code = "B" + yearCode + lastName.toUpperCase()
                        + (initials.length() > 0 ? "_" + initials : "");

                student.setCode(code);
                student.setName(normalizedName.toString());
            }

            // c-d. Gui doi tuong Student da cap nhat ve server
            service.submitObject(studentCode, qCode, student);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
