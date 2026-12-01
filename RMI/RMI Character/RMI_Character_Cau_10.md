import RMI.CharacterService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.LinkedHashMap;
import java.util.Map;

public class RMI_Character_Cau_10 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            CharacterService service = (CharacterService) registry.lookup("RMICharacterService");

            // a. Nhan chuoi dau vao tu server
            String input = service.requestCharacter(studentCode, qCode);
            if (input == null) {
                return;
            }

            // b. Dem tan suat ky tu theo thu tu xuat hien: <Ky tu><So lan>
            Map<Character, Integer> counts = new LinkedHashMap<>();
            for (int i = 0; i < input.length(); i++) {
                char c = input.charAt(i);
                counts.put(c, counts.getOrDefault(c, 0) + 1);
            }

            StringBuilder result = new StringBuilder();
            for (Map.Entry<Character, Integer> entry : counts.entrySet()) {
                result.append(entry.getKey()).append(entry.getValue());
            }

            // c. Gui chuoi ket qua ve server
            service.submitCharacter(studentCode, qCode, result.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
