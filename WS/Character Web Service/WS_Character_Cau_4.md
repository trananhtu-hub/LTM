import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_4 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan chuoi tu server
            String input = port.requestString(studentCode, qCode);
            if (input == null) {
                return;
            }

            // b. Chi giu lai ky tu chu cai, sau do dao nguoc
            StringBuilder lettersOnly = new StringBuilder();
            for (int i = 0; i < input.length(); i++) {
                char c = input.charAt(i);
                if (Character.isLetter(c)) {
                    lettersOnly.append(c);
                }
            }
            String reversed = lettersOnly.reverse().toString();

            // c. Gui chuoi da xu ly ve server
            port.submitCharacterString(studentCode, qCode, reversed);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
