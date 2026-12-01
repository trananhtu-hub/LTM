import RMI.ByteService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.LinkedHashMap;
import java.util.Map;

public class RMI_Byte_Cau_10 {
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

            // b. Tim phan tu co so lan xuat hien nhieu nhat (uu tien phan tu xuat hien dau tien)
            Map<Byte, Integer> counts = new LinkedHashMap<>();
            for (byte b : data) {
                counts.put(b, counts.getOrDefault(b, 0) + 1);
            }

            byte maxElement = 0;
            int maxFreq = -1;
            for (Map.Entry<Byte, Integer> entry : counts.entrySet()) {
                if (entry.getValue() > maxFreq) {
                    maxFreq = entry.getValue();
                    maxElement = entry.getKey();
                }
            }

            // c. Gui mang gom phan tu xuat hien nhieu nhat va tan suat xuat hien ve server
            byte[] result = new byte[]{maxElement, (byte) maxFreq};
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
