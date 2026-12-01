import RMI.Book;
import RMI.ObjectService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_2 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Book
            Book book = (Book) service.requestObject(studentCode, qCode);
            if (book == null) {
                return;
            }

            // b. Tao ma code: [Chu cai dau ho va ten tac gia][2 so cuoi nam][do dai title][pageCount 3 chu so]
            String author = book.getAuthor() == null ? "" : book.getAuthor().trim();
            String authorCode = "";
            if (!author.isEmpty()) {
                String[] words = author.split("\\s+");
                if (words.length >= 2) {
                    authorCode = "" + Character.toUpperCase(words[0].charAt(0))
                            + Character.toUpperCase(words[words.length - 1].charAt(0));
                } else {
                    authorCode = "" + Character.toUpperCase(words[0].charAt(0));
                }
            }

            String yearCode = String.format("%02d", Math.abs(book.getYearPublished()) % 100);
            String title = book.getTitle() == null ? "" : book.getTitle().trim();
            // Neu server dem so chu cai khong tinh khoang trang, dung title.replaceAll("\\s+", "").length()
            int titleLen = title.length();
            String pageCode = String.format("%03d", book.getPageCount());

            // c. Cap nhat code va gui ve server
            book.setCode(authorCode + yearCode + titleLen + pageCode);
            service.submitObject(studentCode, qCode, book);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
