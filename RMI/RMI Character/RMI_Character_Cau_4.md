import RMI.CharacterService;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
import java.util.Base64;

public class RMI_Character_Cau_4 {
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

            // b. Ma hoa Base64
            String encoded = Base64.getEncoder().encodeToString(input.getBytes(StandardCharsets.UTF_8));

            // c. Gui chuoi Base64 ve server
            service.submitCharacter(studentCode, qCode, encoded);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
