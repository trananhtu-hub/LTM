import RMI.CharacterService;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Character_Cau_5 {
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

            // b. Ma hoa URL (thay '+' bang '%20' theo chuan %20 nhu vi du "Hello%20World%21")
            String encoded = URLEncoder.encode(input, StandardCharsets.UTF_8.name())
                    .replace("+", "%20");

            // c. Gui chuoi da ma hoa URL ve server
            service.submitCharacter(studentCode, qCode, encoded);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
