import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;

public class UDP_Byte_Cau_4 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2207;
        String studentCode = "B22DCCN749";
        String qCode = "KjUC3fb9";

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan "requestId;n;A1,A2,...,Am" (cac gia tri co the trung nhau)
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);
            String received = new String(
                    receivePacket.getData(),
                    receivePacket.getOffset(),
                    receivePacket.getLength(),
                    StandardCharsets.UTF_8).trim();

            String[] parts = received.split(";", -1);
            if (parts.length < 2) {
                return;
            }
            String requestId = parts[0].trim();
            int n = Integer.parseInt(parts[1].trim());

            boolean[] present = new boolean[n + 1];
            if (parts.length >= 3 && !parts[2].trim().isEmpty()) {
                for (String token : parts[2].trim().split(",")) {
                    String trimmed = token.trim();
                    if (!trimmed.isEmpty()) {
                        int val = Integer.parseInt(trimmed);
                        if (val >= 1 && val <= n) {
                            present[val] = true;
                        }
                    }
                }
            }

            // c. Tim cac gia tri con thieu va gui len server
            List<String> missing = new ArrayList<>();
            for (int i = 1; i <= n; i++) {
                if (!present[i]) {
                    missing.add(String.valueOf(i));
                }
            }

            String response = requestId + ";" + String.join(",", missing);
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
