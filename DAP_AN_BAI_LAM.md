
# Phần  1

- `get_llm()` tạo `ChatOpenAI` dùng OpenAI API và `temperature=0.3`.
- `SystemMessage` định nghĩa vai trò/quy tắc; `HumanMessage` chứa câu hỏi của người dùng.
- Mỗi lần gọi Stage 1 độc lập, không có memory hoặc tools.

# Phần 2

-@tool được sử dụng để biến các hàm Python thành Tool mà LLM có thể gọi thông qua Function Calling của LangChain.
- `LEGAL_KNOWLEDGE` là danh sách các dict gồm `id`, `keywords`, và `text`.
- Tool được đưa vào `TOOLS`, bind bằng `.bind_tools()`, rồi thực thi theo tên tool call. (llm_with_tools = llm.bind_tools(TOOLS))

# Phần 3

- `create_react_agent()` tự chạy vòng lặp Think, Act, Observe.
- Tool `search_case_law` đã được thêm và câu hỏi demo có nội dung breach of contract.
- Demo dùng `astream(..., stream_mode="updates")` để hiển thị từng tool call và kết quả.
  Đây là cách debug phù hợp với API LangGraph hiện tại.

# Phần 4

- Privacy specialist, state fields, conditional routing, aggregation, node, và edge đã được thêm.
- Privacy specialist chỉ được gọi khi câu hỏi chứa `data`, `privacy`, `gdpr`, hoặc `dữ liệu`.
- Các specialist được dispatch song song bằng `Send`.

# Phần 5 
## 5.1
```mermaid
sequenceDiagram
    User->>Customer Agent: legal question
    Customer Agent->>Registry: discover legal_question
    Customer Agent->>Law Agent: A2A message + trace_id
    Law Agent->>Registry: discover tax_question
    Law Agent->>Registry: discover compliance_question
    par parallel delegation
        Law Agent->>Tax Agent: A2A message + trace_id
    and
        Law Agent->>Compliance Agent: A2A message + trace_id
    end
    Tax Agent-->>Law Agent: tax analysis
    Compliance Agent-->>Law Agent: compliance analysis
    Law Agent-->>Customer Agent: aggregated response
    Customer Agent-->>User: final response
```
## 5.2
Khi Tax Agent dừng, Law Agent bắt lỗi và vẫn tổng hợp kết quả với thông báo tax analysis
không khả dụng. A2A client retry tối đa 3 lần với exponential backoff.

## 5.3: Thay đổi hành vi Tax Agent

Đã sửa `TAX_SYSTEM_PROMPT` trong `tax_agent/graph.py`:

```text
Keep the answer concise: use no more than 200 words and prioritise the most
material penalties, agencies, and next steps.
```

Sau khi restart Tax Agent, chạy:

```powershell
$env:AGENT_URL="http://localhost:10102"
$env:TEST_QUESTION="What are the tax consequences when a company intentionally avoids taxes on overseas revenue?"
python test_client.py
```

Kết quả thực tế:

- Latency Tax Agent: **5.41 giây**.
- Độ dài phản hồi: **169 từ**, đạt yêu cầu dưới 200 từ.
- Nội dung vẫn giữ các thông tin quan trọng về civil penalty, criminal penalty,
  IRS/DOJ/FinCEN, trách nhiệm cá nhân và statute of limitations.

# Phần 6: Tổng kết và mở rộng

## So sánh 5 Stages

| Stage | Pattern | Khi nên sử dụng | Giới hạn chính |
|---|---|---|---|
| 1 | Direct LLM | Câu hỏi đơn giản, không cần tools | Không có dữ liệu ngoài hoặc memory |
| 2 | LLM + Tools | Cần tra cứu hoặc tính toán đơn giản | Orchestration thủ công, chỉ một vòng |
| 3 | ReAct Agent | Bài toán nhiều bước trong một domain | Tool calls thường chạy tuần tự |
| 4 | Multi-Agent | Nhiều domain, cần xử lý song song | Các agent vẫn nằm trong một process |
| 5 | Distributed A2A | Cần scale và deploy agent độc lập | Vận hành phức tạp, có thêm network latency |

## Câu hỏi ôn tập

### 1. Khi nào nên dùng single agent thay vì multi-agent?

Dùng single agent khi bài toán nhỏ, chỉ thuộc một domain, có ít tools và ưu tiên latency
thấp, dễ debug, dễ triển khai. Dùng multi-agent khi cần chuyên môn hóa, phân quyền, xử lý
song song hoặc scale từng domain độc lập.

### 2. Ưu điểm của A2A so với REST hoặc gRPC thông thường?

A2A chuẩn hóa Agent Card, discovery, task, message, artifact, context và metadata giữa
các agent. REST/gRPC chủ yếu cung cấp transport; đội phát triển vẫn phải tự thiết kế
contract và cách các agent phối hợp.

### 3. Làm thế nào để ngăn infinite delegation loops?

Mỗi A2A message mang `delegation_depth`. Law Agent kiểm tra
`MAX_DELEGATION_DEPTH = 3` và ngừng gọi sub-agent khi đạt giới hạn. Có thể bổ sung timeout,
visited-agent list và tổng request budget.

### 4. Tại sao cần Registry service? Có thể hardcode URL không?

Registry tách task khỏi endpoint, cho phép agent tự đăng ký và đổi địa chỉ mà caller không
cần sửa code. Có thể hardcode URL cho demo nhỏ, nhưng cách này làm tăng coupling và khó
scale, failover hoặc thay phiên bản agent.

## Bài tập nâng cao

| Challenge | Trạng thái | Giải pháp |
|---|---|---|
| Conversation memory | Một phần | `context_id` được truyền qua các A2A hop và dùng làm `thread_id`. Để lưu history thật sự qua nhiều request cần thêm LangGraph checkpointer. |
| Authentication | Chưa bật mặc định | Thêm middleware kiểm tra `Authorization: Bearer <A2A_API_KEY>` và truyền header từ A2A client. |
| Retry logic | Đã hoàn thành | `common/a2a_client.py` retry agent-card request và message request tối đa 3 lần với exponential backoff. |
| Monitoring/observability | Một phần | Logs chứa `trace_id`, `context_id`, depth; client đo latency. Production có thể thêm Prometheus hoặc LangSmith. |

## Bài tập cộng điểm: Latency

`test_client.py` sử dụng `perf_counter()` để đo tổng thời gian từ lúc gửi request đến lúc
nhận kết quả.

Kết quả chạy full Stage 5 với `gpt-4o-mini`:

- Câu hỏi: “If a company breaks a contract and avoids taxes, what are the legal and
  regulatory consequences?”
- End-to-end latency: **46.68 giây**.

Các phương án giảm latency đã áp dụng:

- Tax và compliance chạy song song thay vì tuần tự.
- Tax Agent bị giới hạn câu trả lời dưới 200 từ để giảm output tokens.
- Conditional routing tránh gọi specialist không liên quan.
- Retry chỉ chạy khi request thất bại nên không làm chậm happy path.

Kết quả sau khi tối ưu prompt Tax Agent:

- Tax Agent trực tiếp: **5.41 giây**, **169 từ**.
- Full Stage 5: **46.68 giây**.

Phần lớn latency còn lại đến từ nhiều lần gọi LLM tại Customer Agent, Law Agent và bước
aggregate. Để so sánh chính xác trước/sau cần chạy cùng câu hỏi ít nhất 5 lần và so sánh
median trong cùng điều kiện mạng.
