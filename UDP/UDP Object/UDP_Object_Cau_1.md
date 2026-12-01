import UDP.Student;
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

public class UDP_Object_Cau_1 {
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

            // b. Nhan 8 byte requestId + doi tuong UDP.Student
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

            Student student;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                student = (Student) ois.readObject();
            }

            // c. Chuan hoa ten (chu cai dau moi tu in hoa) va tao email ptit.edu.vn
            String rawName = student.getName() == null ? "" : student.getName().trim();
            if (!rawName.isEmpty()) {
                String[] words = rawName.toLowerCase().split("\\s+");
                StringBuilder normalizedName = new StringBuilder();
                StringBuilder emailBuilder = new StringBuilder();
                String lastName = words[words.length - 1];
                emailBuilder.append(lastName);

                for (int i = 0; i < words.length; i++) {
                    if (i > 0) {
                        normalizedName.append(" ");
                    }
                    String word = words[i];
                    normalizedName.append(Character.toUpperCase(word.charAt(0)))
                            .append(word.substring(1));
                    if (i < words.length - 1) {
                        emailBuilder.append(word.charAt(0));
                    }
                }
                emailBuilder.append("@ptit.edu.vn");

                student.setName(normalizedName.toString());
                student.setEmail(emailBuilder.toString());
            }

            // Gui lai 8 byte requestId + doi tuong Student da sua doi
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            baos.write(requestIdBytes);
            try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
                oos.writeObject(student);
                oos.flush();
            }

            byte[] responseBytes = baos.toByteArray();
            socket.send(new DatagramPacket(responseBytes, responseBytes.length, address, serverPort));
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
