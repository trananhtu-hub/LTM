import java.util.Arrays;
import vn.medianews.character.CharacterService;
import vn.medianews.character.SoapCharacterService;

public class WS_Character_Cau_3 {
    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            CharacterService service = new CharacterService();
            SoapCharacterService port = service.getSoapCharacterServicePort();

            // a. Nhan chuoi tu server (phan tach bang dau cach hoac gach duoi)
            String input = port.requestString(studentCode, qCode);
            if (input == null) {
                return;
            }

            String[] rawWords = input.trim().split("[\\s_]+");
            StringBuilder pascalCase = new StringBuilder();
            StringBuilder camelCase = new StringBuilder();
            StringBuilder snakeCase = new StringBuilder();

            // b. Chuyen doi sang PascalCase, camelCase, snake_case
            for (String raw : rawWords) {
                if (raw.isEmpty()) {
                    continue;
                }
                String lower = raw.toLowerCase();
                String capitalized = Character.toUpperCase(lower.charAt(0)) + lower.substring(1);

                pascalCase.append(capitalized);
                if (camelCase.length() == 0) {
                    camelCase.append(lower);
                } else {
                    camelCase.append(capitalized);
                }
                if (snakeCase.length() > 0) {
                    snakeCase.append("_");
                }
                snakeCase.append(lower);
            }

            // c. Gui [PascalCase, camelCase, snake_case] ve server
            port.submitCharacterStringArray(
                    studentCode,
                    qCode,
                    Arrays.asList(pascalCase.toString(), camelCase.toString(), snakeCase.toString()));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
