# Báo Cáo Lab Day 19: Xây Dựng Hệ Thống GraphRAG Với Tech/EV Company Corpus

## 1. Mục tiêu bài làm

Bài lab này yêu cầu xây một pipeline GraphRAG trên bộ dữ liệu về thị trường xe điện và các công ty công nghệ/EV. Em triển khai hai hướng truy xuất:

- Flat RAG: tìm tài liệu liên quan bằng TF-IDF.
- GraphRAG: trích xuất thực thể và quan hệ thành knowledge graph, sau đó truy vấn bằng entity seed và duyệt graph 2-hop.

Mục tiêu chính của phần đánh giá là so sánh hai cách truy xuất trên 20 câu hỏi benchmark, đặc biệt với các câu hỏi cần nối nhiều thực thể như công ty, chính sách, thị trường, hạ tầng sạc và số liệu tăng trưởng.

## 2. Mã nguồn nộp bài

Các file mã nguồn chính:

- `src/data_loader.py`: đọc và chuẩn hóa 70 tài liệu trong `dataset/`.
- `src/entity_extraction.py`: trích xuất thực thể và quan hệ thành triples. File này hỗ trợ cả rule-based extraction và LLM gateway qua biến `LLM_*`.
- `src/build_index.py`: xây Flat RAG index, knowledge graph, file CSV Neo4j và metrics.
- `src/flat_rag.py`: baseline Flat RAG bằng TF-IDF.
- `src/graph_rag.py`: truy vấn GraphRAG bằng entity seed, duyệt graph 2-hop và gom evidence.
- `src/query.py`: CLI hỏi đáp và so sánh Flat RAG với GraphRAG.
- `src/evaluate.py`: chạy benchmark 20 câu hỏi.
- `src/visualize_graph.py`: tạo ảnh knowledge graph bằng Matplotlib.

Notebook demo:

- `notebooks/lab_day19_graphrag.ipynb`

Lệnh chạy lại toàn bộ:

```bash
pip install -r requirements.txt
python src/build_index.py --use-openai
python src/evaluate.py
python src/visualize_graph.py
```

File `.env.example` đã được đổi sang cấu hình LLM gateway tương thích OpenAI:

```text
LLM_PROVIDER=openrouter
LLM_API_KEY=
LLM_BASE_URL=https://ai-gateway.antco.ai/v1
LLM_MODEL=gemini-3.1-flash-lite-openrouter
```

## 3. Ảnh chụp đồ thị tri thức

Ảnh đồ thị được tạo bằng Matplotlib:

![Knowledge Graph Preview](outputs/graph_preview.png)

Các file graph có thể dùng lại:

- `outputs/knowledge_graph.gexf`: mở bằng Gephi.
- `outputs/knowledge_graph.json`: dùng lại trong Python.
- `outputs/neo4j_nodes.csv` và `outputs/neo4j_relationships.csv`: import vào Neo4j.

## 4. Kết quả build graph

Metrics được lưu tại `outputs/build_metrics.json`.

Kết quả lần chạy hiện tại:

- Số tài liệu: 70.
- Ký tự corpus: 3,553,906.
- Token corpus ước tính: 888,476 tokens, tính xấp xỉ theo `characters / 4`.
- Số triples trích xuất: 4,051.
- Số node trong graph: 1,710.
- Số edge trong graph: 4,051.
- Thời gian build graph và Flat RAG index: 200.13 giây.
- LLM provider cấu hình: `openrouter`.
- LLM base URL: `https://ai-gateway.antco.ai/v1`.
- LLM model cấu hình: `gemini-3.1-flash-lite-openrouter`.
- API requests thành công: 0.
- API failed requests: 70.
- Documents fallback sang rule-based extractor: 70.
- API input tokens: 0.
- API output tokens: 0.
- API total tokens: 0.
- Chi phí API ước tính trong lần chạy này: 0.0 USD.

Ghi chú quan trọng: em đã cấu hình và gọi LLM gateway, nhưng gateway trả về lỗi `429 budget_exceeded`, nên toàn bộ 70 tài liệu phải fallback sang rule-based extractor. Vì vậy kết quả hiện tại là kết quả em chạy được với môi trường thật, nhưng chưa phải graph được trích xuất thành công bằng LLM.

## 5. Bảng so sánh 20 câu benchmark

File kết quả đầy đủ: `outputs/benchmark_20_questions.csv`

Thước đo dùng trong bảng:

- `Flat score`: số keyword kỳ vọng xuất hiện trong kết quả Flat RAG.
- `Graph score`: số keyword kỳ vọng xuất hiện trong kết quả GraphRAG.
- `Kết luận`: hệ nào có keyword score cao hơn.

Đây là đánh giá nhanh bằng keyword, nên khi chấm cuối vẫn nên đọc evidence/path để xem câu trả lời có thật sự đúng ngữ cảnh hay không.

