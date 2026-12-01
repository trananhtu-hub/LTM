import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UDP_Character_Cau_4 {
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

            // b. Nhan "requestId;data"
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);
            String received = new String(
                    receivePacket.getData(),
                    receivePacket.getOffset(),
                    receivePacket.getLength(),
                    StandardCharsets.UTF_8).trim();

            String[] split = received.split(";", 2);
            if (split.length < 2) {
                return;
            }
            String requestId = split[0].trim();
            String data = split[1].trim();

            // c. Chuan hoa chuoi: chu cai dau moi tu in hoa, con lai in thuong
            StringBuilder normalized = new StringBuilder();
            if (!data.isEmpty()) {
                String[] words = data.split("\\s+");
                for (int i = 0; i < words.length; i++) {
                    if (i > 0) {
                        normalized.append(" ");
                    }
                    String word = words[i].toLowerCase();
                    normalized.append(Character.toUpperCase(word.charAt(0)))
                            .append(word.substring(1));
                }
            }

            String response = requestId + ";" + normalized;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
