import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class UDP_Character_Cau_7 {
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

            // c. Dem tan suat va sap xep giam dan theo tan suat, trung tan suat thi tang dan theo ky tu
            Map<Character, Integer> counts = new HashMap<>();
            for (int i = 0; i < data.length(); i++) {
                char c = data.charAt(i);
                counts.put(c, counts.getOrDefault(c, 0) + 1);
            }

            List<Map.Entry<Character, Integer>> entries = new ArrayList<>(counts.entrySet());
            entries.sort((e1, e2) -> {
                int freqCmp = Integer.compare(e2.getValue(), e1.getValue());
                if (freqCmp != 0) {
                    return freqCmp;
                }
                return Character.compare(e1.getKey(), e2.getKey());
            });

            List<String> formatted = new ArrayList<>();
            for (Map.Entry<Character, Integer> entry : entries) {
                formatted.add(entry.getKey() + ":" + entry.getValue());
            }

            String response = requestId + ";" + String.join(",", formatted);
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
