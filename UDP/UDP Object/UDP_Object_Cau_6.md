import UDP.PricedProduct;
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

public class UDP_Object_Cau_6 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2209;
        String studentCode = "B22DCCN749";
        String qCode = ""; // Ma cau hoi trong anh: z9Govko0

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan 8 byte requestId + doi tuong UDP.PricedProduct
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

            PricedProduct product;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                product = (PricedProduct) ois.readObject();
            }

            // c. Tinh finalPrice = round2(basePrice * (1 + taxRate/100) * (1 - discountRate/100) + fee)
            double basePrice = product.getBasePrice();
            double fee = basePrice >= 1000.0 ? 25.0 : 0.0;
            double rawFinal = basePrice
                    * (1.0 + product.getTaxRate() / 100.0)
                    * (1.0 - product.getDiscountRate() / 100.0)
                    + fee;
            double finalPrice = Math.round(rawFinal * 100.0) / 100.0;
            product.setFinalPrice(finalPrice);

            // d. Gui lai 8 byte requestId + doi tuong PricedProduct da cap nhat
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
