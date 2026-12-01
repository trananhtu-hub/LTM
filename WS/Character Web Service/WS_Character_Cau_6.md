import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_6 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan mang chuoi tu server
            List<String> words = port.requestStringArray(studentCode, qCode);
            if (words == null || words.isEmpty()) {
                return;
            }

            // b. Tim tu dai nhat va ngan nhat (uu tien tu xuat hien dau tien)
            String longest = words.get(0);
            String shortest = words.get(0);
            for (String word : words) {
                if (word.length() > longest.length()) {
                    longest = word;
                }
                if (word.length() < shortest.length()) {
                    shortest = word;
                }
            }

            // c-d. Gui chuoi "Longest;Shortest" ve server
            port.submitCharacterString(studentCode, qCode, longest + ";" + shortest);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
