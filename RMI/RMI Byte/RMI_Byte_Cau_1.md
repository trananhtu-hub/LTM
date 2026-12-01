import RMI.ByteService;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_1 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ByteService service = (ByteService) registry.lookup("RMIByteService");

            // a. Nhan mang byte tu server
            byte[] data = service.requestData(studentCode, qCode);
            if (data == null) {
                return;
            }

            // b. Ma hoa XOR voi khoa "PTIT" lap lai theo do dai du lieu
            byte[] key = "PTIT".getBytes(StandardCharsets.US_ASCII);
            byte[] encoded = new byte[data.length];
            for (int i = 0; i < data.length; i++) {
                encoded[i] = (byte) (data[i] ^ key[i % key.length]);
            }

            // c. Gui du lieu da ma hoa ve server
            service.submitData(studentCode, qCode, encoded);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
