import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_2 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            DataService service = new DataService();
            SoapDataService port = service.getSoapDataServicePort();

            // a. Nhan mang so nguyen, phan tu dau tien la K
            List<Integer> numbers = port.getData(studentCode, qCode);
            if (numbers == null || numbers.size() < 2) {
                return;
            }

            int k = numbers.get(0);
            List<Integer> remaining = new ArrayList<>(numbers.subList(1, numbers.size()));
            if (k < 1 || k > remaining.size()) {
                return;
            }

            // b. Tim phan tu lon thu K va nho thu K trong cac phan tu con lai
            Collections.sort(remaining);
            int kthLargest = remaining.get(remaining.size() - k);
            int kthSmallest = remaining.get(k - 1);

            // c. Gui [lon thu K, nho thu K] ve server
            port.submitDataIntArray(studentCode, qCode, Arrays.asList(kthLargest, kthSmallest));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
