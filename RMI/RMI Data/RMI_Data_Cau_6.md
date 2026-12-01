import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Data_Cau_6 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan so nguyen duong N tu server
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }
            int n = raw instanceof Number
                    ? ((Number) raw).intValue()
                    : Integer.parseInt(raw.toString().trim());

            // b. Tim cac so chinh phuong nho hon N
            List<Integer> squares = new ArrayList<>();
            for (int i = 1; (long) i * i < n; i++) {
                squares.add(i * i);
            }

            // c. Gui List<Integer> ve server
            service.submitData(studentCode, qCode, squares);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
