import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.HashSet;
import java.util.Set;

public class UDP_Character_Cau_3 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2208;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan "requestId;str1;str2" (khong trim() khoang trang trong str1/str2)
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);
            String received = new String(
                    receivePacket.getData(),
                    receivePacket.getOffset(),
                    receivePacket.getLength(),
                    StandardCharsets.UTF_8).replaceAll("[\\r\\n]+$", "");

            String[] parts = received.split(";", 3);
            if (parts.length < 3) {
                return;
            }
            String requestId = parts[0].trim();
            String str1 = parts[1];
            String str2 = parts[2];

            // c. Loai bo cac ky tu trong str1 co xuat hien trong str2
            Set<Character> toRemove = new HashSet<>();
            for (int i = 0; i < str2.length(); i++) {
                toRemove.add(str2.charAt(i));
            }

            StringBuilder strOutput = new StringBuilder();
            for (int i = 0; i < str1.length(); i++) {
                char c = str1.charAt(i);
                if (!toRemove.contains(c)) {
                    strOutput.append(c);
                }
            }

            String response = requestId + ";" + strOutput;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
