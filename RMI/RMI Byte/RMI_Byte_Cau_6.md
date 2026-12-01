import RMI.ByteService;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_6 {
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

            // b. Chuyen doi moi byte thanh chuoi bat phan 3 chu so
            StringBuilder octalBuilder = new StringBuilder(data.length * 3);
            for (byte b : data) {
                octalBuilder.append(String.format("%03o", b & 0xFF));
            }

            // c. Chuyen chuoi octal thanh mang byte ASCII va gui ve server
            byte[] result = octalBuilder.toString().getBytes(StandardCharsets.US_ASCII);
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
