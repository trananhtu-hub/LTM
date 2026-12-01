import RMI.BookX;
import RMI.ObjectService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_3 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.BookX
            BookX book = (BookX) service.requestObject(studentCode, qCode);
            if (book == null) {
                return;
            }

            // b. Tao ma code: [Chu cai dau ho & ten tac gia][2 so cuoi nam][so ky tu genre][length(title) % 10]
            String author = book.getAuthor() == null ? "" : book.getAuthor().trim();
            String authorCode = "";
            if (!author.isEmpty()) {
                String[] words = author.split("\\s+");
                if (words.length >= 2) {
                    authorCode = "" + Character.toUpperCase(words[0].charAt(0))
                            + Character.toUpperCase(words[words.length - 1].charAt(0));
                } else {
                    authorCode = "" + Character.toUpperCase(author.charAt(0))
                            + Character.toUpperCase(author.charAt(author.length() - 1));
                }
            }

            String yearCode = String.format("%02d", Math.abs(book.getYearPublished()) % 100);
            int genreLen = book.getGenre() == null ? 0 : book.getGenre().trim().length();
            int titleMod = book.getTitle() == null ? 0 : book.getTitle().trim().length() % 10;

            // c. Cap nhat code va gui ve server
            book.setCode(authorCode + yearCode + genreLen + titleMod);
            service.submitObject(studentCode, qCode, book);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
