import RMI.DataService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class RMI_Data_Cau_5 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            DataService service = (DataService) registry.lookup("RMIDataService");

            // a. Nhan chuoi tap hop cac so thuc tu server
            Object raw = service.requestData(studentCode, qCode);
            if (raw == null) {
                return;
            }
            String input = raw.toString().trim();
            List<Double> values = new ArrayList<>();
            for (String token : input.split(",")) {
                String trimmed = token.trim();
                if (!trimmed.isEmpty()) {
                    values.add(Double.parseDouble(trimmed));
                }
            }
            if (values.isEmpty()) {
                return;
            }

            // b. Tinh phuong sai (variance) va do lech chuan (standard deviation)
            double sum = 0.0;
            for (double v : values) {
                sum += v;
            }
            double mean = sum / values.size();

            double sqDiffSum = 0.0;
            for (double v : values) {
                double diff = v - mean;
                sqDiffSum += diff * diff;
            }
            double variance = sqDiffSum / values.size();
            double stdDev = Math.sqrt(variance);

            // c. Gui chuoi "variance : standard deviation" lam tron 2 chu so thap phan
            String result = String.format(Locale.US, "%.2f : %.2f", variance, stdDev);
            service.submitData(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
