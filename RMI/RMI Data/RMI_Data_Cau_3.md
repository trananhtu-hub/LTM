import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Data_Cau_3 {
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
            long n = raw instanceof Number
                    ? ((Number) raw).longValue()
                    : Long.parseLong(raw.toString().trim());

            // b. Phan tich N thanh cac thua so nguyen to
            List<Integer> factors = new ArrayList<>();
            long temp = n;
            for (long d = 2; d * d <= temp; d++) {
                while (temp % d == 0) {
                    factors.add((int) d);
                    temp /= d;
                }
            }
            if (temp > 1) {
                factors.add((int) temp);
            }

            // c. Gui danh sach thua so nguyen to ve server
            service.submitData(studentCode, qCode, factors);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
