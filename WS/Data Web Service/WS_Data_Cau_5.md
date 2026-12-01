import java.util.ArrayList;
import java.util.List;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_5 {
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

            // b. Sap xep chan - le xen ke (chan dung dau), phan tu du noi o cuoi
            List<Integer> evens = new ArrayList<>();
            List<Integer> odds = new ArrayList<>();
            for (int num : numbers) {
                if (num % 2 == 0) {
                    evens.add(num);
                } else {
                    odds.add(num);
                }
            }

            List<Integer> alternated = new ArrayList<>(numbers.size());
            int i = 0;
            int j = 0;
            while (i < evens.size() && j < odds.size()) {
                alternated.add(evens.get(i++));
                alternated.add(odds.get(j++));
            }
            while (i < evens.size()) {
                alternated.add(evens.get(i++));
            }
            while (j < odds.size()) {
                alternated.add(odds.get(j++));
            }

            // c. Gui mang da sap xep ve server
            port.submitDataIntArray(studentCode, qCode, alternated);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
