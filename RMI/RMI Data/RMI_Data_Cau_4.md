import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Data_Cau_4 {
    private static void generateCombinations(
            int[] nums, int k, int start, List<Integer> current, List<List<Integer>> result) {
        if (current.size() == k) {
            result.add(new ArrayList<>(current));
            return;
        }
        for (int i = start; i <= nums.length - (k - current.size()); i++) {
            current.add(nums[i]);
            generateCombinations(nums, k, i + 1, current, result);
            current.remove(current.size() - 1);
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

            String[] tokens = parts[0].trim().split(",");
            int[] nums = new int[tokens.length];
            for (int i = 0; i < tokens.length; i++) {
                nums[i] = Integer.parseInt(tokens[i].trim());
            }
            int k = Integer.parseInt(parts[1].trim());

            // b. Sinh tat ca to hop kich thuoc K
            List<List<Integer>> combinations = new ArrayList<>();
            if (k >= 0 && k <= nums.length) {
                generateCombinations(nums, k, 0, new ArrayList<>(), combinations);
            }

            // c. Gui chuoi chua danh sach to hop ve server (neu server yeu cau List, truyen combinations)
            service.submitData(studentCode, qCode, combinations.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
