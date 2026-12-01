import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.ArrayList;
import java.util.List;

public class RMI_Character_Cau_9 {
    private static List<String> splitTopLevel(String body, char delimiter) {
        List<String> items = new ArrayList<>();
        StringBuilder current = new StringBuilder();
        boolean inString = false;
        boolean escaped = false;
        int depth = 0;

        for (int i = 0; i < body.length(); i++) {
            char c = body.charAt(i);
            if (escaped) {
                current.append(c);
                escaped = false;
                continue;
            }
            if (inString) {
                current.append(c);
                if (c == '\\') {
                    escaped = true;
                } else if (c == '"') {
                    inString = false;
                }
                continue;
            }
            if (c == '"') {
                inString = true;
                current.append(c);
            } else if (c == '{' || c == '[') {
                depth++;
                current.append(c);
            } else if (c == '}' || c == ']') {
                depth--;
                current.append(c);
            } else if (c == delimiter && depth == 0) {
                items.add(current.toString().trim());
                current.setLength(0);
            } else {
                current.append(c);
            }
        }
        String tail = current.toString().trim();
        if (!tail.isEmpty()) {
            items.add(tail);
        }
        return items;
    }

    private static int findTopLevelColon(String entry) {
        boolean inString = false;
        boolean escaped = false;
        int depth = 0;
        for (int i = 0; i < entry.length(); i++) {
            char c = entry.charAt(i);
            if (escaped) {
                escaped = false;
                continue;
            }
            if (inString) {
                if (c == '\\') {
                    escaped = true;
                } else if (c == '"') {
                    inString = false;
                }
                continue;
            }
            if (c == '"') {
                inString = true;
            } else if (c == '{' || c == '[') {
                depth++;
            } else if (c == '}' || c == ']') {
                depth--;
            } else if (c == ':' && depth == 0) {
                return i;
            }
        }
        return -1;
    }

    private static String unquote(String token) {
        String s = token.trim();
        if (s.length() >= 2 && s.startsWith("\"") && s.endsWith("\"")) {
            return s.substring(1, s.length() - 1).replace("\\\"", "\"").replace("\\\\", "\\");
        }
        return s;
    }

    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi JSON tu server
            String json = service.requestCharacter(studentCode, qCode);
            if (json == null) {
                return;
            }
            String trimmed = json.trim();
            if (trimmed.startsWith("{") && trimmed.endsWith("}")) {
                trimmed = trimmed.substring(1, trimmed.length() - 1).trim();
            }

            // b. Trich xuat cac cap key: value theo vi tri chan va le
            List<String> entries = splitTopLevel(trimmed, ',');
            List<String> evenPairs = new ArrayList<>();
            List<String> oddPairs = new ArrayList<>();

            for (int i = 0; i < entries.size(); i++) {
                String entry = entries.get(i);
                int colonIdx = findTopLevelColon(entry);
                if (colonIdx == -1) {
                    continue;
                }
                String key = unquote(entry.substring(0, colonIdx));
                String value = unquote(entry.substring(colonIdx + 1));
                String formatted = key + ": " + value;
                if (i % 2 == 0) {
                    evenPairs.add(formatted);
                } else {
                    oddPairs.add(formatted);
                }
            }

            // c. Noi hai chuoi phan tach boi "; "
            String result = String.join(", ", evenPairs) + "; " + String.join(", ", oddPairs);
            service.submitCharacter(studentCode, qCode, result);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
