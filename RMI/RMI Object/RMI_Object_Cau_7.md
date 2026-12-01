import RMI.ObjectService;
import RMI.Ticket;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_7 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Ticket
            Ticket ticket = (Ticket) service.requestObject(studentCode, qCode);
            if (ticket == null) {
                return;
            }

            // b. Tao ticketCode: [Chu cai dau & cuoi eventName][MMdd][maxDigitKhongCo][minDigitKhongCo]
            String eventName = ticket.getEventName() == null ? "" : ticket.getEventName().trim();
            String nameCode = "";
            if (!eventName.isEmpty()) {
                char firstChar = Character.toUpperCase(eventName.charAt(0));
                char lastChar = Character.toUpperCase(eventName.charAt(eventName.length() - 1));
                nameCode = "" + firstChar + lastChar;
            }

            String saleDate = ticket.getSaleDate() == null ? "" : ticket.getSaleDate().trim();
            String mmdd = "";
            String[] dateParts = saleDate.split("[/-]");
            if (dateParts.length == 3) {
                if (dateParts[0].length() == 4) {
                    // yyyy-MM-dd
                    mmdd = dateParts[1] + dateParts[2];
                } else {
                    // dd/MM/yyyy
                    mmdd = dateParts[1] + dateParts[0];
                }
            }

            boolean[] seenDigit = new boolean[10];
            for (int i = 0; i < saleDate.length(); i++) {
                char c = saleDate.charAt(i);
                if (Character.isDigit(c)) {
                    seenDigit[c - '0'] = true;
                }
            }

            int maxMissing = -1;
            int minMissing = -1;
            for (int d = 9; d >= 0; d--) {
                if (!seenDigit[d]) {
                    maxMissing = d;
                    break;
                }
            }
            for (int d = 0; d <= 9; d++) {
                if (!seenDigit[d]) {
                    minMissing = d;
                    break;
                }
            }

            String missingDigits = (maxMissing != -1 && minMissing != -1)
                    ? ("" + maxMissing + minMissing)
                    : "";

            // c-d. Cap nhat ticketCode va gui ve server
            ticket.setTicketCode(nameCode + mmdd + missingDigits);
            service.submitObject(studentCode, qCode, ticket);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
