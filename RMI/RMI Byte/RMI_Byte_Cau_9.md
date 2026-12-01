import RMI.ByteService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.LinkedHashMap;
import java.util.Map;

public class RMI_Byte_Cau_9 {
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

            // b. Tim phan tu co so lan xuat hien it nhat (uu tien phan tu xuat hien dau tien)
            Map<Byte, Integer> counts = new LinkedHashMap<>();
            for (byte b : data) {
                counts.put(b, counts.getOrDefault(b, 0) + 1);
            }

            byte minElement = 0;
            int minFreq = Integer.MAX_VALUE;
            for (Map.Entry<Byte, Integer> entry : counts.entrySet()) {
                if (entry.getValue() < minFreq) {
                    minFreq = entry.getValue();
                    minElement = entry.getKey();
                }
            }

            // c. Gui mang gom phan tu xuat hien it nhat va so lan xuat hien ve server
            byte[] result = new byte[]{minElement, (byte) minFreq};
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
