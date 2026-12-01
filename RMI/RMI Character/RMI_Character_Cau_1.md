import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_1 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi ngau nhien tu server
            String input = service.requestCharacter(studentCode, qCode);
            if (input == null) {
                return;
            }

            // b. Dich Caesar voi do dich = length % 7
            // Neu server ma hoa +shift va yeu cau giai ma -shift, doi +shift thanh -shift + 26
            int shift = input.length() % 7;
            StringBuilder result = new StringBuilder();
            for (int i = 0; i < input.length(); i++) {
                char c = input.charAt(i);
                if (c >= 'a' && c <= 'z') {
                    result.append((char) ('a' + (c - 'a' + shift) % 26));
                } else if (c >= 'A' && c <= 'Z') {
                    result.append((char) ('A' + (c - 'A' + shift) % 26));
                } else {
                    result.append(c);
                }
            }

            // c. Gui chuoi da xu ly ve server
            service.submitCharacter(studentCode, qCode, result.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
