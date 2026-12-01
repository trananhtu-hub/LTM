import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UDP_Byte_Cau_5 {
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

            // b. Nhan "requestId;a1,a2,...,a50"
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
            String[] tokens = split[1].trim().split(",");

            // c. Tim max va min
            long max = Long.MIN_VALUE;
            long min = Long.MAX_VALUE;
            boolean hasNumber = false;
            for (String token : tokens) {
                String trimmed = token.trim();
                if (!trimmed.isEmpty()) {
                    long val = Long.parseLong(trimmed);
                    if (!hasNumber) {
                        max = val;
                        min = val;
                        hasNumber = true;
                    } else {
                        if (val > max) {
                            max = val;
                        }
                        if (val < min) {
                            min = val;
                        }
                    }
                }
            }
            if (!hasNumber) {
                return;
            }

            String response = requestId + ";" + max + "," + min;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
