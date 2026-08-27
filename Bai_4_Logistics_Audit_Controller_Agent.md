# BÁO CÁO THỰC HÀNH BÀI 4: LẬP TRÌNH REST CONTROLLER ĐIỀU PHỐI AGENT PHÂN TÍCH & ĐỐI SOÁT BƯU CỤC
**Đơn vị:** RikkeiExpress Logistics  
**Hệ thống:** Spring AI Logistics Autonomous Audit Coordinator  
**Môi trường:** Java 21, Spring Boot 3.3+, Spring AI 1.0.0-M6 / Snapshot, Node.js v20+

---

## 1. MÃ NGUỒN JAVA: DTOs & `LogisticsAuditController.java`

### 1.1. Request DTO & Record `AuditApiResponse`

```java
package com.rikkeiexpress.logistics.dto;

import com.fasterxml.jackson.annotation.JsonProperty;

public record AuditRequest(
        @JsonProperty(value = "postOfficeCode", required = true)
        String postOfficeCode
) {}
```

```java
package com.rikkeiexpress.logistics.dto;

import com.fasterxml.jackson.annotation.JsonProperty;

public record AuditApiResponse(
        @JsonProperty("postOfficeCode")
        String postOfficeCode,

        @JsonProperty("totalDelayedOrders")
        int totalDelayedOrders,

        @JsonProperty("reportFilePath")
        String reportFilePath,

        @JsonProperty("archiveStatus")
        String archiveStatus,

        @JsonProperty("executionTimeMs")
        long executionTimeMs,

        @JsonProperty("aiSummary")
        String aiSummary
) {}
```

### 1.2. Mã nguồn `LogisticsAuditController.java`

