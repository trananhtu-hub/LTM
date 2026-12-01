import java.util.ArrayList;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_6 {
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

            // b. Chuyen doi tung so nguyen sang chuoi nhi phan
            List<String> binaries = new ArrayList<>(numbers.size());
            for (int num : numbers) {
                binaries.add(Integer.toBinaryString(num));
            }

            // c. Gui mang chuoi nhi phan ve server
            port.submitDataStringArray(studentCode, qCode, binaries);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
