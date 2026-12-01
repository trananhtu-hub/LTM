import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_7 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi so thap phan tu server
            String input = service.requestCharacter(studentCode, qCode);
            if (input == null) {
                return;
            }
            int num = Integer.parseInt(input.trim());

            // b. Chuyen doi so thap phan thanh chuoi so La Ma
            int[] values = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
            String[] symbols = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

            StringBuilder roman = new StringBuilder();
            for (int i = 0; i < values.length; i++) {
                while (num >= values[i]) {
                    roman.append(symbols[i]);
                    num -= values[i];
                }
            }

            // c. Gui chuoi so La Ma ve server
            service.submitCharacter(studentCode, qCode, roman.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