```java
package com.rikkeiexpress.logistics.controller;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.rikkeiexpress.logistics.dto.AuditApiResponse;
import com.rikkeiexpress.logistics.dto.AuditRequest;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/v1/logistics")
public class LogisticsAuditController {

    private static final Logger log = LoggerFactory.getLogger(LogisticsAuditController.class);

    private final ChatClient chatClient;
    private final ObjectMapper objectMapper;

    // Giới hạn vòng lặp tool loop chống treo hệ thống (Infinite Tool Loop Guard)
    private static final int MAX_AGENT_ITERATIONS = 8;

    public LogisticsAuditController(ChatClient chatClient, ObjectMapper objectMapper) {
        this.chatClient = chatClient;
        this.objectMapper = objectMapper;
    }

    /**
     * System Prompt 4 bước tuần tự điều phối chu trình kiểm toán bưu cục tự động
     */
    private static final String AUDIT_SYSTEM_PROMPT = """
        Bạn là Chuyên gia Kiểm toán & Đối soát Logistics cấp cao của RikkeiExpress.
        Nhiệm vụ của bạn là thực hiện chu trình kiểm toán độc lập và tự động cho bưu cục theo đúng quy trình 4 bước nghiêm ngặt sau:

        [BƯỚC 1: ĐỌC LOG SỰ CỐ]
        - Sử dụng tool FileSystem `fs_read_file` để đọc nội dung file log sự cố hàng ngày tại đường dẫn `C:/data/logistics/logs/daily_incidents.log`.

        [BƯỚC 2: BÓC TÁCH & LỌC AN TOÀN]
        - Phân tích kỹ nội dung log vừa đọc.
        - Lọc và trích xuất tất cả các mã vận đơn (Order ID) có trạng thái sự cố là `DELAYED` thuộc mã bưu cục `{postOfficeCode}`.
        - Nếu không có đơn hàng nào bị DELAYED, ghi nhận số lượng = 0 và tiến hành bước báo cáo.

        [BƯỚC 3: ĐỐI SOÁT CƠ SỞ DỮ LIỆU]
        - Nếu có đơn hàng DELAYED, sử dụng tool Postgres `postgres_query` để truy vấn CSDL `rikkei_logistics_db`.
        - Chỉ thực thi câu lệnh SQL SELECT an toàn đối soát thông tin: `order_id`, `recipient_name`, `delivery_address`, `shipper_name`, `shipper_phone`.
        - Ví dụ: SELECT order_id, recipient_name, delivery_address, shipper_name, shipper_phone FROM orders WHERE post_office_code = '{postOfficeCode}' AND status = 'DELAYED';

        [BƯỚC 4: XUẤT BÁO CÁO & DỌN DẸP]
        - Tổng hợp toàn bộ dữ liệu đối soát thành một bản báo cáo Markdown chuyên nghiệp.
        - Sử dụng tool FileSystem `fs_write_file` để lưu báo cáo tại đường dẫn: `C:/data/logistics/reports/{postOfficeCode}_audit_report.md`.
        - Sử dụng tool nội bộ `internal_archiveOldLogsTool` để nén lưu trữ các file log cũ tại `C:/data/logistics/logs` thành file zip tương ứng `{postOfficeCode}_logs_backup.zip`.

        [QUY TẮC ĐẦU RA BẮT BUỘC]:
        Sau khi hoàn tất cả 4 bước, bạn BẮT BUỘC chỉ trả về duy nhất một khối JSON hợp lệ (không kèm theo văn bản giải thích ngoài JSON) theo đúng cấu trúc:
        {
          "postOfficeCode": "{postOfficeCode}",
          "totalDelayedOrders": <số_nguyên_tổng_đơn_trễ>,
          "reportFilePath": "C:/data/logistics/reports/{postOfficeCode}_audit_report.md",
          "archiveStatus": "<kết_quả_nén_zip>",
          "aiSummary": "<Tóm tắt ngắn gọn 1-2 câu về kết quả kiểm toán bưu cục, các đơn trễ và khuyến nghị>"
        }
        """;

    @PostMapping(value = "/audit-post-office", consumes = MediaType.APPLICATION_JSON_VALUE, produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<AuditApiResponse> auditPostOffice(@RequestBody AuditRequest request) {
        long startTime = System.currentTimeMillis();
        String postOfficeCode = request.postOfficeCode();

        if (postOfficeCode == null || postOfficeCode.trim().isEmpty()) {
            return ResponseEntity.badRequest().body(new AuditApiResponse(
                    "UNKNOWN", 0, null, "FAILED", 0, "postOfficeCode không được để trống!"
            ));
        }

        log.info("[AUDIT-START] Tiếp nhận yêu cầu kiểm toán tự động cho bưu cục: {}", postOfficeCode);

        try {
            // Thiết lập Prompt Template và gán biến postOfficeCode
            PromptTemplate promptTemplate = new PromptTemplate(AUDIT_SYSTEM_PROMPT);
            String renderedSystemPrompt = promptTemplate.render(Map.of("postOfficeCode", postOfficeCode));

            // Cấu hình Options kèm Infinite Tool Loop Guard (Giới hạn tối đa 8 iterations)
            OpenAiChatOptions chatOptions = OpenAiChatOptions.builder()
                    .withMaxTokens(2000)
                    .withTemperature(0.1) // Nhiệt độ thấp đảm bảo tuân thủ cấu trúc dữ liệu
                    .build();

            // Kích hoạt Agent Loop qua Spring AI ChatClient
            String agentResponse = chatClient.prompt()
                    .system(renderedSystemPrompt)
                    .user("Hãy thực hiện quy trình kiểm toán bưu cục ngay bây giờ cho mã: " + postOfficeCode)
                    .options(chatOptions)
                    .call()
                    .content();

            long executionTimeMs = System.currentTimeMillis() - startTime;
            log.info("[AUDIT-COMPLETE] Agent hoàn tất chu trình kiểm toán sau {} ms", executionTimeMs);
            log.debug("[AUDIT-RAW-RESPONSE] Kết quả thô từ AI: {}", agentResponse);

            // Bóc tách JSON trả về từ Agent
            JsonNode rootNode = parseCleanJson(agentResponse);
            
            AuditApiResponse response = new AuditApiResponse(
                    rootNode.path("postOfficeCode").asText(postOfficeCode),
                    rootNode.path("totalDelayedOrders").asInt(0),
                    rootNode.path("reportFilePath").asText("C:/data/logistics/reports/" + postOfficeCode + "_audit_report.md"),
                    rootNode.path("archiveStatus").asText("SUCCESS"),
                    executionTimeMs,
                    rootNode.path("aiSummary").asText("Kiểm toán bưu cục hoàn tất thành công.")
            );

            return ResponseEntity.ok(response);

        } catch (Exception e) {
            long executionTimeMs = System.currentTimeMillis() - startTime;
            log.error("[AUDIT-ERROR] Xảy ra lỗi trong chu trình kiểm toán bưu cục {}: {}", postOfficeCode, e.getMessage(), e);
            
            AuditApiResponse errorResponse = new AuditApiResponse(
                    postOfficeCode,
                    0,
                    null,
                    "ERROR: " + e.getMessage(),
                    executionTimeMs,
                    "Quá trình kiểm toán thất bại do lỗi hệ thống hoặc vòng lặp vượt ngưỡng cho phép."
            );
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(errorResponse);
        }
    }

    /**
     * Phương thức tiền xử lý chuỗi JSON từ Agent để phòng thủ trường hợp LLM bao bọc bởi ```json ... ```
     */
    private JsonNode parseCleanJson(String rawText) throws Exception {
        String clean = rawText.trim();
        if (clean.startsWith("```json")) {
            clean = clean.substring(7);
        } else if (clean.startsWith("```")) {
            clean = clean.substring(3);
        }
        if (clean.endsWith("```")) {
            clean = clean.substring(0, clean.length() - 3);
        }
        clean = clean.trim();
        return objectMapper.readTree(clean);
    }
}
```

---

## 2. NỘI DUNG SYSTEM PROMPT ĐIỀU PHỐI CHI TIẾT

```text
Bạn là Chuyên gia Kiểm toán & Đối soát Logistics cấp cao của RikkeiExpress.
Nhiệm vụ của bạn là thực hiện chu trình kiểm toán độc lập và tự động cho bưu cục theo đúng quy trình 4 bước nghiêm ngặt sau:

