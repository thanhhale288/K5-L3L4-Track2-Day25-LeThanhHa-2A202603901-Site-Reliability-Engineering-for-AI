# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Lê Thanh Hà · MSSV: 2A202603901 · Máy đo (CPU, số lõi, OS, Python): Apple M1 Pro, 10 lõi, macOS 27.0.1, Python 3.13.9

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:

- Availability SLI: tỉ lệ request trả 200 trên tổng request (SLO 99% / 30 ngày). Latency SLI: tỉ lệ request có TTFT ≤ 800 ms (SLO p95 ≤ 800 ms). `good_rate` trong `baseline.json` là tỉ lệ request vừa thành công vừa đạt TTFT.
- Tách TTFT và TPOT vì chúng đo hai việc khác nhau: TTFT là thời gian chờ đến token đầu (prefill, hàng đợi, retry, shedding), TPOT là tốc độ sinh các token sau (decode). Trong `results/baseline.json`, TTFT p95 = 249,2 ms còn TPOT p95 = 11,48 ms/token; một câu 32 token tốn thêm ~0,36 s sau token đầu. Gộp thành một con số "latency" thì mỗi nguyên nhân (hàng đợi hay decode chậm) bị che nhau và alert không chỉ ra được nên sửa chỗ nào.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:

Tính lại từ `results/baseline.requests.jsonl` (137 request, đều thành công): theo cách nearest-rank (phần tử thứ ceil(0,95·n) của dãy đã sắp xếp) p95 = 249,2 ms, **khớp** `baseline.json` (249,2 ms). Cách nội suy tuyến tính (`statistics.quantiles`, inclusive) cho 240,2 ms và exclusive cho 250,0 ms, tức độ lệch đến vài ms chỉ do định nghĩa percentile, không do dữ liệu. Với mẫu 137 request, p95 chỉ dựa vào khoảng 7 request chậm nhất nên dao động giữa các lần chạy: bản starter chạy lại cho 248,1 ms (`results/before/baseline.json`) và 265,6 ms ở một lần chạy trước đó.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):

Budget = 1 − 0,99 = 1%. 30 ngày = 43.200 phút nên budget = 432 phút. Ở 300 req/phút: 432 × 300 = 129.600 request lỗi (bằng 1% của 12.960.000 request trong 30 ngày). `slo.json` giữ nguyên (TTFT p95 ≤ 800 ms, availability 0,99), không nới.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook (success / p95 TTFT ms / amplification):

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0,7681 / 158,3 / 1,0 | 0,0 / không có / 1,0 | 0,8519 / 276,3 / 1,0 |
| + `is_retryable` (429/500/502/503) và `max_attempts` = 3, chưa chờ (`results/before/ablation-v1_retry_only/chaos.json`) | 1,0 / 251,1 / 1,29 | 0,0 / không có / 3,0 | 0,8519 / 275,1 / 1,296 |
| + `backoff_delay` full jitter, tôn trọng retry-after (`ablation-v2_plus_backoff`) | 1,0 / 275,1 / 1,29 | 0,0 / không có / 3,0 | 0,9259 / 2130,7 / 1,321 |
| + `CircuitBreaker` (`ablation-v3_plus_breaker`) | 1,0 / 301,1 / 1,29 | 0,0 / không có / 0,304 | 0,9259 / 2112,3 / 1,284 |
| + `fallback_model` = fallback-small (bản cuối, `results/chaos.json`) | 1,0 / 266,9 / 1,29 | 1,0 / 240,8 / 1,304 | 0,9136 / 2110,7 / 1,37 |

Các dòng ablation được chạy bằng `lab.py chaos --policy` trên bản policy cuối, tắt các hook sau nó (ghi đè `backoff_delay` về 0, `CircuitBreaker.allow` luôn True, `fallback_model` = None). Số liệu có dao động giữa các lần chạy (ví dụ `ratelimit` p95 từ 2104 đến 2172 ms ở các lần chạy bản cuối). Bản cuối đạt ngưỡng: errors và outage success 1,0, amplification ≤ 1,37 (ngưỡng ≤ 1,6).

