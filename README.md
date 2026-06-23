# Lab Day 19: GraphRAG Với Tech/EV Company Corpus

Đây là bài triển khai pipeline GraphRAG cho corpus về thị trường xe điện và các công ty công nghệ/EV. Bài làm so sánh hai hướng truy xuất:

- Flat RAG: tìm tài liệu liên quan bằng TF-IDF.
- GraphRAG: xây knowledge graph từ triples, sau đó truy vấn bằng entity seed và duyệt graph 2-hop.

## Cấu trúc thư mục

```text
dataset/                         # 70 tài liệu doc_*.txt
notebooks/lab_day19_graphrag.ipynb
outputs/
  benchmark_20_questions.csv      # bảng benchmark 20 câu hỏi
  build_metrics.json              # số liệu build graph và chi phí
  graph_preview.png               # ảnh knowledge graph
  neo4j_nodes.csv                 # node CSV để import Neo4j
  neo4j_relationships.csv         # relationship CSV để import Neo4j
  triples.csv                     # triples đã trích xuất
src/
  build_index.py
  data_loader.py
  entity_extraction.py
  evaluate.py
  flat_rag.py
  graph_rag.py
  query.py
  visualize_graph.py
REPORT.md
requirements.txt
```

## Cài đặt

```bash
pip install -r requirements.txt
```

Nếu dùng LLM gateway, tạo file `.env` từ `.env.example` và điền key:

```text
LLM_PROVIDER=openrouter
LLM_API_KEY=
LLM_BASE_URL=https://ai-gateway.antco.ai/v1
LLM_MODEL=gemini-3.1-flash-lite-openrouter
```

`LLM_MODEL` là model mặc định. Với gateway hiện tại có thể đổi sang các model khác như:

- `gemini-3.1-flash-lite-openrouter`
- `gemini-3-flash-openrouter`
- `gemini-3-flash`
- `gemini-3.1-flash-lite`

Nếu muốn code thử nhiều model lần lượt, dùng thêm `LLM_MODELS`:

```text
LLM_MODELS=gemini-3.1-flash-lite-openrouter,gemini-3-flash-openrouter,gemini-3-flash,gemini-3.1-flash-lite
```

Khi `LLM_MODELS` được đặt, mỗi document sẽ thử model đầu tiên trước; nếu model đó lỗi thì thử model tiếp theo. Đây là fallback theo danh sách, không phải gọi đồng thời nhiều model.

Code vẫn tương thích với biến `OPENAI_API_KEY` và `OPENAI_MODEL`, nhưng bản này ưu tiên nhóm biến `LLM_*`.

## Chạy lại pipeline

Chạy build bằng LLM nếu gateway còn budget:

```bash
python src/build_index.py --use-openai
```

Nếu API lỗi hoặc hết budget, chương trình tự fallback sang rule-based extractor để vẫn tạo được graph và benchmark.

Chạy benchmark và vẽ graph:

```bash
python src/evaluate.py
python src/visualize_graph.py
```

Chạy thử hỏi đáp:

```bash
python src/query.py "How are Nikola's hydrogen truck strategy and partners connected?"
```

## Kết quả hiện tại

Lần chạy hiện tại đã test nhiều model trong gateway, nhưng tất cả đều trả về `429 budget_exceeded` với thông báo `Current cost: 30.1008..., Max budget: 30`. Vì lỗi xảy ra giống nhau trên nhiều model, nguyên nhân là giới hạn budget của gateway lúc chạy, không phải do bài chỉ hỗ trợ một model. Do đó 70/70 tài liệu fallback sang rule-based extractor.

Số liệu chính:

- Documents: 70.
- Triples: 4,051.
- Graph nodes: 1,710.
- Graph edges: 4,051.
- Build time: 200.13 giây.
- API successful requests: 0.
- API failed requests: 70.
- Estimated API cost: 0.0 USD.

Benchmark 20 câu hỏi:

- GraphRAG better: 15/20.
- Flat RAG better: 2/20.
- Tie: 3/20.
- Average Flat score: 2.05.
- Average Graph score: 3.35.

Chi tiết nằm trong `REPORT.md` và `outputs/benchmark_20_questions.csv`.

## Ghi chú

Kết quả hiện tại là kết quả chạy được trong môi trường thật với budget API hiện có. Nếu gateway được nạp thêm budget, nên chạy lại `python src/build_index.py --use-openai` để tạo graph bằng LLM extraction thay vì rule-based fallback.