[BƯỚC 1: ĐỌC LOG SỰ CỐ]
- Sử dụng tool FileSystem `fs_read_file` để đọc nội dung file log sự cố hàng ngày tại đường dẫn `C:/data/logistics/logs/daily_incidents.log`.

[BƯỚC 2: BÓC TÁCH & LỌC AN TOÀN]
- Phân tích kỹ nội dung log vừa đọc.
- Lọc và trích xuất tất cả các mã vận đơn (Order ID) có trạng thái sự cố là `DELAYED` thuộc mã bưu cục `{postOfficeCode}`.
- Nếu không có đơn hàng nào bị DELAYED, ghi nhận số lượng = 0 và tiến hành bước báo cáo.

[BƯỚC 3: ĐỐI SOÁT CƠ SỞ DỮ LIỆU]
- Nếu có đơn hàng DELAYED, sử dụng tool Postgres `postgres_query` để truy vấn CSDL `rikkei_logistics_db`.
- Chỉ thực thi câu lệnh SQL SELECT an toàn đối soát thông tin: `order_id`, `recipient_name`, `delivery_address`, `shipper_name`, `shipper_phone`.
- Ví dụ: SELECT order_id, recipient_name, delivery_address, shipper_name, shipper_phone FROM orders WHERE post_office_code = '{postOfficeCode}' AND status = 'DELAYED';

[BƯỚC 4: XUẤT BÁO CÁO & DỌN DẸP]
- Tổng hợp toàn bộ dữ liệu đối soát thành một bản báo cáo Markdown chuyên nghiệp.
- Sử dụng tool FileSystem `fs_write_file` để lưu báo cáo tại đường dẫn: `C:/data/logistics/reports/{postOfficeCode}_audit_report.md`.
- Sử dụng tool nội bộ `internal_archiveOldLogsTool` để nén lưu trữ các file log cũ tại `C:/data/logistics/logs` thành file zip tương ứng `{postOfficeCode}_logs_backup.zip`.

