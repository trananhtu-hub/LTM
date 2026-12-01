import RMI.ByteService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_2 {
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

            // b. Ma hoa Caesar voi do dich bang so ky tu ASCII trong mang du lieu
            int shift = 0;
            for (byte b : data) {
                if ((b & 0xFF) < 128) {
                    shift++;
                }
            }

            byte[] encoded = new byte[data.length];
            for (int i = 0; i < data.length; i++) {
                encoded[i] = (byte) (data[i] + shift);
            }

            // c. Gui ket qua ve server
            service.submitData(studentCode, qCode, encoded);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
