import java.util.Collections;
import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_10 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "aRBPH6Gd";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan danh sach ky tu (List<Integer>) tu server
            List<Integer> chars = port.requestCharacter(studentCode, qCode);
            if (chars == null || chars.isEmpty()) {
                return;
            }

            // b. Xoay vong phai theo gia tri ASCII cua ky tu dau tien
            int shift = chars.get(0);
            Collections.rotate(chars, shift);

            // c. Gui mang ky tu da xoay vong ve server
            port.submitCharacterCharArray(studentCode, qCode, chars);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