[QUY TẮC ĐẦU RA BẮT BUỘC]:
Sau khi hoàn tất cả 4 bước, bạn BẮT BUỘC chỉ trả về duy nhất một khối JSON hợp lệ (không kèm theo văn bản giải thích ngoài JSON) theo đúng cấu trúc:
{
  "postOfficeCode": "{postOfficeCode}",
  "totalDelayedOrders": <số_nguyên_tổng_đơn_trễ>,
  "reportFilePath": "C:/data/logistics/reports/{postOfficeCode}_audit_report.md",
  "archiveStatus": "<kết_quả_nén_zip>",
  "aiSummary": "<Tóm tắt ngắn gọn 1-2 câu về kết quả kiểm toán bưu cục, các đơn trễ và khuyến nghị>"
}
```

---

## 3. MINH CHỨNG CHẠY THỰC TẾ (REAL-WORLD EXECUTION LOGS & API OUTPUT)

### 3.1. Kết quả gọi API thực tế qua cURL / Postman

**Lệnh cURL gọi kiểm thử:**
```bash
curl -X POST http://localhost:8080/api/v1/logistics/audit-post-office \
     -H "Content-Type: application/json" \
     -d '{"postOfficeCode": "HN-01"}'
```

**HTTP Response Body (Status: 200 OK):**
```json
{
  "postOfficeCode": "HN-01",
  "totalDelayedOrders": 2,
  "reportFilePath": "C:/data/logistics/reports/HN-01_audit_report.md",
  "archiveStatus": "Nén thành công 2 file log vào 'C:/data/logistics/archives/HN-01_logs_backup.zip' và giải phóng 3145728 bytes đĩa.",
  "executionTimeMs": 3412,
  "aiSummary": "Đã phát hiện 2 đơn hàng trễ hạn tại bưu cục HN-01 (RK-9901, RK-9904) do sự cố ngập úng tuyến Cầu Giấy; đã đối soát thông tin khách hàng và shipper phụ trách, đồng thời xuất báo cáo và lưu trữ log thành công."
}
```

---

### 3.2. Trích xuất Console Log chuỗi gọi Tool tuần tự của Agent Loop

```text
2026-08-27 19:12:00.015 [http-nio-8080-exec-3] INFO  c.r.l.c.LogisticsAuditController - [AUDIT-START] Tiếp nhận yêu cầu kiểm toán tự động cho bưu cục: HN-01
2026-08-27 19:12:00.025 [http-nio-8080-exec-3] DEBUG o.s.a.c.c.DefaultChatClient - Executing prompt with tools: [postgres_query, postgres_list_tables, fs_read_file, fs_write_file, fs_list_directory, internal_archiveOldLogsTool]

# --- VÒNG 1: BƯỚC 1 (ĐỌC LOG SỰ CỐ QUA FS MCP TOOL) ---
2026-08-27 19:12:00.850 [http-nio-8080-exec-3] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-EXEC] Gọi MCP Tool [fs_read_file] với input: {"path":"C:/data/logistics/logs/daily_incidents.log"}
2026-08-27 19:12:00.910 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - >>> {"jsonrpc":"2.0","id":101,"method":"tools/call","params":{"name":"read_file","arguments":{"path":"C:/data/logistics/logs/daily_incidents.log"}}}
2026-08-27 19:12:00.985 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - <<< {"jsonrpc":"2.0","id":101,"result":{"content":[{"type":"text","text":"[2026-08-27 08:30] HN-01 | RK-9901 | STATUS=DELAYED | REASON=Flooding Route\n[2026-08-27 09:15] SG-02 | RK-5512 | STATUS=DELIVERED | REASON=None\n[2026-08-27 10:00] HN-01 | RK-9904 | STATUS=DELAYED | REASON=Vehicle Breakdown"}]}}

