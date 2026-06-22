1. Ý đồ thiết kế quy trình 2 bước

Bước 1: Tập trung vào tính chính xác của nghiệp vụ (Giao dịch trên 100 triệu, giao dịch khác vị trí dưới 10 phút) và xử lý an toàn dữ liệu biên (null, trống) bằng thuật toán duyệt cơ bản.

Bước 2: Đóng vai trò chuyên gia phân tích hiệu năng để phát hiện điểm nghẽn $O(N^2)$ khi dữ liệu lớn, thực hiện gom nhóm dữ liệu theo cardId và sắp xếp theo thời gian để tối ưu hóa về độ phức tạp $O(N \log N)$.

2. Nội dung Prompt sinh mã nguồn (Bước 1)

Hãy đóng vai trò là một Java Developer. Hãy viết một class tên là FraudDetector trong Java 8, có chứa phương thức public List<Transaction> detectFraud(List<Transaction> transactions).

Quy tắc nghiệp vụ cần xử lý:

Gắn cờ đáng ngờ nếu một giao dịch có giá trị đơn lẻ vượt quá 100.000.000 VND.

Gắn cờ đáng ngờ cho cả hai giao dịch nếu chúng xảy ra trên cùng một thẻ (cardId), tại hai vị trí địa lý khác nhau, và khoảng thời gian cách nhau dưới 10 phút (Sử dụng LocalDateTime để tính toán).

Ràng buộc dữ liệu:

Xử lý an toàn các trường hợp biên: danh sách giao dịch đầu vào bị null, trống, hoặc thiếu dữ liệu địa điểm/thời gian.

Đầu ra trả về danh sách các giao dịch bị gắn cờ đáng ngờ. Trình bày mã nguồn trong khối code markdown.

3. Nội dung Prompt kiểm chứng chéo hiệu năng (Bước 2)

Hãy đóng vai trò là một chuyên gia tối ưu thuật toán (Performance Auditor). Đoạn code ở Bước 1 đang sử dụng hai vòng lặp lồng nhau khiến độ phức tạp thời gian lên tới O(N2), gây treo hệ thống khi danh sách lên tới 10.000 phần tử.

Nhiệm vụ của bạn là:

Phân tích điểm nghẽn hiệu năng cụ thể của đoạn code trước đó.

Tối ưu lại thuật toán bằng cách gom nhóm giao dịch theo cardId và sắp xếp theo thứ tự thời gian tăng dần để chỉ cần so sánh các phần tử lân cận.

Viết lại mã nguồn Java hoàn chỉnh, đưa độ phức tạp thời gian về mức O(N log N) và độ phức tạp không gian ở mức O(N).

4. Minh chứng thực tế (Log chat 2 lượt)

Lượt chat 1: Kết quả từ Bước 1 (Thuật toán lặp $O(N^2)$)

Java



import java.time.Duration;import java.util.ArrayList;import java.util.HashSet;import java.util.List;import java.util.Set;public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {

            return new ArrayList<>();

        }



        Set<Transaction> fraudSet = new HashSet<>();



        // Kiểm tra quy tắc 1: Giá trị > 100M

        for (Transaction t : transactions) {

            if (t != null && t.getAmount() > 100000000) {

                fraudSet.add(t);

            }

        }



        // Kiểm tra quy tắc 2: Trùng thẻ, khác vị trí, < 10 phút (Duyệt O(N^2))

        for (int i = 0; i < transactions.size(); i++) {

            Transaction t1 = transactions.get(i);

            if (t1 == null || t1.getCardId() == null || t1.getLocation() == null || t1.getTimestamp() == null) continue;



            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction t2 = transactions.get(j);

                if (t2 == null || t2.getCardId() == null || t2.getLocation() == null || t2.getTimestamp() == null) continue;



                if (t1.getCardId().equals(t2.getCardId()) && !t1.getLocation().equals(t2.getLocation())) {

                    long minutes = Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());

                    if (minutes < 10) {

                        fraudSet.add(t1);

                        fraudSet.add(t2);

                    }

                }

            }

        }

        return new ArrayList<>(fraudSet);

    }

}

Lượt chat 2: Phân tích và mã nguồn tối ưu cuối cùng ($O(N \log N)$)

Phân tích điểm nghẽn: Việc sử dụng 2 vòng lặp lồng nhau khiến hệ thống phải thực hiện tối đa $N(N-1)/2$ phép so sánh. Với $N = 10.000$, số phép tính lên tới khoảng 50 triệu phép toán, gây nghẽn CPU và chậm hệ thống.

Giải pháp: Gom nhóm theo cardId và sắp xếp tăng dần theo thời gian để đưa về so sánh tuyến tính.

Java



import java.time.Duration;import java.util.*;public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {

            return new ArrayList<>();

        }



        Set<Transaction> fraudSet = new HashSet<>();

        Map<String, List<Transaction>> groupByCard = new HashMap<>();



        for (Transaction t : transactions) {

            if (t == null) continue;



            // Quy tắc 1

            if (t.getAmount() > 100000000) {

                fraudSet.add(t);

            }



            // Gom nhóm cho quy tắc 2

            if (t.getCardId() != null && t.getLocation() != null && t.getTimestamp() != null) {

                groupByCard.computeIfAbsent(t.getCardId(), k -> new ArrayList<>()).add(t);

            }

        }



        // Quy tắc 2: Tối ưu hiệu năng O(N log N)

        for (List<Transaction> cardTransactions : groupByCard.values()) {

            if (cardTransactions.size() < 2) continue;



            // Sắp xếp theo thời gian tăng dần

            cardTransactions.sort(Comparator.comparing(Transaction::getTimestamp));



            // So sánh các phần tử liên tiếp

            for (int i = 0; i < cardTransactions.size() - 1; i++) {

                Transaction t1 = cardTransactions.get(i);

                Transaction t2 = cardTransactions.get(i + 1);



                if (!t1.getLocation().equals(t2.getLocation())) {

                    long minutes = Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes();

                    if (minutes < 10) {

                        fraudSet.add(t1);

                        fraudSet.add(t2);

                    }

                }

            }

        }

        return new ArrayList<>(fraudSet);

    }

}