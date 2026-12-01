import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.channels.SocketChannel;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Set;

public class NIO_Cau_3 {
    private static final int TIMEOUT_MS = 5000;
    private static final int MAX_FRAME_BYTES = 10 * 1024 * 1024;

    public static void main(String[] args) {
        String studentCode = "B22DCCN749";
        String qCode = "";
        String serverHost = "36.50.135.242";
        int serverPort = 2211;

        try (Selector selector = Selector.open();
             SocketChannel channel = SocketChannel.open()) {
            channel.configureBlocking(false);
            connectWithTimeout(channel, selector, new InetSocketAddress(serverHost, serverPort));

            // a. Gui frame dau tien theo dinh dang studentCode;qCode
            String request = studentCode + ";" + qCode;
            sendFrame(channel, selector, request);

            // b. Nhan 02 frame lien tiep va noi lai de thu duoc danh sach ban ghi day du
            String frame1 = readFrame(channel, selector);
            String frame2 = readFrame(channel, selector);
            String payload = frame1 + frame2;
            System.out.println("Received: " + payload);

            // c. Gom cac id theo tung trang thai OK, FAIL, RETRY theo thu tu xuat hien
            String result = processRecords(payload);
            System.out.println("Submit: " + result);

            // d. Gui mot frame ket qua len server
            sendFrame(channel, selector, result);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    /**
     * Tach danh sach ban ghi dang id,operation,status|... va gom id theo trang thai OK, FAIL, RETRY.
     */
    private static String processRecords(String rawData) {
        List<String> okIds = new ArrayList<>();
        List<String> failIds = new ArrayList<>();
        List<String> retryIds = new ArrayList<>();

        if (rawData != null && !rawData.trim().isEmpty()) {
            String[] records = rawData.trim().split("\\|");
            for (String record : records) {
                String trimmedRecord = record.trim();
                if (trimmedRecord.isEmpty()) {
                    continue;
                }
                String[] parts = trimmedRecord.split(",");
                if (parts.length < 3) {
                    continue;
                }
                String id = parts[0].trim();
                String status = parts[2].trim().toUpperCase(Locale.ROOT);
                switch (status) {
                    case "OK":
                        okIds.add(id);
                        break;
                    case "FAIL":
                        failIds.add(id);
                        break;
                    case "RETRY":
                        retryIds.add(id);
                        break;
                    default:
                        break;
                }
            }
        }

        return "OK=" + String.join(",", okIds)
                + ";FAIL=" + String.join(",", failIds)
                + ";RETRY=" + String.join(",", retryIds);
    }

    private static void awaitEvent(SocketChannel channel, Selector selector, int interestOps, long deadlineMs)
            throws IOException {
        long remaining = deadlineMs - System.currentTimeMillis();
        if (remaining <= 0) {
            throw new IOException("TCP NIO operation timed out");
        }
        SelectionKey key = channel.register(selector, interestOps);
        try {
            while (true) {
                remaining = deadlineMs - System.currentTimeMillis();
                if (remaining <= 0) {
                    throw new IOException("TCP NIO operation timed out");
                }
                int ready = selector.select(remaining);
                if (ready == 0) {
                    if (System.currentTimeMillis() >= deadlineMs) {
                        throw new IOException("TCP NIO operation timed out");
                    }
                    continue;
                }
                Set<SelectionKey> selectedKeys = selector.selectedKeys();
                boolean matched = selectedKeys.contains(key);
                selectedKeys.clear();
                if (matched && (key.readyOps() & interestOps) != 0) {
                    return;
                }
            }
        } finally {
            key.cancel();
            selector.selectNow();
        }
    }

    private static void connectWithTimeout(SocketChannel channel, Selector selector, InetSocketAddress address)
            throws IOException {
        long deadlineMs = System.currentTimeMillis() + TIMEOUT_MS;
        if (!channel.connect(address)) {
            awaitEvent(channel, selector, SelectionKey.OP_CONNECT, deadlineMs);
            if (!channel.finishConnect()) {
                throw new IOException("Failed to finish TCP connection");
            }
        }
    }

    private static void writeFully(SocketChannel channel, Selector selector, ByteBuffer buffer) throws IOException {
        long deadlineMs = System.currentTimeMillis() + TIMEOUT_MS;
        while (buffer.hasRemaining()) {
            int written = channel.write(buffer);
            if (written == 0) {
                awaitEvent(channel, selector, SelectionKey.OP_WRITE, deadlineMs);
            }
        }
    }

    private static void readFully(SocketChannel channel, Selector selector, ByteBuffer buffer) throws IOException {
        long deadlineMs = System.currentTimeMillis() + TIMEOUT_MS;
        while (buffer.hasRemaining()) {
            int read = channel.read(buffer);
            if (read == -1) {
                throw new IOException("Unexpected EOF while reading frame from server");
            }
            if (read == 0) {
                awaitEvent(channel, selector, SelectionKey.OP_READ, deadlineMs);
            }
        }
    }

    private static void sendFrame(SocketChannel channel, Selector selector, String message) throws IOException {
        byte[] payload = message.getBytes(StandardCharsets.UTF_8);
        ByteBuffer buffer = ByteBuffer.allocate(4 + payload.length);
        buffer.putInt(payload.length);
        buffer.put(payload);
        buffer.flip();
        writeFully(channel, selector, buffer);
    }

    private static String readFrame(SocketChannel channel, Selector selector) throws IOException {
        ByteBuffer lenBuf = ByteBuffer.allocate(4);
        readFully(channel, selector, lenBuf);
        lenBuf.flip();
        int length = lenBuf.getInt();
        if (length < 0 || length > MAX_FRAME_BYTES) {
            throw new IOException("Invalid frame payload length: " + length);
        }
        ByteBuffer payloadBuf = ByteBuffer.allocate(length);
        readFully(channel, selector, payloadBuf);
        return new String(payloadBuf.array(), StandardCharsets.UTF_8);
    }
}