| ID | Câu hỏi | Flat score | Graph score | Kết luận |
|---:|---|---:|---:|---|
| 1 | Why did US EV sales growth slow in Q1 2024 and how was Tesla involved? | 4 | 4 | Tie |
| 2 | Which companies reported strong year-over-year EV sales growth in Q1 2024? | 0 | 6 | GraphRAG better |
| 3 | How do charging infrastructure concerns affect EV adoption in the United States? | 3 | 5 | GraphRAG better |
| 4 | What role do incentives or policy regulations play in EV market growth? | 3 | 5 | GraphRAG better |
| 5 | How are Nikola's hydrogen truck strategy and partners connected? | 4 | 5 | GraphRAG better |
| 6 | What evidence links consumer charging satisfaction to future EV sales? | 3 | 4 | GraphRAG better |
| 7 | How did the Inflation Reduction Act influence EV purchases and infrastructure? | 3 | 4 | GraphRAG better |
| 8 | What does the corpus say about workplace and public chargers in leading EV markets? | 1 | 3 | GraphRAG better |
| 9 | How does BloombergNEF describe global EV market direction in 2024? | 3 | 4 | GraphRAG better |
| 10 | What is the relationship between battery demand, China, and EV manufacturing? | 2 | 4 | GraphRAG better |
| 11 | How do EV price cuts relate to demand and Tesla's market position? | 2 | 4 | GraphRAG better |
| 12 | Which policies or regulations are connected to zero-emission vehicle adoption? | 1 | 3 | GraphRAG better |
| 13 | How do Ford and General Motors appear in the EV market discussion? | 2 | 5 | GraphRAG better |
| 14 | What does the dataset say about charging speed and cost preferences? | 1 | 2 | GraphRAG better |
| 15 | How are public chargers and home charging related to EV ownership? | 2 | 2 | Tie |
| 16 | What are the main adoption barriers mentioned for hesitant EV buyers? | 2 | 1 | Flat RAG better |
| 17 | How does the corpus connect EV adoption with emissions or oil demand? | 3 | 2 | Flat RAG better |
| 18 | Which organizations are sources for EV market analysis in the dataset? | 0 | 0 | Tie |
| 19 | How is California connected to EV regulations and infrastructure in the corpus? | 2 | 3 | GraphRAG better |
| 20 | How does GraphRAG help answer multi-hop questions compared with Flat RAG on this corpus? | 0 | 1 | GraphRAG better |

Tổng kết benchmark:

- GraphRAG tốt hơn: 15/20 câu.
- Flat RAG tốt hơn: 2/20 câu.
- Hòa: 3/20 câu.
- Điểm keyword trung bình Flat RAG: 2.05.
- Điểm keyword trung bình GraphRAG: 3.35.
- Latency trung bình Flat RAG: 2.96 ms/câu.
- Latency trung bình GraphRAG: 228.33 ms/câu.

## 6. Nhận xét cá nhân

Trong lần chạy này, GraphRAG có keyword score cao hơn Flat RAG ở phần lớn câu hỏi vì graph rule-based tạo ra nhiều quan hệ hơn bản LLM cũ. Điều này giúp GraphRAG lấy được nhiều evidence liên quan đến entity như Tesla, United States, California, Ford, General Motors, charging infrastructure và Inflation Reduction Act.

Tuy nhiên, kết quả này cũng có hạn chế. Vì rule-based extractor tạo triples dựa trên entity pattern và keyword rule, một số path trong graph có thể nhiễu hoặc chưa diễn đạt đúng quan hệ ngữ nghĩa. Ví dụ, nếu một câu có nhiều tên riêng cùng xuất hiện, rule-based extractor có thể nối chúng lại bằng một predicate chung, trong khi LLM extraction có khả năng chọn quan hệ chính xác hơn.

Flat RAG vẫn có lợi thế ở tốc độ và những câu hỏi mà đáp án nằm trực tiếp trong một tài liệu dài. GraphRAG chậm hơn vì phải tìm entity seed, duyệt graph 2-hop, chấm điểm evidence và gom graph paths. Đổi lại, GraphRAG cho khả năng giải thích tốt hơn vì có thể chỉ ra đường liên kết giữa các thực thể.

## 7. Kết luận

Em đã hoàn thành pipeline GraphRAG gồm đọc dữ liệu, trích xuất triples, xây knowledge graph, tạo ảnh graph, truy vấn GraphRAG và so sánh với Flat RAG trên 20 câu hỏi benchmark. Với cấu hình gateway hiện tại, API bị giới hạn budget nên hệ thống fallback sang rule-based extraction. Kết quả benchmark vẫn cho thấy GraphRAG có lợi thế khi câu hỏi cần liên kết nhiều thực thể, nhưng chất lượng graph phụ thuộc rất nhiều vào bước trích xuất quan hệ. Nếu có thêm budget API, bước cần cải thiện đầu tiên là chạy lại LLM extraction để giảm nhiễu trong triples và làm graph path chính xác hơn.
