import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.LinkedHashMap;
import java.util.Map;

public class RMI_Character_Cau_8 {
    private static String escapeJsonKey(char c) {
        if (c == '"') {
            return "\\\"";
        }
        if (c == '\\') {
            return "\\\\";
        }
        return String.valueOf(c);
    }

    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi van ban dau vao (giu nguyen khoang trang de dem ca ky tu ' ')
            String input = service.requestCharacter(studentCode, qCode);
            if (input == null) {
                return;
            }

            // b. Dem tan suat tung ky tu theo thu tu xuat hien
            Map<Character, Integer> counts = new LinkedHashMap<>();
            for (int i = 0; i < input.length(); i++) {
                char c = input.charAt(i);
                counts.put(c, counts.getOrDefault(c, 0) + 1);
            }

            StringBuilder result = new StringBuilder("{");
            int idx = 0;
            for (Map.Entry<Character, Integer> entry : counts.entrySet()) {
                if (idx > 0) {
                    result.append(", ");
                }
                result.append("\"").append(escapeJsonKey(entry.getKey())).append("\": ")
                        .append(entry.getValue());
                idx++;
            }
            result.append("}");

            // c. Gui ket qua ve server
            service.submitCharacter(studentCode, qCode, result.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
