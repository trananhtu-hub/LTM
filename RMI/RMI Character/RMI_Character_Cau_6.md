import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_6 {
    private static int romanValue(char c) {
        switch (Character.toUpperCase(c)) {
            case 'I':
                return 1;
            case 'V':
                return 5;
            case 'X':
                return 10;
            case 'L':
                return 50;
            case 'C':
                return 100;
            case 'D':
                return 500;
            case 'M':
                return 1000;
            default:
                return 0;
        }
    }

    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi so La Ma tu server
            String roman = service.requestCharacter(studentCode, qCode);
            if (roman == null) {
                return;
            }
            roman = roman.trim();

            // b. Chuyen chuoi so La Ma thanh so thap phan
            int total = 0;
            for (int i = 0; i < roman.length(); i++) {
                int current = romanValue(roman.charAt(i));
                int next = (i + 1 < roman.length()) ? romanValue(roman.charAt(i + 1)) : 0;
                if (current < next) {
                    total -= current;
                } else {
                    total += current;
                }
            }

            // c. Gui so thap phan ve server
            service.submitCharacter(studentCode, qCode, String.valueOf(total));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
