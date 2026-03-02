# 1. Automatic Metadata Extraction for Text-to-SQL

---

## a. Database Profiling (Chạy Offline)
Mục đích của bước này là trích xuất và làm giàu siêu dữ liệu (metadata) của cơ sở dữ liệu để tạo ra các bản tóm tắt chi tiết cho từng trường (field).

* **Trích xuất Metadata:** Lấy các thông tin thống kê cơ bản như `cardinality` (số lượng giá trị phân biệt) và số lượng giá trị `null`.
* **Lấy Sample Data:** Trích xuất các mẫu dữ liệu thực tế từ database.
* **Làm giàu bằng LLM:** Đưa metadata và sample data vào LLM để sinh ra bản **Summary (tóm tắt)** chi tiết cho từng field.

---

## b. Schema Linking
Bước này giúp liên kết câu hỏi của người dùng với cấu trúc schema của database một cách chính xác thông qua một vòng lặp tinh chỉnh.

### Đầu vào (Inputs)
* **User Query:** Câu truy vấn ngôn ngữ tự nhiên của người dùng.
* **Schema:** Cấu trúc cơ sở dữ liệu, từ kết quả search metadata và LSH (ra các field thành focused schema), cùng với bản summary (ngắn) của LLM từ bước Database Profiling + description của các field trong bảng metadata.

### Luồng xử lý (Flow)
*Lưu ý: LLM sẽ có tối đa `k` lần retry cho quy trình này.*

1. **Tạo Draft SQL:** Đưa Schema và User Query vào LLM để tạo ra một câu SQL nháp (Draft SQL).
2. **Tìm các cột + bảng liên quan**
   * Trích xuất các **'literal'** (tên riêng, giá trị cụ thể, v.v.) từ câu Draft SQL.
   * Sử dụng thuật toán **LSH (Locally-Sensitive Hashing)** để tìm kiếm các giá trị literal này trong database.
   * Xác định chính xác giá trị này đang nằm ở cột nào và thuộc bảng nào.
3. **Vòng lặp tinh chỉnh (Rewrite Loop):**
   * Cung cấp thông tin mapping của các literal (thuộc cột/bảng nào) cho LLM và yêu cầu LLM viết lại câu Draft SQL sử dụng đúng các cột vừa tìm được.
   * **Điều kiện dừng:** Nếu tất cả các literal đã match thành công vào các fields trong câu draft, vòng lặp sẽ dừng. Nếu chưa, tiếp tục loop lại quy trình (trong giới hạn `k` lần).
4. **Đầu ra (Output):** Trả về danh sách các fields (gọi là `fieldsQ`) được tham chiếu (reference) trong câu Draft SQL đã qua chỉnh sửa.

**Fallback**: Nếu sau `k` lượt retry mà vẫn chưa xong, thì trả về list `fieldsQ` ở đợt chạy cuối cùng (maximize recall).

---

## c. FINAL FLOW (Quy trình End-to-End)
Quy trình tổng thể khi hệ thống xử lý một truy vấn thực tế.

1. **Tiếp nhận Query:** Nhận User Query đầu vào.
2. **Chạy Schema Linking:** Thực thi luồng Schema Linking (ở Phần 2) để lấy ra danh sách các trường liên quan (`fieldsQ`).
3. **Truy xuất Profiling Summary:** Lấy ra các bản tóm tắt (dài) (từ bước Database Profiling ở Phần 1) tương ứng cho từng field nằm trong danh sách `fieldsQ`.
4. **Tạo Final SQL:** Kết hợp **User Query**, **DB Profiling Summary** của các fields liên quan, và **Output Schema Linking**. Đưa toàn bộ ngữ cảnh này vào LLM để sinh ra câu **SQL Final** chuẩn xác nhất.

---

# 2. ReForCE: Self-Refinement Agent with Consensus Enforcement and Column Exploration

---

## I. DB Information Compression
* **Đặc điểm:** Paper khẳng định việc bỏ Compression sẽ làm kết quả drop sâu nhất trên benchmark Spider 2.0.
* **Đánh giá thực tế:** Kỹ thuật này tập trung vào việc gom nhóm các bảng có tên và schema tương tự (Ví dụ: `SESSIONS_20160801`, `SESSIONS_20160802`). 
* **Quyết định:** **Ignore** (Bỏ qua) vì không phù hợp với cấu trúc dữ liệu hiện tại của hệ thống.

---

## II. Self-Refinement
Yêu cầu LLM viết SQL dưới dạng **CTEs (Common Table Expressions)** để dễ dàng truy vết và sửa lỗi logic. Sau khi LLM gen SQL, kết quả sẽ rơi vào 3 kịch bản:

