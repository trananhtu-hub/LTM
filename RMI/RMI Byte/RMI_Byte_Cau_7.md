import RMI.ByteService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Arrays;

public class RMI_Byte_Cau_7 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ByteService service = (ByteService) registry.lookup("RMIByteService");

            // a. Nhan mang byte[] voi phan tu cuoi cung la K
            byte[] data = service.requestData(studentCode, qCode);
            if (data == null || data.length < 2) {
                return;
            }

            int k = data[data.length - 1] & 0xFF;
            if (k < 1 || k > data.length - 1) {
                return;
            }

            // b. Tim phan tu lon thu K trong phan mang truoc K
            int[] values = new int[data.length - 1];
            for (int i = 0; i < data.length - 1; i++) {
                values[i] = data[i] & 0xFF;
            }
            Arrays.sort(values);
            byte kthLargest = (byte) values[values.length - k];

            // c. Gui mang gom phan tu lon thu K va K ve server
            // (Neu de yeu cau gui kem vi tri 1-based thay cho K, tim vi tri cua kthLargest trong data)
            byte[] result = new byte[]{kthLargest, (byte) k};
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
