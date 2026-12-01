import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Data_Cau_7 {
    private static boolean isPalindrome(int x) {
        if (x < 0) {
            return false;
        }
        int original = x;
        int reversed = 0;
        while (x > 0) {
            reversed = reversed * 10 + x % 10;
            x /= 10;
        }
        return original == reversed;
    }

    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan hai so nguyen duong N va K tu server (N <= so < K)
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }

            int n;
            int k;
            if (raw instanceof int[]) {
                int[] arr = (int[]) raw;
                if (arr.length < 2) {
                    return;
                }
                n = arr[0];
                k = arr[1];
            } else if (raw instanceof List<?>) {
                List<?> list = (List<?>) raw;
                if (list.size() < 2) {
                    return;
                }
                n = ((Number) list.get(0)).intValue();
                k = ((Number) list.get(1)).intValue();
            } else {
                String[] parts = raw.toString().trim().split("[;,\\s]+");
                if (parts.length < 2) {
                    return;
                }
                n = Integer.parseInt(parts[0].trim());
                k = Integer.parseInt(parts[1].trim());
            }

            // b. Tim cac so doi xung trong khoang [N, K)
            List<Integer> palindromes = new ArrayList<>();
            for (int num = n; num < k; num++) {
                if (isPalindrome(num)) {
                    palindromes.add(num);
                }
            }

            // c. Gui List<Integer> ve server
            service.submitData(studentCode, qCode, palindromes);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