1.  **Ra dữ liệu:** Chuyển sang phase **Majority Voting**.
2.  **Lỗi (Execution Error):** Gắn Query cũ + Thông báo lỗi cho LLM để yêu cầu sửa lại.
3.  **Chạy thành công nhưng không ra dữ liệu (Empty Result):** Nghi ngờ lỗi logic, yêu cầu LLM kiểm tra và sửa lại.

> **Lưu ý:** Cần thiết lập `limit` số lần retry để tránh vòng lặp vô hạn.

---

## III. Majority Voting (Cơ chế đồng thuận)
Mục tiêu là chạy thử nghiệm nhiều lần để tìm ra câu truy vấn đáng tin cậy nhất dựa trên kết quả trả về.

### Quy trình:
1. Chạy song song **N lần** để thu được N câu SQL khác nhau.
2. Thực thi toàn bộ N câu SQL này để lấy kết quả thực tế từ database.
3. **Group kết quả:** Đếm số lượng query cùng trả về một tập kết quả giống nhau.

### Các kịch bản phản hồi:
* **Trường hợp "Clear Winner":** Nếu có một kết quả chiếm đa số phiếu bầu -> Chọn ngẫu nhiên một trong các SQL query tạo ra kết quả đó để trả về cho User.
* **Trường hợp "Tie" (Hòa hoặc phân mảnh):** Nếu có nhiều kết quả có số vote bằng nhau hoặc không có sự đồng thuận rõ rệt -> Trigger phase **Column Exploration**.

*Ví dụ: Query A, B → Kết quả X (2 vote); Query C → Kết quả Y (1 vote); Query D → Kết quả Z (1 vote). Chọn ngẫu nhiên A hoặc B.*

---

## IV. Column Exploration (Iterative)
Chỉ được kích hoạt khi bước **Majority Voting** dính lỗi "Tie" (không tìm được người thắng cuộc).

### Quy trình khám phá:
1.  **Generate Probe Queries:** Cho LLM gen các câu lệnh `SELECT` ngắn, đơn giản để khám phá dữ liệu thực tế (có thiết lập `limit` số lần thử).
2.  **Cập nhật Insight:** Sau khi có đủ dữ liệu từ các câu lệnh khám phá, LLM tổng hợp insight và đưa ngược vào prompt.
3.  **Re-run Flow:** Chạy lại toàn bộ luồng **Majority Voting** từ đầu với các thông tin bổ sung từ bước Exploration.

### Kết quả cuối cùng:
* Nếu sau khi Exploration vẫn xảy ra tình trạng "Tie", hệ thống sẽ **chọn ngẫu nhiên** (bằng code) một trong các câu query trong đợt chạy lại để trả kết quả cho User.

## V. END TO END FLOW
Quy trình vận hành tổng thể của Agent từ khi nhận Query đến khi trả kết quả cuối cùng:

1.  **Tiếp nhận Query:** Hệ thống nhận câu hỏi từ người dùng.
2.  **Khởi tạo N Trials (Parallel):** * Chạy song song `N` luồng xử lý độc lập.
    * Mỗi luồng áp dụng cơ chế **Self-Refinement** (sử dụng CTEs, sửa lỗi dựa trên Execution Error hoặc Empty Result).
3.  **Thực thi Majority Voting:**
    * Tập hợp kết quả từ `N` trials.
    * Phân nhóm và đếm số vote cho từng tập kết quả trả về.
4.  **Kiểm tra điều kiện dừng (Winner Check):**
    * **Nếu có "Clear Winner":** Chọn ngẫu nhiên 1 SQL tương ứng với kết quả thắng cuộc -> **END**.
    * **Nếu "Tie" (Hòa/Phân mảnh):** Kích hoạt bước tiếp theo.
5.  **Column Exploration & Re-run:**
    * LLM thực hiện các câu lệnh `SELECT` ngắn để khám phá dữ liệu.
    * Inject insight thu được vào prompt ban đầu.
    * **Quay lại Bước 2** (Chạy lại Majority Voting với ngữ cảnh mới).
6.  **Kết thúc (Final Decision):**
    * Sau khi đã chạy lại luồng Exploration mà vẫn xảy ra tình trạng "Tie", hệ thống sẽ dùng code chọn ngẫu nhiên một trong các query của đợt chạy cuối cùng để trả về -> **END**.


### Biểu đồ luồng (Mermaid Flowchart)

```mermaid
graph TD
    A[User Query] --> B[N Parallel Trials <br/>+ Self-Refinement]
    B --> C{Majority Voting}
    C -- Clear Winner --> D[Return SQL & Result]
    C -- Tie / No Consensus --> E[Column Exploration]
    E --> F[Inject Insight & Re-run]
    F --> G[N Parallel Trials <br/>+ Self-Refinement]
    G --> H{Majority Voting}
    H -- Clear Winner --> D
    H -- Still Tie --> I[Random Selection by Code]
    I --> D
    D --> J((END))
```
---
# 3. AutoLink: Autonomous Schema Exploration and Expansion for Scalable Schema Linking

