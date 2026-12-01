import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_3 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi "Khoa XOR;Chuoi dau vao"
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

            // b. Ma hoa XOR tung ky tu voi khoa lap lai
            StringBuilder encoded = new StringBuilder();
            for (int i = 0; i < text.length(); i++) {
                char xorChar = (char) (text.charAt(i) ^ key.charAt(i % key.length()));
                encoded.append(xorChar);
            }

            // c. Gui chuoi da ma hoa ve server
            service.submitCharacter(studentCode, qCode, encoded.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
