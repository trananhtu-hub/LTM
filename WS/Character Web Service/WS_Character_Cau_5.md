import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_5 {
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

            // b. Tim tu dai nhat va ngan nhat (uu tien tu xuat hien dau tien)
            String[] words = input.trim().split("\\s+");
            if (words.length == 0 || (words.length == 1 && words[0].isEmpty())) {
                return;
            }

            String longest = words[0];
            String shortest = words[0];
            for (String word : words) {
                if (word.length() > longest.length()) {
                    longest = word;
                }
                if (word.length() < shortest.length()) {
                    shortest = word;
                }
            }

            // c-d. Gui chuoi "[tu lon nhat]; [tu nho nhat]" ve server
            port.submitCharacterString(studentCode, qCode, longest + "; " + shortest);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
