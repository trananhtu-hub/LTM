import UDP.Product;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;
import java.util.Arrays;

public class UDP_Object_Cau_4 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2209;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan 8 byte requestId + doi tuong UDP.Product
            byte[] receiveBuffer = new byte[65535];
            DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
            socket.receive(receivePacket);

            int offset = receivePacket.getOffset();
            int length = receivePacket.getLength();
            if (length <= 8) {
                return;
            }
            byte[] data = receivePacket.getData();
            byte[] requestIdBytes = Arrays.copyOfRange(data, offset, offset + 8);

            Product product;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                product = (Product) ois.readObject();
            }

            // c. Dao nguoc tu dau voi tu cuoi trong name va dao nguoc cac chu so cua quantity
            String rawName = product.getName() == null ? "" : product.getName().trim();
            if (!rawName.isEmpty()) {
                String[] words = rawName.split("\\s+");
                if (words.length > 1) {
                    String tmp = words[0];
                    words[0] = words[words.length - 1];
                    words[words.length - 1] = tmp;
                }
                product.setName(String.join(" ", words));
            }

            int qty = product.getQuantity();
            int sign = qty < 0 ? -1 : 1;
            String reversedDigits = new StringBuilder(String.valueOf(Math.abs(qty))).reverse().toString();
            product.setQuantity(sign * Integer.parseInt(reversedDigits));

            // Gui lai 8 byte requestId + doi tuong Product da sua doi
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            baos.write(requestIdBytes);
            try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
                oos.writeObject(product);
                oos.flush();
            }

            byte[] responseBytes = baos.toByteArray();
            socket.send(new DatagramPacket(responseBytes, responseBytes.length, address, serverPort));
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
