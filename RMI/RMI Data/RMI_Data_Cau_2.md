import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Arrays;

public class RMI_Data_Cau_2 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan chuoi "mang; K" tu server
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }
            String input = raw.toString().trim();
            String[] parts = input.split(";");
            if (parts.length < 2) {
                return;
            }

            String[] numTokens = parts[0].trim().split(",");
            int[] nums = new int[numTokens.length];
            for (int i = 0; i < numTokens.length; i++) {
                nums[i] = Integer.parseInt(numTokens[i].trim());
            }
            int k = Integer.parseInt(parts[1].trim());
            if (k < 1 || k > nums.length) {
                return;
            }

            // b. Tim phan tu lon thu K
            Arrays.sort(nums);
            int kthLargest = nums[nums.length - k];

            // c. Gui ket qua phan tu lon thu K ve server
            service.submitData(studentCode, qCode, Integer.valueOf(kthLargest));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
