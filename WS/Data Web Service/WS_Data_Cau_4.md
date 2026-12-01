import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import vn.medianews.data.DataService;
import vn.medianews.data.SoapDataService;

public class WS_Data_Cau_4 {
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

            // b. Xoa tat ca phan tu trung lap, giu lai lan xuat hien dau tien
            Set<Integer> unique = new LinkedHashSet<>(numbers);
            List<Integer> result = new ArrayList<>(unique);

            // c. Gui mang ket qua ve server
            port.submitDataIntArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
