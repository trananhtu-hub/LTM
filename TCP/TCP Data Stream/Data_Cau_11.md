import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.IOException;
import java.net.Socket;
import java.util.Locale;
import java.util.Map;
import java.util.TreeMap;

public class Data_Cau_11 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2207;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try (Socket socket = new Socket(serverHost, serverPort)) {
            socket.setSoTimeout(5000);
            DataInputStream dis = new DataInputStream(socket.getInputStream());
            DataOutputStream dos = new DataOutputStream(socket.getOutputStream());

            // a. Gui studentCode;qCode bang writeUTF
            dos.writeUTF(studentCode + ";" + qCode);
            dos.flush();

            // b. Nhan so nguyen n va n ban ghi (category, amount, quantity)
            int n = dis.readInt();
            double totalRevenue = 0.0;
            Map<String, Double> revenueByCategory = new TreeMap<>();

            // c. Tinh doanh thu tung ban ghi, cong tong doanh thu va tim category lon nhat
            for (int i = 0; i < n; i++) {
                String category = dis.readUTF();
                double amount = dis.readDouble();
                int quantity = dis.readInt();

                double revenue = amount * quantity;
                totalRevenue += revenue;
                revenueByCategory.put(category, revenueByCategory.getOrDefault(category, 0.0) + revenue);
            }

            // TreeMap da sap xep key tang dan theo tu dien -> khi bang nhau tu dong giu category nho hon
            String bestCategory = "";
            double maxCategoryRevenue = Double.NEGATIVE_INFINITY;
            for (Map.Entry<String, Double> entry : revenueByCategory.entrySet()) {
                if (bestCategory.isEmpty() || entry.getValue() > maxCategoryRevenue + 1e-9) {
                    maxCategoryRevenue = entry.getValue();
                    bestCategory = entry.getKey();
                }
            }

            // d. Gui ket qua theo dinh dang category=<category>;total=<tong>;records=<n>
            String result = String.format(
                    Locale.US,
                    "category=%s;total=%.2f;records=%d",
                    bestCategory,
                    totalRevenue,
                    n);
            dos.writeUTF(result);
            dos.flush();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
