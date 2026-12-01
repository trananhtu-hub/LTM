import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_2 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi "Tu khoa;Chuoi dau vao"
            String received = service.requestCharacter(studentCode, qCode);
            if (received == null) {
                return;
            }
            String[] parts = received.split(";", 2);
            if (parts.length < 2) {
                return;
            }
            String key = parts[0];
            String text = parts[1];
            if (key.isEmpty()) {
                return;
            }

            // b. Ma hoa Vigenere
            StringBuilder encoded = new StringBuilder();
            int keyIdx = 0;
            for (int i = 0; i < text.length(); i++) {
                char c = text.charAt(i);
                char kChar = Character.toUpperCase(key.charAt(keyIdx % key.length()));
                int shift = kChar - 'A';
                if (c >= 'A' && c <= 'Z') {
                    encoded.append((char) ('A' + (c - 'A' + shift) % 26));
                    keyIdx++;
                } else if (c >= 'a' && c <= 'z') {
                    encoded.append((char) ('a' + (c - 'a' + shift) % 26));
                    keyIdx++;
                } else {
                    encoded.append(c);
                }
            }

            // c. Gui chuoi da ma hoa ve server
            service.submitCharacter(studentCode, qCode, encoded.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
