import RMI.ByteService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_8 {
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

            // b. Phan chia chan truoc - le sau, giu nguyen thu tu xuat hien trong tung nhom
            byte[] result = new byte[data.length];
            int idx = 0;
            for (byte b : data) {
                if ((b & 1) == 0) {
                    result[idx++] = b;
                }
            }
            for (byte b : data) {
                if ((b & 1) != 0) {
                    result[idx++] = b;
                }
            }

            // c. Gui mang da phan chia ve server
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