Đọc bảng: retry cứu `errors` (503 ngẫu nhiên, thử lại là qua) nhưng không cứu `outage` và còn nhân tải lên ×3,0. Breaker kéo amplification của outage xuống 0,304 vì request bị từ chối mà không gọi provider, nhưng success vẫn 0, nên phải có fallback để cứu (success 1,0).

**B2.** Status được retry và lý do:

Retry 429 (rate limit, tạm thời, có `retry-after`), 500/502/503 (lỗi phía provider, thường tạm thời). Không retry 504 vì đó là timeout phía client: request đã tiêu hết ngân sách latency, thử lại chỉ làm TTFT vượt SLO và giữ slot lâu hơn. Không retry 4xx khác (400, 401, 403…): lỗi do request hoặc key, gửi lại y hệt sẽ lỗi y hệt, chỉ tốn một lượt gọi provider và làm `amplification` tăng vô ích; riêng 401 lặp lại còn dễ bị coi là dò key. Số lần thử tối đa 3 để amplification vẫn ≤ 1,6 (đo được 1,29–1,37).

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:

Chờ theo `retry-after` làm success tăng từ 0,8519 (starter) lên 0,9136 (`results/chaos.json`) nhưng p95 TTFT tăng từ 276,3 ms lên 2110,7 ms, vượt xa SLO 800 ms. Vì vậy `good_rate` (thành công và đạt TTFT) lại giảm từ 0,8519 xuống 0,8025: những request được "cứu" đều trễ quá SLO. Lựa chọn của mình: giữ cap thời gian chờ ở 1,0 s (`min(retry_after, 1.0)`) để ưu tiên không trả lỗi cho khách, chấp nhận TTFT của các request bị rate limit vượt SLO. Đây là điểm yếu còn lại của bản này: phương án tốt hơn có thể là chuyển ngay sang fallback khi gặp 429 thay vì chờ, nhưng mình chưa đo phương án đó nên không khẳng định.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:

Capacity của `main-large`: 6 slot, thời gian phục vụ trung bình đo ở baseline là 467,5 ms (`results/baseline.requests.jsonl`, `total_ms`), nên 6 / 0,4675 ≈ 12,8 req/s (đề ghi ~15 req/s). Tenant bình thường gửi 8 req/s (baseline) hoặc 5 req/s (fairness), noisy gửi 30 req/s. Mình đặt `tenant_rate_per_s` = 10 và `tenant_burst` = 10 (đủ cho 1 giây tải của một tenant bình thường kể cả khi đến theo Poisson), `max_inflight` = 11 (6 slot cộng một hàng đợi ngắn). Các giá trị đã thử và `shop.good_rate`: rate/burst 8/8: shop đạt 1,0 nhưng `baseline.success_rate` tụt còn 0,8759 vì bucket cắt chính shop 8 req/s; 12/12: baseline về 1,0 nhưng shop chỉ còn 0,78–0,86 vì noisy chiếm slot; 10/10 với `max_inflight` 9: shop 0,917–0,944; 10/10 với `max_inflight` 11: shop 0,944–0,972 (chọn). Lần chạy cuối cùng cho `results/fairness.json`: shop 0,9722. Còn lại một chi phí: baseline success là 0,9927 thay vì 1,0 (bucket thỉnh thoảng cắt một request của shop khi tải Poisson dồn lại).

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:

