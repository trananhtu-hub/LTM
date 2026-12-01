import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_8 {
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

            // b. Nhom cac tu theo so luong nguyen am, sap xep tu dien trong moi nhom
            Map<Integer, List<String>> groups = new TreeMap<>();
            for (String word : words) {
                int vowels = countVowels(word);
                groups.computeIfAbsent(vowels, k -> new ArrayList<>()).add(word);
            }

            List<String> result = new ArrayList<>();
            for (List<String> group : groups.values()) {
                Collections.sort(group);
                result.add(String.join(", ", group));
            }

            // c. Gui mang chuoi cac nhom ve server
            port.submitCharacterStringArray(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
