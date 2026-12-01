import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

public class RMI_Data_Cau_9 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan so nguyen duong amount tu server
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }
            int amount = raw instanceof Number
                    ? ((Number) raw).intValue()
                    : Integer.parseInt(raw.toString().trim());

            if (amount <= 0) {
                service.submitData(studentCode, qCode, amount == 0 ? "0; " : "-1");
                return;
            }

            // b. Tim so dong xu toi thieu voi menh gia [1, 2, 5, 10]
            int[] coins = {1, 2, 5, 10};
            int[] dp = new int[amount + 1];
            int[] chosen = new int[amount + 1];
            Arrays.fill(dp, Integer.MAX_VALUE);
            dp[0] = 0;

            for (int x = 1; x <= amount; x++) {
                for (int coin : coins) {
                    if (coin <= x && dp[x - coin] != Integer.MAX_VALUE && dp[x - coin] + 1 < dp[x]) {
                        dp[x] = dp[x - coin] + 1;
                        chosen[x] = coin;
                    }
                }
            }

            if (dp[amount] == Integer.MAX_VALUE) {
                service.submitData(studentCode, qCode, "-1");
                return;
            }

            List<Integer> used = new ArrayList<>();
            int cur = amount;
            while (cur > 0) {
                int c = chosen[cur];
                used.add(c);
                cur -= c;
            }
            used.sort(Collections.reverseOrder());

            List<String> coinStrs = new ArrayList<>();
            for (int c : used) {
                coinStrs.add(String.valueOf(c));
            }

            // c. Gui chuoi "so_luong; c1,c2,..." ve server
            String result = dp[amount] + "; " + String.join(",", coinStrs);
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
