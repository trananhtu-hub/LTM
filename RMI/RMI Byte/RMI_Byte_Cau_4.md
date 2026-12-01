import RMI.ByteService;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Base64;

public class RMI_Byte_Cau_4 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ByteService service = (ByteService) registry.lookup("RMIByteService");

            // a. Nhan mang byte chua chuoi Base64
            byte[] data = service.requestData(studentCode, qCode);
            if (data == null) {
                return;
            }

            // b. Giai ma Base64 ve mang byte goc
            String base64Str = new String(data, StandardCharsets.UTF_8).trim();
            byte[] decoded = Base64.getDecoder().decode(base64Str);

            // c. Gui mang byte goc da giai ma ve server
            service.submitData(studentCode, qCode, decoded);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