Trước (`results/before/fairness.json`): không có 503 nào, request xếp hàng trong hàng đợi chung của provider; shop 36 request, good_rate 0,0833, p95 TTFT 9.926 ms, 9 request 504; noisy good_rate 0,0492, p95 9.943 ms. Sau (`results/fairness.json`): shop good_rate 0,9722, p95 TTFT 359,1 ms (35×200, 1×503); noisy good_rate 0,3344 với 196 request bị 429 từ bucket và 7 request bị 503 shed. Cơ chế: provider chỉ có 6 slot, tải đến lớn hơn khả năng phục vụ thì hàng đợi dài vô hạn theo định luật Little (L = λ·W với W tăng theo hàng đợi), nên request nào cũng chờ đến khi timeout rồi trả 504 mà không có ích. Từ chối ngay (429/503, vài ms) giữ độ dài hàng đợi bị chặn, các request được nhận vẫn đạt SLO, và khách bị từ chối có thể thử lại hay giảm tải ngay.

**C3.** Token bucket khi có nhiều replica và bản production:

Bucket của mình nằm trong bộ nhớ của từng tiến trình. Với 3 replica gateway, mỗi replica có bucket riêng nên tenant thực sự được 3 × 10 = 30 req/s, gấp 3 lần giới hạn định đặt, và phụ thuộc vào cách load balancer chia tải. Bản production cần trạng thái dùng chung, ví dụ Redis với một script Lua để thao tác "đọc số token, nạp thêm theo thời gian, trừ token" chạy nguyên tử (không có race giữa các replica). Ngoài ra nên giới hạn theo token đầu vào/đầu ra (TPM) chứ không chỉ theo số request, vì một request LLM dài tốn tài nguyên hơn nhiều so với request ngắn, và provider tính ITPM theo token. Phần này mình trả lời bằng lập luận, chưa chạy thử Redis.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| offered (req/s) | starter goodput | starter p95 TTFT (ms) | bản cuối goodput | bản cuối p95 TTFT (ms) |
|---|---|---|---|---|
| 4 | 3,5 | 157,6 | 3,5 | 157,0 |
| 8 | 6,33 | 368,6 | 6,33 | 279,9 |
| 12 | 11,83 | 625,7 | 11,5 | 464,1 |
| 16 | 5,83 | 1808,6 | 14,67 | 524,6 |
| 20 | 4,0 | 2522,8 | 14,5 | 514,6 |
| 24 | 3,33 | 4654,7 | 14,67 | 541,6 |
| 28 | 2,17 | 7401,0 | 14,83 | 512,0 |

(`results/before/ramp.csv`, `results/ramp.csv`, `ramp_meta.json`.) Starter: đầu gối ở khoảng 12 req/s (goodput đỉnh 11,83), từ bậc 16 req/s goodput sụp (`first_step_below_slo_rps` = 16) và ở 28 req/s chỉ còn 2,17 (18% của đỉnh). Bản cuối: goodput đi ngang ~14,5–14,8 từ 16 req/s trở lên, `max_goodput_rps` = 14,83, ở 28 req/s goodput = 14,83 (100% của đỉnh, ngưỡng ≥ 80%). Đầu gối vẫn ở khoảng 12–16 req/s nhưng sau đầu gối hệ thống không sụp nữa nhờ shedding. Lưu ý: `first_step_below_slo_rps` của bản cuối là 12 vì từ bậc đó `good_rate` < 1 do bucket và shed từ chối bớt request (0,9718 ở 12 req/s), tức đổi một phần availability lấy TTFT đạt SLO cho các request còn lại.

**D2.** Kiểm Little's law:

Little: thông lượng tối đa ≈ S / W với S = 6 slot và W = thời gian phục vụ. Với W = 0,4675 s (`total_ms` trung bình ở baseline) thì 6 / 0,4675 ≈ 12,8 req/s. `max_goodput_rps` đo được là 14,83 req/s, cao hơn lý thuyết khoảng 16%. Mình chưa kiểm chứng nguyên nhân; hai giả thuyết: W thực tế ở trạng thái bão hoà hơi ngắn hơn trung bình ở tải thấp (W tương ứng với 14,83 req/s là 6 / 14,83 ≈ 0,40 s), và một phần request đi qua fallback-small (12 slot, nhưng `fallback_share` của ramp không có trong `ramp.csv` nên mình không xác nhận được). Kết luận vẫn đúng bậc độ lớn: goodput phẳng ở ~14–15 req/s tương ứng với 6 slot đã đầy.

