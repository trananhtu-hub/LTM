import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class UDP_Byte_Cau_2 {
    private static class Part {
        final int position;
        final String text;

        Part(int position, String text) {
            this.position = position;
            this.text = text;
        }
    }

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

            // b. Nhan "requestId;string"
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
            String payload = split[1].trim();

            // c. Sap xep cac chuoi con theo vi tri va ghep lai
            List<Part> items = new ArrayList<>();
            if (!payload.isEmpty()) {
                for (String token : payload.split(",")) {
                    int colonIdx = token.lastIndexOf(':');
                    if (colonIdx != -1) {
                        String text = token.substring(0, colonIdx);
                        int pos = Integer.parseInt(token.substring(colonIdx + 1).trim());
                        items.add(new Part(pos, text));
                    }
                }
            }
            items.sort(Comparator.comparingInt(p -> p.position));

            StringBuilder result = new StringBuilder();
            for (Part item : items) {
                result.append(item.text);
            }

            String response = requestId + ";" + result;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
