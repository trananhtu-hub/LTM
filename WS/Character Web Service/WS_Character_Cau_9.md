import java.util.Comparator;
import java.util.List;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_9 {
    private static int countVowels(String word) {
        int count = 0;
        for (int i = 0; i < word.length(); i++) {
            char c = Character.toLowerCase(word.charAt(i));
            if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
                count++;
            }
        }
        return count;
    }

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

            // b. Sap xep tang dan theo so luong nguyen am (List.sort la TimSort on dinh, giu thu tu ban dau khi bang nhau)
            words.sort(Comparator.comparingInt(WS_Character_Cau_9::countVowels));

            // c. Gui mang chuoi da sap xep ve server
            port.submitCharacterStringArray(studentCode, qCode, words);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