**D3.** Số replica cho 60 req/s và giả định:

Provider: 60 / 14,83 = 4,05 nên cần tối thiểu 5 replica (6 nếu muốn chạy ở ~70% công suất để có dư địa cho spike: 60 / (14,83 × 0,7) ≈ 5,8). Gateway: số request đồng thời cần L = λ·W = 60 × 0,4675 ≈ 28 request; với `max_inflight` = 11 mỗi replica thì cần ≥ 3 replica gateway (28 / 11 ≈ 2,6). Giả định: mỗi replica provider có cùng 6 slot và cùng W, thông lượng tăng tuyến tính theo số replica, load balancer chia đều, không có phụ thuộc chung (ví dụ rate limit ITPM theo key vẫn đủ ở mức này), và bucket theo tenant dùng chung (Redis) như ở C3. Chưa kiểm chứng bằng thực nghiệm.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule:

Burn rate = tốc độ lỗi chia cho budget (1%), nên burn 1 tiêu đúng hết budget 30 ngày (720 giờ). % budget tiêu trong cửa sổ dài = burn × (cửa sổ / 720 giờ).

| Rule | Cửa sổ dài / ngắn | Burn | % budget tiêu trong cửa sổ dài | Severity |
|---|---|---|---|---|
| page-fast | 60 / 5 phút | 14,4 | 14,4 × 1/720 = 2% | page |
| page-slow | 360 / 30 phút | 6 | 6 × 6/720 = 5% | page |
| ticket-chronic | 4320 / 360 phút (3 ngày / 6 giờ) | 1 | 1 × 72/720 = 10% | ticket |

Cửa sổ ngắn bằng khoảng 1/12 cửa sổ dài: cửa sổ dài tránh bị đánh thức vì spike ngắn, cửa sổ ngắn giúp rule tắt nhanh khi sự cố đã qua. Kết quả `results/alerts.json`: fast_burn được page sau 34 phút (burn thực 25 nên cửa sổ 60 phút vượt 14,4 sau khoảng 14,4/25 × 60 ≈ 35 phút), slow_burn được page sau 273 phút, chronic được ticket sau 2200 phút và không bị page, blip (3 phút, 30% lỗi, tiêu 0,29% budget) không bị page, `noise_pages` = 0.

**E2.** Runbook cảnh báo page nhanh (`page-fast`):

- **Triệu chứng:** burn rate ≥ 14,4 ở cả cửa sổ 60 phút và 5 phút, tức đang tiêu ≥ 2% budget tháng mỗi giờ.
- **Xem gì (log JSON, `*.requests.jsonl`):** đếm theo `status` và `reason` (`provider_503`, `breaker_open`, `shed`, `tenant_rate_limit`); `tenant` để xem một tenant có chiếm tải không; `model` và `fallback` để biết fallback có đang chạy; `attempts` (nhiều request có attempts > 1 nghĩa là retry nhiều, nguy cơ khuếch đại tải); `ttft_ms`; `correlation_id` để lần theo span.
- **Giảm thiểu theo thứ tự:** (1) Xác định nguồn: nếu `reason` chủ yếu là `provider_5xx` thì lỗi ở provider; nếu chủ yếu là `shed`/`tenant_rate_limit` thì lỗi do quá tải hoặc một tenant. (2) Provider lỗi: kiểm tra breaker đã mở và `fallback_share` tăng; nếu chưa, bật `fallback_model`. (3) Một tenant chiếm tải: hạ `tenant_rate_per_s` của tenant đó. (4) Quá tải chung: hạ `max_inflight` để từ chối sớm thay vì xếp hàng. (5) Retry đang khuếch đại (`amplification` > 1,6): giảm `max_attempts`.
- **Escalate:** nếu sau 15 phút giảm thiểu mà cửa sổ 5 phút vẫn trên 14,4, hoặc nếu lỗi nằm ở provider và không có fallback chạy được, gọi on-call của provider và quản lý sự cố.
- **Đóng:** khi burn của cửa sổ 5 phút xuống dưới 14,4 và lỗi ổn định dưới ngưỡng ít nhất 30 phút; ghi lại phần budget đã tiêu và tạo postmortem nếu tiêu ≥ 2% budget.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):

