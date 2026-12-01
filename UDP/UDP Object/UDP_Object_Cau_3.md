import UDP.Customer;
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

public class UDP_Object_Cau_3 {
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

            // b. Nhan 8 byte requestId + doi tuong UDP.Customer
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

            Customer customer;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                customer = (Customer) ois.readObject();
            }

            // c. Chuan hoa name ("DUONG, Nguyen Van Hai"), dayOfBirth (mm-dd-yyyy -> dd/mm/yyyy), userName ("nvhduong")
            String rawName = customer.getName() == null ? "" : customer.getName().trim();
            if (!rawName.isEmpty()) {
                String[] words = rawName.toLowerCase().split("\\s+");
                String lastName = words[words.length - 1];

                StringBuilder formattedName = new StringBuilder(lastName.toUpperCase());
                StringBuilder userName = new StringBuilder();
                if (words.length > 1) {
                    formattedName.append(",");
                    for (int i = 0; i < words.length - 1; i++) {
                        String word = words[i];
                        formattedName.append(" ")
                                .append(Character.toUpperCase(word.charAt(0)))
                                .append(word.substring(1));
                        userName.append(word.charAt(0));
                    }
                }
                userName.append(lastName);

                customer.setName(formattedName.toString());
                customer.setUserName(userName.toString());
            }

            String dob = customer.getDayOfBirth() == null ? "" : customer.getDayOfBirth().trim();
            String[] dobParts = dob.split("-");
            if (dobParts.length == 3) {
                customer.setDayOfBirth(dobParts[1] + "/" + dobParts[0] + "/" + dobParts[2]);
            }

            // Gui lai 8 byte requestId + doi tuong Customer da sua doi
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            baos.write(requestIdBytes);
            try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
                oos.writeObject(customer);
                oos.flush();
            }

            byte[] responseBytes = baos.toByteArray();
            socket.send(new DatagramPacket(responseBytes, responseBytes.length, address, serverPort));
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
