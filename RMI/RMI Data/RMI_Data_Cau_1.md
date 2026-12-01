import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Data_Cau_1 {
    private static boolean isPrime(int x) {
        if (x < 2) {
            return false;
        }
        if (x == 2) {
            return true;
        }
        if (x % 2 == 0) {
            return false;
        }
        for (int i = 3; (long) i * i <= x; i += 2) {
            if (x % i == 0) {
                return false;
            }
        }
        return true;
    }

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

            // b. Tim tat ca cac so nguyen to tu 1 den N
            List<Integer> primes = new ArrayList<>();
            for (int i = 2; i <= n; i++) {
                if (isPrime(i)) {
                    primes.add(i);
                }
            }

            // c. Gui List<Integer> ve server
            service.submitData(studentCode, qCode, primes);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
