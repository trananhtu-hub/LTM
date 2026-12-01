import java.util.Collections;
import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_2 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan mang ky tu (JAX-WS anh xa char[] -> List<Integer>)
            List<Integer> chars = port.requestCharacter(studentCode, qCode);
            if (chars == null || chars.isEmpty()) {
                return;
            }

            // b. Theo de: "xoay vong phai so lan bang kich thuoc mang"
            // (Collections.rotate(chars, chars.size()))
            // Luu y: vi du ['a','b','c','d'] -> ['b','c','d','a'] tuong ung xoay trai 1
            // buoc: Collections.rotate(chars, -1)
            Collections.rotate(chars, chars.size());

            // c. Gui mang ky tu da xoay vong ve server
            port.submitCharacterCharArray(studentCode, qCode, chars);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
