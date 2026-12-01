import java.io.IOException;
import java.math.BigInteger;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UDP_Character_Cau_2 {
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

            // b. Nhan "requestId;b1,b2"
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
            String[] bins = split[1].trim().split(",");
            if (bins.length < 2) {
                return;
            }

            // c. Tinh tong hai so nhi phan va chuyen ve thap phan
            BigInteger b1 = new BigInteger(bins[0].trim(), 2);
            BigInteger b2 = new BigInteger(bins[1].trim(), 2);
            BigInteger sum = b1.add(b2);

            String response = requestId + ";" + sum;
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
