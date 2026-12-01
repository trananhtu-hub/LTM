import java.math.BigDecimal;
import java.util.Arrays;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_9 {
    private static long gcd(long a, long b) {
        a = Math.abs(a);
        b = Math.abs(b);
        while (b != 0) {
            long tmp = a % b;
            a = b;
            b = tmp;
        }
        return a == 0 ? 1 : a;
    }

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan so thap phan (double) tu server
            double value = port.getDataDouble(studentCode, qCode);

            // b. Chuyen doi sang phan so toi gian [tu so, mau so]
            BigDecimal bd = BigDecimal.valueOf(value);
            int scale = Math.max(0, bd.scale());
            long denominator = 1;
            long numerator;
            if (scale <= 9) {
                for (int i = 0; i < scale; i++) {
                    denominator *= 10;
                }
                numerator = bd.movePointRight(scale).longValue();
            } else {
                // Fallback neu so co nhieu chu so thap phan
                denominator = 1_000_000L;
                numerator = Math.round(value * denominator);
            }

            long g = gcd(numerator, denominator);
            int numReduced = (int) (numerator / g);
            int denReduced = (int) (denominator / g);

            // c. Gui [tu so, mau so] ve server
            port.submitDataIntArray(studentCode, qCode, Arrays.asList(numReduced, denReduced));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
