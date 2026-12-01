import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UDP_Byte_Cau_6 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2207;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan "requestId;strEncode;s"
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);
            String received = new String(
                    receivePacket.getData(),
                    receivePacket.getOffset(),
                    receivePacket.getLength(),
                    StandardCharsets.UTF_8).trim();

            int firstSep = received.indexOf(';');
            int lastSep = received.lastIndexOf(';');
            if (firstSep == -1 || firstSep == lastSep) {
                return;
            }
            String requestId = received.substring(0, firstSep).trim();
            String strEncode = received.substring(firstSep + 1, lastSep);
            int s = Integer.parseInt(received.substring(lastSep + 1).trim());

            // c. Theo de: "de giai ma ... voi s = 3 thi 'A' -> 'D'" (dich +s)
            // Neu server ma hoa theo chieu +s va yeu cau giai ma -s, doi +shift thanh -shift
            int shift = ((s % 26) + 26) % 26;
            StringBuilder decoded = new StringBuilder();
            for (int i = 0; i < strEncode.length(); i++) {
                char c = strEncode.charAt(i);
                if (c >= 'A' && c <= 'Z') {
                    decoded.append((char) ('A' + (c - 'A' + shift) % 26));
                } else if (c >= 'a' && c <= 'z') {
                    decoded.append((char) ('a' + (c - 'a' + shift) % 26));
                } else {
                    decoded.append(c);
                }
            }

            String response = requestId + ";" + decoded;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
