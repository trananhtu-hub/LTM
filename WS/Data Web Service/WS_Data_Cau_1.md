import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_1 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "4N9qISHO";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan mang so nguyen tu server
            List<Integer> numbers = port.getData(studentCode, qCode);
            if (numbers == null) {
                return;
            }

            // b. Tinh tong tat ca cac phan tu
            int sum = 0;
            for (int num : numbers) {
                sum += num;
            }

            // c. Gui ket qua tong ve server
            port.submitDataInt(studentCode, qCode, sum);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
