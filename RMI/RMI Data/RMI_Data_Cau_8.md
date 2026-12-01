import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class RMI_Data_Cau_8 {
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

            // b. Tim tat ca bo ba Pythagore (a, b, c) voi a^2 + b^2 = c^2 va a < b < c <= N
            List<List<Integer>> triples = new ArrayList<>();
            for (int a = 1; a <= n; a++) {
                for (int b = a + 1; b <= n; b++) {
                    int c2 = a * a + b * b;
                    int c = (int) Math.sqrt(c2);
                    if (c > b && c <= n && c * c == c2) {
                        triples.add(new ArrayList<>(Arrays.asList(a, b, c)));
                    }
                }
            }

            // c. Gui List<List<Integer>> ve server
            service.submitData(studentCode, qCode, triples);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
