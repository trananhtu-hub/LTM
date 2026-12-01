import RMI.Event;
import RMI.ObjectService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_5 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Event
            Event event = (Event) service.requestObject(studentCode, qCode);
            if (event == null) {
                return;
            }

            // b. Tao eventCode: [L/M/S][Chu cai dau & cuoi eventName][ddMM]
            int attendance = event.getExpectedAttendance();
            String sizePrefix;
            if (attendance >= 1000) {
                sizePrefix = "L";
            } else if (attendance >= 500) {
                sizePrefix = "M";
            } else {
                sizePrefix = "S";
            }

            String eventName = event.getEventName() == null ? "" : event.getEventName().trim();
            String nameCode = "";
            if (!eventName.isEmpty()) {
                // Neu server lay chu cai dau cua tu cuoi (vi du "Charity Run" -> "CR"), doi charAt(length - 1) thanh words[words.length - 1].charAt(0)
                char firstChar = Character.toUpperCase(eventName.charAt(0));
                char lastChar = Character.toUpperCase(eventName.charAt(eventName.length() - 1));
                nameCode = "" + firstChar + lastChar;
            }

            String eventDate = event.getEventDate() == null ? "" : event.getEventDate().trim();
            String[] dateParts = eventDate.split("-");
            String dateCode = dateParts.length == 3 ? (dateParts[2] + dateParts[1]) : "";

            // c-d. Cap nhat eventCode va gui ve server
            event.setEventCode(sizePrefix + nameCode + dateCode);
            service.submitObject(studentCode, qCode, event);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