---

## I. Tổng quan hệ thống
Hệ thống sử dụng bảng **Metadata** và **Database gốc** làm nguồn dữ liệu để LLM thực hiện các tác vụ tự trị (Autonomous). 

* **Scratchpad (Sổ tay ghi chép):** Một tệp (ví dụ: `.md`) để LLM ghi lại các bảng và cột đã khám phá. 
* **Nguyên tắc cốt lõi:** Khi gen SQL cuối cùng để trả lời câu hỏi, LLM **chỉ được phép** sử dụng các bảng/cột đã được ghi nhận trong Scratchpad.

---

## II. Danh sách công cụ (Tools List)
LLM được cấp quyền truy cập các công cụ sau để chủ động tìm kiếm schema:

| Công cụ | Mô tả chức năng |
| :--- | :--- |
| `explore_schema` | Khai phá dữ liệu trực tiếp trên DB gốc. Dùng để xem cấu trúc bảng (schema) hoặc truy vấn thử để xem dữ liệu thực tế (sample data). |
| `retrieve_schema` | Thực hiện tìm kiếm ngữ nghĩa (Semantic Search) trên bảng Metadata để tìm các bảng/trường liên quan. |
| `verify_schema` | Viết SQL thử nghiệm để kiểm tra xem thông tin trong Scratchpad có đủ để trả lời câu hỏi của người dùng hay chưa. LLM chỉ được phép gen ra SQL dựa trên thông tin trong Scratchpad |
| `add_schema` | Cập nhật, ghi chép các thông tin schema đã xác minh vào Scratchpad. |

---

## III. Cơ chế Majority Voting & Xử lý Tie
AutoLink cũng sử dụng Majority Voting tương tự như ReForCE, nhưng có cách tiếp cận khác biệt khi xảy ra tình trạng hòa (Tie).

### 1. Quy trình ban đầu
* Chạy song song nhiều lần để thu được tập hợp các câu SQL.
* Group theo kết quả trả về để tìm người thắng cuộc (Clear Winner).

### 2. Xử lý khi có "Tie" (Hòa)
Thay vì chạy lại toàn bộ luồng như ReForCE, AutoLink thực hiện cơ chế **Pairwise Ranking**:

1.  **Lọc ứng viên (S_tie):** Chọn ngẫu nhiên 1 SQL query đại diện từ mỗi nhóm kết quả đang hòa nhau. Tập hợp các query này tạo thành bộ `S_tie`.
2.  **Pairwise Wins:** Đưa các cặp query trong `S_tie` vào prompt cho LLM. Yêu cầu LLM so sánh từng cặp và quyết định query nào tối ưu hơn cho câu hỏi của người dùng. (Đưa toàn bộ các thông tin y như lúc gen ra SQL. (câu hỏi của user + data trong scratchpad) + candidate SQL + kết quả của cặp SQL đấy)
3.  **Lựa chọn cuối cùng:** Tổng hợp điểm số từ các lượt so sánh. Query có tổng điểm cao nhất (nhiều lượt thắng nhất) sẽ được chọn để trả về cho người dùng.

---

## IV. Luồng thực thi (Step-by-Step)
1.  **Exploration Phase:** LLM sử dụng `explore_schema` và `retrieve_schema` để tìm kiếm thông tin, sau đó dùng `add_schema` để cập nhật Scratchpad.
2.  **Verification Phase:** LLM dùng `verify_schema` để kiểm tra độ tin cậy của thông tin trong Scratchpad.
3.  **Generation & Voting:** Gen N kết quả dựa trên Scratchpad và thực hiện Majority Voting.
4.  **Consensus/Tie-break:** Trả về kết quả nếu có winner, hoặc thực hiện so sánh cặp (Pairwise) nếu bị tie để chọn ra câu SQL tốt nhất.

---
# 4. DIVER: A Robust Text-to-SQL System with Dynamic Interactive Value Linking and Evidence Reasoning

Tách task ra thành 3 agent:
- 1 agent để breakdown query thành các subquestions (break up agent)
- 1 agent để, với từng subquestions, chạy tool để tìm đúng các bảng/cột (look up agent )
- 1 agent để tổng hợp và đưa ra kết quả (evidence agent)

## Chi tiết về look up (core agent)
### Có các tools để tương tác:
- value_in: Kiểm tra data có xong bảng/cột gì không
- uniq_value: Trả về các giá trị unique trong 1 cột của 1 bảng nào đấy (max 20)
- sim_value_in: fuzzy search 1 giá trị trong bảng/cột
......

### Cơ chế CoTF (Chain of Thoughts and Facts)
- Mỗi thought cần phải có 1 tool_call ngay sau đấy, để verify từng thought (kết quả ra sao, thought có ok không)
- Truyền toàn bộ string CoTF vào LLM ở mỗi turn

---




