import RMI.ByteService;
import java.io.ByteArrayOutputStream;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Byte_Cau_3 {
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
            if (data == null || data.length == 0) {
                return;
            }

            // b. Nen du lieu theo thuat toan Run-Length Encoding (RLE): cap (byte, so lan lap)
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            int i = 0;
            while (i < data.length) {
                byte current = data[i];
                int count = 1;
                while (i + count < data.length && data[i + count] == current && count < 255) {
                    count++;
                }
                baos.write(current);
                baos.write(count);
                i += count;
            }

            // c. Gui mang da nen RLE ve server
            service.submitData(studentCode, qCode, baos.toByteArray());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
