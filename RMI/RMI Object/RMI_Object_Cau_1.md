import RMI.Employee;
import RMI.ObjectService;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class RMI_Object_Cau_1 {
    public static void main(String[] args) {
        String serverHost = "36.50.135.242";
        int serverPort = 1099;
        String studentCode = "B22DCCN749";
        String qCode = "";

        try {
            Registry registry = LocateRegistry.getRegistry(serverHost, serverPort);
            ObjectService service = (ObjectService) registry.lookup("RMIObjectService");

            // a. Nhan doi tuong RMI.Employee
            Employee employee = (Employee) service.requestObject(studentCode, qCode);
            if (employee == null) {
                return;
            }

            // b. Tinh tong chu so, so uoc nguyen duong cua experienceYears va tinh finalSalary
            int years = Math.abs(employee.getExperienceYears());
            int sumDigits = 0;
            int temp = years;
            while (temp > 0) {
                sumDigits += temp % 10;
                temp /= 10;
            }

            int divisorCount = 0;
            for (int i = 1; i * i <= years; i++) {
                if (years % i == 0) {
                    divisorCount += (i * i == years) ? 1 : 2;
                }
            }

            double factor = (employee.getExperienceYears() + sumDigits + divisorCount) / 100.0;
            double finalSalary = employee.getBaseSalary() * (1.0 + factor);

            // c. Cap nhat finalSalary va gui ve server
            employee.setFinalSalary(finalSalary);
            service.submitObject(studentCode, qCode, employee);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