*Lưu ý: nguyên nhân gốc dưới đây là **giả định**, vì mô phỏng chỉ cho biết tỉ lệ lỗi 25% kéo dài 60 phút, không cho biết nguyên nhân.*

- **Tóm tắt:** từ phút 7800 của chuỗi 30 ngày mô phỏng (ngày thứ 6, khoảng 10:00), 25% request lỗi trong 60 phút. Cảnh báo `page-fast` bắn sau 34 phút.
- **Tác động:** tiêu 4,66% budget 30 ngày (`results/alerts.json`, `incidents.fast_burn.budget_consumed` = 0,0466). Chưa ghi nhận số khách bị ảnh hưởng thực tế vì đây là dữ liệu mô phỏng.
- **Timeline (phút kể từ lúc bắt đầu):** 0 lỗi bắt đầu tăng lên 25%; ~34 cửa sổ 60 phút vượt 14,4 và `page-fast` bắn; 34–60 on-call xử lý (theo runbook E2); 60 lỗi kết thúc.
- **Nguyên nhân gốc (giả định):** provider trả lỗi 5xx cho một phần request trong một giờ, và gateway thiếu cảnh báo sớm hơn vì phải đợi đủ 34 phút để cửa sổ dài vượt ngưỡng.
- **Điều làm tốt:** cảnh báo đúng loại (page), không có nhiễu (`noise_pages` = 0); retry, breaker và fallback ở Phần B có sẵn nên có công cụ giảm thiểu.
- **Cần cải thiện:** thời gian phát hiện 34 phút gần bằng nửa thời gian sự cố (tiêu thêm budget trước khi page); runbook chưa được diễn tập; chưa có dashboard tập hợp `reason`/`tenant` sẵn.
- **Action item:** (1) Nhóm SRE: thêm bảng tổng hợp `status`/`reason`/`fallback_share` theo phút vào dashboard, tuần này. (2) Chủ dịch vụ gateway: diễn tập runbook E2 mỗi quý. (3) Nhóm SRE: xem lại thêm một rule 30 phút/2 phút (burn 14,4) để giảm thời gian phát hiện, đánh giá bằng cách chạy lại `make burn` và kiểm `noise_pages` = 0.

## Ghi chú dùng AI

Mình dùng Claude Code (Anthropic, mô hình Claude Sonnet 5.5) trong suốt bài làm: để đọc đề và lập kế hoạch, chạy các lệnh `make`/`lab.py`, viết code các hook trong `submission/policy.py` (`is_retryable`, `backoff_delay`, `CircuitBreaker`, `TokenBucket`, `should_shed`, giá trị trong `CONFIG`), viết `submission/alerts.json` và soạn bản nháp báo cáo này. Mình đã kiểm tra lại bằng cách: chạy lại các kịch bản và đối chiếu mọi con số trong báo cáo với `results/` (kể cả `results/before/`), tự tính lại p95 từ `baseline.requests.jsonl`, tự tính lại các phép quy đổi (432 phút, 129.600 request, 2%/5%/10% budget, 6/W) và chạy `python3 -m labkit`. Các nhận định trong B3, C3, D2, D3 và E3 là lập luận hoặc giả định, chưa được đo thực nghiệm; những chỗ đó được ghi rõ trong từng mục.
