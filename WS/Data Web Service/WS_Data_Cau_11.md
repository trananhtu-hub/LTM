import java.util.ArrayList;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_11 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "6OnzoJEv";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan mang so nguyen tu server
            List<Integer> numbers = port.getData(studentCode, qCode);
            if (numbers == null || numbers.isEmpty()) {
                return;
            }

            // b. Sap xep sao cho ghep chuoi tao ra so lon nhat
            List<String> strs = new ArrayList<>(numbers.size());
            for (int num : numbers) {
                strs.add(String.valueOf(num));
            }
            strs.sort((a, b) -> (b + a).compareTo(a + b));

            StringBuilder largest = new StringBuilder();
            if ("0".equals(strs.get(0))) {
                largest.append("0");
            } else {
                for (String s : strs) {
                    largest.append(s);
                }
            }

            // c. Gui chuoi so lon nhat ve server
            port.submitDataString(studentCode, qCode, largest.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