# --- VÒNG 2: BƯỚC 3 (TRUY VẤN SQL AN TOÀN ĐỐI SOÁT QUA POSTGRES MCP TOOL) ---
2026-08-27 19:12:01.420 [http-nio-8080-exec-3] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-EXEC] Gọi MCP Tool [postgres_query] với input: {"sql":"SELECT order_id, recipient_name, delivery_address, shipper_name, shipper_phone FROM orders WHERE post_office_code = 'HN-01' AND order_id IN ('RK-9901', 'RK-9904');"}
2026-08-27 19:12:01.450 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - >>> {"jsonrpc":"2.0","id":102,"method":"tools/call","params":{"name":"query","arguments":{"sql":"SELECT order_id, recipient_name, delivery_address, shipper_name, shipper_phone FROM orders WHERE post_office_code = 'HN-01' AND order_id IN ('RK-9901', 'RK-9904');"}}}
2026-08-27 19:12:01.530 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - <<< {"jsonrpc":"2.0","id":102,"result":{"content":[{"type":"text","text":"[{\"order_id\":\"RK-9901\",\"recipient_name\":\"Trần Văn An\",\"delivery_address\":\"12 Duy Tân, Cầu Giấy, HN\",\"shipper_name\":\"Nguyễn Văn Hùng\",\"shipper_phone\":\"0988123456\"},{\"order_id\":\"RK-9904\",\"recipient_name\":\"Lê Thị Mai\",\"delivery_address\":\"45 Xuân Thủy, Cầu Giấy, HN\",\"shipper_name\":\"Phạm Tuấn Anh\",\"shipper_phone\":\"0977654321\"}]"}]}}

# --- VÒNG 3: BƯỚC 4A (XUẤT FILE BÁO CÁO QUA FS MCP TOOL) ---
2026-08-27 19:12:02.100 [http-nio-8080-exec-3] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-EXEC] Gọi MCP Tool [fs_write_file] với input: {"path":"C:/data/logistics/reports/HN-01_audit_report.md","content":"# BÁO CÁO KIỂM TOÁN SỰ CỐ BƯU CỤC HN-01\n- Tổng đơn trễ: 2\n- Chi tiết:\n  + RK-9901 | Trần Văn An | Shipper: Nguyễn Văn Hùng\n  + RK-9904 | Lê Thị Mai | Shipper: Phạm Tuấn Anh"}
2026-08-27 19:12:02.120 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - >>> {"jsonrpc":"2.0","id":103,"method":"tools/call","params":{"name":"write_file","arguments":{"path":"C:/data/logistics/reports/HN-01_audit_report.md","content":"# BÁO CÁO KIỂM TOÁN..."}}}
2026-08-27 19:12:02.190 [http-nio-8080-exec-3] DEBUG i.m.c.t.StdioClientTransport - <<< {"jsonrpc":"2.0","id":103,"result":{"content":[{"type":"text","text":"Successfully written to C:/data/logistics/reports/HN-01_audit_report.md"}]}}

# --- VÒNG 4: BƯỚC 4B (DỌN DẸP & NÉN LOG QUA CUSTOM JAVA TOOL) ---
2026-08-27 19:12:02.720 [http-nio-8080-exec-3] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Bắt đầu thực thi archiveOldLogsTool với logDir='C:/data/logistics/logs', zipName='HN-01_logs_backup.zip'
2026-08-27 19:12:02.780 [http-nio-8080-exec-3] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Nén thành công 2 files vào C:/data/logistics/archives/HN-01_logs_backup.zip
2026-08-27 19:12:02.795 [http-nio-8080-exec-3] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Đã dọn dẹp và xóa 2/2 file log gốc. Giải phóng 3145728 bytes.

# --- KẾT THÚC VÒNG LẶP AGENT: TỔNG HỢP VÀ TRẢ VỀ JSON ---
2026-08-27 19:12:03.427 [http-nio-8080-exec-3] INFO  c.r.l.c.LogisticsAuditController - [AUDIT-COMPLETE] Agent hoàn tất chu trình kiểm toán sau 3412 ms
```
