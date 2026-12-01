import UDP.Employee;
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

public class UDP_Object_Cau_2_bosung {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 2209;
        String studentCode = "B22DCCN749";
        String qCode = ""; // Ma cau hoi trong anh: znJtEVu6

        try (DatagramSocket socket = new DatagramSocket()) {
            socket.setSoTimeout(5000);
            InetAddress address = InetAddress.getByName(serverHost);

            // a. Gui ;studentCode;qCode
            String request = ";" + studentCode + ";" + qCode;
            byte[] sendData = request.getBytes(StandardCharsets.UTF_8);
            socket.send(new DatagramPacket(sendData, sendData.length, address, serverPort));

            // b. Nhan 8 byte requestId + doi tuong UDP.Employee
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

            Employee employee;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                employee = (Employee) ois.readObject();
            }

            // c. Cap nhat doi tuong Employee
            // 1. Chuan hoa name: viet hoa chu cai dau moi tu, cac chu con lai viet thuong
            String rawName = employee.getName() == null ? "" : employee.getName().trim();
            if (!rawName.isEmpty()) {
                String[] words = rawName.toLowerCase().split("\\s+");
                StringBuilder normalizedName = new StringBuilder();
                for (int i = 0; i < words.length; i++) {
                    if (i > 0) {
                        normalizedName.append(" ");
                    }
                    String word = words[i];
                    normalizedName.append(Character.toUpperCase(word.charAt(0)))
                            .append(word.substring(1));
                }
                employee.setName(normalizedName.toString());
            }

            // 2. Tang salary x% (x = tong chu so nam trong hireDate), lam tron 2 chu so thap phan
            // 3. Chuyen hireDate yyyy-mm-dd -> dd/mm/yyyy
            String hireDate = employee.getHireDate() == null ? "" : employee.getHireDate().trim();
            String[] dateParts = hireDate.split("-");
            if (dateParts.length == 3) {
                String yearStr = dateParts[0];
                int sumYearDigits = 0;
                for (int i = 0; i < yearStr.length(); i++) {
                    char c = yearStr.charAt(i);
                    if (Character.isDigit(c)) {
                        sumYearDigits += c - '0';
                    }
                }
                double updatedSalary = employee.getSalary() * (1.0 + sumYearDigits / 100.0);
                updatedSalary = Math.round(updatedSalary * 100.0) / 100.0;
                employee.setSalary(updatedSalary);
                employee.setHireDate(dateParts[2] + "/" + dateParts[1] + "/" + dateParts[0]);
            }

            // d. Gui lai 8 byte requestId + doi tuong Employee da cap nhat
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            baos.write(requestIdBytes);
            try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
                oos.writeObject(employee);
                oos.flush();
            }

            byte[] responseBytes = baos.toByteArray();
            socket.send(new DatagramPacket(responseBytes, responseBytes.length, address, serverPort));
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
