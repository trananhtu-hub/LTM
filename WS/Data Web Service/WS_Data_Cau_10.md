import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_10 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan so thap phan (double) tu server
            double value = port.getDataDouble(studentCode, qCode);
            int n = Math.abs((int) value);

            // b. Liet ke tat ca uoc so cua phan nguyen theo thu tu tang dan
            List<Integer> divisors = new ArrayList<>();
            for (int i = 1; i * i <= n; i++) {
                if (n % i == 0) {
                    divisors.add(i);
                    if (i * i != n) {
                        divisors.add(n / i);
                    }
                }
            }
            Collections.sort(divisors);

            List<Integer> result = new ArrayList<>(divisors.size() + 1);
            result.add(divisors.size());
            result.addAll(divisors);

            // c. Gui [so luong uoc, uoc1, uoc2, ...] ve server
            port.submitDataIntArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
