BÀI 3: Đọc hiểu & Dò lỗi - Khắc phục lỗi chia nhỏ văn bản sai cách (Bad Chunking Strategy)
Phân tích lỗi sai & Hiện tượng:

Lỗi sai cốt lõi nằm ở việc lập trình viên cấu hình các tham số chia văn bản TokenTextSplitter(100, 0, ...) quá tiêu cực, cụ thể:

Chunk Size quá nhỏ (100 tokens): 100 tokens (tương đương khoảng 70-80 từ) là một kích thước quá ngắn. Các quy trình bảo hành thường là những đoạn văn logic có độ dài lớn (bao gồm Trường hợp áp dụng -> Điều kiện -> Cách xử lý). Việc ép kích thước chunk bằng 100 sẽ xé nát quy trình thành những mảnh vụn rời rạc không có giá trị đứng độc lập.
Không có Overlap (Độ gối nhau = 0): Tham số 0 ám chỉ không có phần giao thoa (overlap) ngữ cảnh giữa các đoạn (chunk) liền kề nhau.
Hiện tượng tại ranh giới cắt (Semantic loss): Giả sử tài liệu có đoạn: "Nếu thiết bị bị sọc màn hình sau 7 ngày mua (ranh giới cắt của chunk 1 kết thúc ở đây) | thì sẽ được áp dụng chính sách đổi máy mới hoàn toàn (thuộc chunk 2)".
Khi khách hàng hỏi "Sọc màn hình sau 7 ngày mua thì sao?", thuật toán tìm kiếm vector sẽ lôi chunk 1 ra vì nó rất khớp với câu hỏi. Tuy nhiên, chunk 1 lại bị cụt lủn và không chứa "câu trả lời" (đổi máy mới).
Kết quả là LLM đọc chunk 1 và trung thực trả lời: "Tài liệu không đề cập đến cách giải quyết", tạo ra trải nghiệm tồi tệ.
Giải pháp cấu hình Chunking tối ưu:

Để khắc phục hiện tượng mất mát ngữ nghĩa này, ta cần điều chỉnh lại hai chỉ số quan trọng nhất:

Tăng Chunk Size (lên khoảng 500 - 800): Một chunk size đủ lớn sẽ chứa trọn vẹn 1-2 đoạn văn quy trình. Mô hình Embedding 1536 chiều (như OpenAI) dư sức biểu diễn tốt các chunk dài 800 tokens, giúp giữ trọn vẹn khối logic nghiệp vụ.
Thêm Overlap (Khoảng 10-20% Chunk Size, ví dụ: 100-200): Tạo ra một khoảng gối đầu nối tiếp giữa các chunk. Nghĩa là phần cuối của chunk trước sẽ lặp lại ở phần đầu của chunk sau. Điều này đóng vai trò như một "chất keo" dán các câu bị vắt ngang ranh giới lại với nhau, đảm bảo không có câu văn hay quy trình nào bị cắt đứt gãy làm đôi mà không có chunk nào chứa trọn vẹn chúng.
Mã nguồn Java đề xuất sau khi refactor:

@Service
public class DocumentIngestionService {
    @Autowired private VectorStore vectorStore;

    public void ingest(Resource resource) {
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        // REFACTOR: Tăng chunkSize lên 800 tokens để bao trọn khối quy trình.
        // Tăng minChunkSizeChars (hoặc tham số đóng vai trò gối/chống cụt) lên 200
        // để tạo vùng an toàn (overlap) ngữ nghĩa giữa các chunk.
        // Cấu trúc tham số: (defaultChunkSize, minChunkSizeChars, minChunkLengthToEmbed, maxNumChunks, keepSeparator)
        TokenTextSplitter splitter = new TokenTextSplitter(800, 200, 5, 10000, true);
        
        List<Document> splitDocs = splitter.apply(rawDocs);

        vectorStore.accept(splitDocs);
    }
}
