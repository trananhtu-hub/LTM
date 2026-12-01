import java.util.Comparator;
import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_7 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan mang chuoi tu server
            List<String> words = port.requestStringArray(studentCode, qCode);
            if (words == null) {
                return;
            }

            // b. Sap xep tang dan theo do dai tu
            words.sort(Comparator.comparingInt(String::length));

            // c. Gui mang chuoi da sap xep ve server
            port.submitCharacterStringArray(studentCode, qCode, words);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
