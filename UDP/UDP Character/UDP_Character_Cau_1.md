import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class UDP_Character_Cau_1 {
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
            if (data.isEmpty()) {
                return;
            }

            // c. Tim ky tu xuat hien nhieu nhat va cac vi tri xuat hien (1-based, co dau ',' o cuoi nhu vi du)
            Map<Character, List<Integer>> positionsByChar = new LinkedHashMap<>();
            for (int i = 0; i < data.length(); i++) {
                char c = data.charAt(i);
                positionsByChar.computeIfAbsent(c, k -> new ArrayList<>()).add(i + 1);
            }

            char mostFrequentChar = 0;
            List<Integer> bestPositions = null;
            for (Map.Entry<Character, List<Integer>> entry : positionsByChar.entrySet()) {
                if (bestPositions == null || entry.getValue().size() > bestPositions.size()) {
                    mostFrequentChar = entry.getKey();
                    bestPositions = entry.getValue();
                }
            }

            StringBuilder posBuilder = new StringBuilder();
            for (int pos : bestPositions) {
                posBuilder.append(pos).append(",");
            }

            String response = requestId + ";" + mostFrequentChar + ":" + posBuilder;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
