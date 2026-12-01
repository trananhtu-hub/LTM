import java.util.ArrayList;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_7 {
    private static String primeFactorsString(int n) {
        if (n < 2) {
            return String.valueOf(n);
        }
        List<String> factors = new ArrayList<>();
        int temp = n;
        for (int d = 2; (long) d * d <= temp; d++) {
            while (temp % d == 0) {
                factors.add(String.valueOf(d));
                temp /= d;
            }
        }
        if (temp > 1) {
            factors.add(String.valueOf(temp));
        }
        return String.join(", ", factors);
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan mang so nguyen tu server
            List<Integer> numbers = port.getData(studentCode, qCode);
            if (numbers == null) {
                return;
            }

            // b. Phan tich tung so nguyen thanh thua so nguyen to
            List<String> result = new ArrayList<>(numbers.size());
            for (int num : numbers) {
                result.add(primeFactorsString(num));
            }

            // c. Gui mang ket qua ve server (neu WSDL dung IntArray, chuyen moi danh sach thua so thanh IntArray)
            port.submitDataStringArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
