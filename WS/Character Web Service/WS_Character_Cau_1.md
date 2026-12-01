import java.util.Collections;
import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_1 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan mang ky tu (JAX-WS anh xa char[] -> List<Integer>)
            List<Integer> chars = port.requestCharacter(studentCode, qCode);
            if (chars == null) {
                return;
            }

            // b. Sap xep mang ky tu theo thu tu tu dien
            Collections.sort(chars);

            // c. Gui mang ky tu da sap xep ve server
            port.submitCharacterCharArray(studentCode, qCode, chars);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
