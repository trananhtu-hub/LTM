import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

public class UDP_Byte_Cau_9 {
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

            // b. Nhan "requestId;n;k;z1,z2,...,zn"
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);
            String received = new String(
                    receivePacket.getData(),
                    receivePacket.getOffset(),
                    receivePacket.getLength(),
                    StandardCharsets.UTF_8).trim();

            String[] parts = received.split(";", 4);
            if (parts.length < 4) {
                return;
            }
            String requestId = parts[0].trim();
            int n = Integer.parseInt(parts[1].trim());
            int k = Integer.parseInt(parts[2].trim());

            String[] rawNums = parts[3].trim().split(",");
            int count = Math.min(n, rawNums.length);
            long[] nums = new long[count];
            for (int i = 0; i < count; i++) {
                nums[i] = Long.parseLong(rawNums[i].trim());
            }

            if (k <= 0 || k > count) {
                return;
            }

            // c. Tim gia tri lon nhat moi cua so truot kich thuoc k
            Deque<Integer> dq = new ArrayDeque<>();
            List<String> maxValues = new ArrayList<>();
            for (int i = 0; i < count; i++) {
                while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
                    dq.pollFirst();
                }
                while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
                    dq.pollLast();
                }
                dq.offerLast(i);
                if (i >= k - 1) {
                    maxValues.add(String.valueOf(nums[dq.peekFirst()]));
                }
            }

            String response = requestId + ";" + String.join(",", maxValues);
            byte[] responseData = response.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(responseData, responseData.length, address, serverPort));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
