import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_3 {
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

            // b. Dem so lan xuat hien cua tung phan tu theo thu tu xuat hien dau tien
            Map<Integer, Integer> counts = new LinkedHashMap<>();
            for (int num : numbers) {
                counts.put(num, counts.getOrDefault(num, 0) + 1);
            }

            List<String> result = new ArrayList<>();
            for (Map.Entry<Integer, Integer> entry : counts.entrySet()) {
                result.add(entry.getKey() + ", " + entry.getValue());
            }

            // c. Gui danh sach cap [phan tu, tan suat] ve server (neu WSDL dung IntArray, map moi cap sang IntArray)
            port.submitDataStringArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
