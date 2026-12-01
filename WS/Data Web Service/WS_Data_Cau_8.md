import java.util.ArrayList;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_8 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan mang so nguyen tu server
            List<Integer> numbers = port.getData(studentCode, qCode);
            if (numbers == null || numbers.isEmpty()) {
                return;
            }

            // b. Chuyen doi sang he 8 (octal) va he 16 (hex)
            List<String> result = new ArrayList<>();
            if (numbers.size() == 1) {
                int num = numbers.get(0);
                result.add(Integer.toOctalString(num));
                result.add(Integer.toHexString(num).toUpperCase());
            } else {
                for (int num : numbers) {
                    result.add(Integer.toOctalString(num) + "|" + Integer.toHexString(num).toUpperCase());
                }
            }

            // c. Gui mang chuoi ket qua ve server
            port.submitDataStringArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
