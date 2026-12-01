import UDP.Book;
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

public class UDP_Object_Cau_5 {
    private static String toTitleCase(String input) {
        String trimmed = input == null ? "" : input.trim();
        if (trimmed.isEmpty()) {
            return "";
        }
        String[] words = trimmed.toLowerCase().split("\\s+");
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < words.length; i++) {
            if (i > 0) {
                sb.append(" ");
            }
            sb.append(Character.toUpperCase(words[i].charAt(0)))
                    .append(words[i].substring(1));
        }
        return sb.toString();
    }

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

            // b. Nhan 8 byte requestId + doi tuong UDP.Book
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

            Book book;
            try (ObjectInputStream ois = new ObjectInputStream(
                    new ByteArrayInputStream(data, offset + 8, length - 8))) {
                book = (Book) ois.readObject();
            }

            // c. Chuan hoa title, author ("HO, Ten"), isbn ("978-3-16-148410-0"), publishDate ("mm/yyyy")
            book.setTitle(toTitleCase(book.getTitle()));

            String rawAuthor = book.getAuthor() == null ? "" : book.getAuthor().trim();
            if (!rawAuthor.isEmpty()) {
                String[] words = rawAuthor.toLowerCase().split("\\s+");
                // Ho la tu dau tien viet hoa toan bo; phan ten con lai viet hoa chu cai dau moi tu
                // Neu server khong viet hoa toan bo Ho, thay words[0].toUpperCase() bang toTitleCase(words[0])
                StringBuilder formattedAuthor = new StringBuilder(words[0].toUpperCase());
                if (words.length > 1) {
                    formattedAuthor.append(",");
                    for (int i = 1; i < words.length; i++) {
                        formattedAuthor.append(" ")
                                .append(Character.toUpperCase(words[i].charAt(0)))
                                .append(words[i].substring(1));
                    }
                }
                book.setAuthor(formattedAuthor.toString());
            }

            String rawIsbn = book.getIsbn() == null ? "" : book.getIsbn().replaceAll("[^0-9]", "");
            if (rawIsbn.length() == 13) {
                book.setIsbn(rawIsbn.substring(0, 3) + "-" + rawIsbn.substring(3, 4) + "-"
                        + rawIsbn.substring(4, 6) + "-" + rawIsbn.substring(6, 12) + "-"
                        + rawIsbn.substring(12));
            }

            String publishDate = book.getPublishDate() == null ? "" : book.getPublishDate().trim();
            String[] dateParts = publishDate.split("-");
            if (dateParts.length >= 2) {
                book.setPublishDate(dateParts[1] + "/" + dateParts[0]);
            }

            // Gui lai 8 byte requestId + doi tuong Book da sua doi
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            baos.write(requestIdBytes);
            try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
                oos.writeObject(book);
                oos.flush();
            }

            byte[] responseBytes = baos.toByteArray();
            socket.send(new DatagramPacket(responseBytes, responseBytes.length, address, serverPort));
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
