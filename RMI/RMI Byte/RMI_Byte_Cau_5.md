import RMI.ByteService;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_5 {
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

            // b. Chuyen doi tung byte thanh 2 ky tu hex
            StringBuilder hexBuilder = new StringBuilder(data.length * 2);
            for (byte b : data) {
                hexBuilder.append(String.format("%02x", b & 0xFF));
            }

            // c. Gui mang byte cua chuoi hex ve server
            byte[] result = hexBuilder.toString().getBytes(StandardCharsets.US_ASCII);
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
