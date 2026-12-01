import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Data_Cau_10 {
    private static void reverse(int[] arr, int left, int right) {
        while (left < right) {
            int tmp = arr[left];
            arr[left] = arr[right];
            arr[right] = tmp;
            left++;
            right--;
        }
    }

    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan chuoi cac so nguyen tu server
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }
            String input = raw.toString().trim();
            if (input.isEmpty()) {
                return;
            }

            String[] tokens = input.split(",");
            int[] nums = new int[tokens.length];
            for (int i = 0; i < tokens.length; i++) {
                nums[i] = Integer.parseInt(tokens[i].trim());
            }

            // b. Sinh hoan vi ke tiep theo thu tu tu dien (neu lon nhat thi quay ve nho nhat)
            int i = nums.length - 2;
            while (i >= 0 && nums[i] >= nums[i + 1]) {
                i--;
            }
            if (i >= 0) {
                int j = nums.length - 1;
                while (nums[j] <= nums[i]) {
                    j--;
                }
                int tmp = nums[i];
                nums[i] = nums[j];
                nums[j] = tmp;
            }
            reverse(nums, i + 1, nums.length - 1);

            String separator = input.contains(", ") ? ", " : ",";
            StringBuilder sb = new StringBuilder();
            for (int k = 0; k < nums.length; k++) {
                if (k > 0) {
                    sb.append(separator);
                }
                sb.append(nums[k]);
            }

            // c. Gui chuoi hoan vi ke tiep ve server
            service.submitData(studentCode, qCode, sb.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
