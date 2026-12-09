# Day 23 · Báo cáo · nhánh ROBOT

Đặng Long Nhật · MSSV `2A202603483` · Nhánh chính ROBOT

> Bản tham khảo kỹ thuật do Codex thực hiện. Codex viết lời giải, ghi bốn dự đoán trước lần chạy tương ứng, thực hiện thí nghiệm và soạn báo cáo từ kết quả máy sinh.

Môi trường chạy là Python 3.12.16, NumPy 2.3.5 và SciPy 1.17.0 trên Linux x86-64. Các giá trị theo cấu hình là trung bình bốn seed của split và mật độ ghi trong từng bảng. Vì vậy các số đếm FP, FN và IDSW có thể có phần lẻ. Runner ghi thứ tự dự đoán và chạy trong [runs.csv](../../src/robot/results/runs.csv).

## 1. TODO

`python -m pytest -q tests` cho `26 passed, 1 skipped in 0.51s`. `run_lab.py check` gọi được đủ tám TODO. Test skip thuộc bonus re-ID dài hạn.

TODO 4 cần kiểm tra thứ tự áp gate. Với ma trận `[[0.49, 0.51], [0.0, 0.49]]` và ngưỡng `0.5`, nếu Hungarian giải ma trận thô trước, nó chọn hai ô ngoài đường chéo và sau khi lọc chỉ còn một cặp. Đặt chi phí cấm lên ô `0.51` trước khi giải giữ được hai cặp hợp lệ trên đường chéo. TODO 2 dùng dạng Joseph để cập nhật hiệp phương sai và giải hệ tuyến tính cho gain cùng NIS.

## 2. Bộ lọc · thí nghiệm A

**Dự đoán ban đầu**

> Codex dự đoán HOTA tuning normal tốt nhất ở q=1.2, r=0.03 vì Q đủ lớn để theo dịch chuyển lúc robot quay, còn R vừa phải giúp hạn chế chạy theo jitter của box.

Kết quả A ở mật độ `normal`. Runner chọn theo HOTA tuning. [A.csv](../../src/robot/results/A.csv)

| Thiết lập | `q` | `r` | HOTA tuning | HOTA eval | NIS_mean eval |
|---|---:|---:|---:|---:|---:|
| Mặc định | 0.6 | 0.06 | 0.2832 | 0.2938 | 2.5775 |
| Chọn ở A | 1.2 | 0.015 | 0.3230 | 0.3316 | 12.1682 |

`q` nhân chiều cao box để đặt độ lệch chuẩn gia tốc của tâm. Gia tốc của hai chiều kích thước dùng một phần tư mức đó. `r` nhân chiều cao box để đặt độ lệch chuẩn của phép đo bốn chiều. Dự đoán đúng `q`, còn `r=0.03` cho HOTA tuning **0.3067**, thấp hơn **0.3230** tại `r=0.015`. Trong lưới này, tăng trọng số của phép đo giúp box cập nhật bám theo detector khi mô hình vận tốc không đổi phải theo cả chuyển động ảnh.

NIS eval của cấu hình chọn cao hơn kỳ vọng 4 khoảng **8.1682**. Innovation lớn so với hiệp phương sai mà bộ lọc dự báo, nên cấu hình tối ưu HOTA vẫn quá tự tin trên các lần update đã ghép. Gate IoU bỏ các cặp lệch nhiều và phép gán ưu tiên cặp có chi phí thấp. NIS trong CSV vì thế mô tả tập innovation đã qua hai bước chọn cặp.

Hai cấu hình có cùng `q/r=80` cho HOTA tuning gần nhau, **0.3230** tại `(1.2, 0.015)` và **0.3229** tại `(2.4, 0.03)`. NIS_mean tuning tương ứng là **13.0877** và **3.4395**. Khi tăng gấp đôi cả hai độ lệch chuẩn, Q và R tăng theo bình phương, nên gain có thể gần nhau khi covariance đã ổn định. NIS còn chia innovation cho độ bất định tuyệt đối, nên giảm rõ rệt khi covariance tăng. Covariance vận tốc lúc khởi tạo và các cặp ghép cũng có thể làm kết quả lệch khỏi phép nhân tỉ lệ lý tưởng.

## 3. Liên kết · thí nghiệm B

**Dự đoán ban đầu**

> Codex dự đoán thêm CMC vào ByteTrack cho mức tăng HOTA eval normal lớn nhất trong các cặp chỉ khác một thành phần vì bù yaw giữ box qua cổng IoU lúc robot quay. Trong dense, chồng lấp người sẽ làm mức tăng nhỏ hơn.

Các bậc B dùng `q` và `r` chọn ở A. Mỗi cột ghi trung bình bốn seed `eval` của mật độ tương ứng. [B.csv](../../src/robot/results/B.csv)

| Bậc | HOTA normal | IDF1 normal | IDSW normal | HOTA dense | IDF1 dense | IDSW dense |
|---|---:|---:|---:|---:|---:|---:|
| IoU · greedy · 1 tầng | 0.3201 | 0.3749 | 125.25 | 0.2732 | 0.3240 | 223.00 |
| IoU · Hungarian · 1 tầng | 0.3224 | 0.3765 | 122.00 | 0.2738 | 0.3244 | 218.00 |
| ByteTrack 2 tầng | 0.3316 | 0.3741 | 133.50 | 0.2887 | 0.3406 | 221.00 |
| ByteTrack + ngoại hình | 0.3411 | 0.3921 | 123.25 | 0.2930 | 0.3484 | 216.50 |
| ByteTrack + CMC | 0.3863 | 0.4198 | 95.50 | 0.3328 | 0.3767 | 149.75 |
| ByteTrack + ngoại hình + CMC | 0.4026 | 0.4464 | 86.00 | 0.3420 | 0.3880 | 135.25 |

| Một thay đổi trên cùng cấu hình nền | ΔHOTA eval normal | ΔHOTA eval dense |
|---|---:|---:|
| Greedy → Hungarian, IoU một tầng | +0.0023 | +0.0006 |
| Hungarian một tầng → ByteTrack | +0.0092 | +0.0149 |
| Thêm ngoại hình vào ByteTrack | +0.0095 | +0.0043 |
| Thêm CMC vào ByteTrack | +0.0547 | +0.0441 |
| Thêm CMC khi đã có ngoại hình | **+0.0615** | **+0.0490** |
| Thêm ngoại hình khi đã có CMC | +0.0163 | +0.0092 |

CMC cho mức tăng HOTA lớn nhất ở cả hai mật độ khi thêm vào cấu hình đã có ngoại hình. Dự đoán nhận đúng thành phần và xu hướng mức tăng nhỏ hơn trong `dense`, còn cấu hình nền tạo mức tăng cao nhất là ByteTrack có ngoại hình. CMC dời tâm box dự đoán theo yaw để giữ các cặp có IoU đủ lớn. Ngoại hình chỉ được xét sau gate, nên phần bù ảnh còn giúp các cặp có đặc trưng phù hợp tiếp tục có cơ hội ghép. Ở `normal`, DetA tăng từ **0.5019** lên **0.5835** và AssA tăng từ **0.2325** lên **0.2780** khi thêm CMC trên cùng nền có ngoại hình.

Với IoU một tầng, Hungarian cải thiện HOTA eval **0.0023** ở `normal` và **0.0006** ở `dense` so với greedy. Kiểm tra nhanh trên các seed tuning cho thấy phần lớn hàng của ma trận chi phí còn tối đa một ứng viên sau cổng IoU. Hungarian có thể chọn khác khi nhiều track tranh cùng một detection. Trong kết quả này, chênh lệch do thuật toán gán nhỏ hơn tác động của việc đưa box trở lại gần detection bằng CMC.

## 4. Vòng đời · thí nghiệm C

**Dự đoán ban đầu**

> Codex dự đoán ở tuning normal, với max_age=30, n_init=1 cho FP cao hơn n_init=3 vì detection đơn lẻ được xác nhận ngay. Với n_init=3, max_age=60 có thể giảm IDSW so với max_age=5 vì track giữ được ID qua khoảng mất dấu.

So sánh trung bình bốn seed `eval`, mật độ `normal`. Cả hai cấu hình kế thừa ByteTrack, ngoại hình và CMC từ B. [C.csv](../../src/robot/results/C.csv)

| Thiết lập | `n_init` | `max_age` (khung) | HOTA eval | FN eval | FP eval | IDSW eval |
|---|---:|---:|---:|---:|---:|---:|
| Vòng đời mặc định | 3 | 30 | 0.4026 | 1702.25 | 4.25 | 86.00 |
| Chọn ở C | 1 | 30 | 0.4158 | 1476.00 | 4.75 | 97.00 |

C chọn `(1, 30)` vì đạt HOTA tuning **0.4064**. Xác nhận sau một detection giúp xuất track sớm hơn. Trên eval, FN giảm **226.25** trong khi FP tăng **0.50** và IDSW tăng **11.00**. Cả hai hướng trong dự đoán đều xuất hiện trên tuning `normal`. Khi giữ `max_age=30`, đổi `n_init` từ 3 xuống 1 làm FP tăng từ **3.25** lên **4.00**. Khi giữ `n_init=3`, đổi `max_age` từ 5 lên 60 giảm IDSW từ **105.50** xuống **94.00**, đồng thời FP tăng từ **2.25** lên **22.25**. Với `output_coast=0`, các track đang mất đo vẫn có thể đợi ghép lại, nhưng chỉ được xuất sau khi có update. Giữ chúng lâu thêm có thể phục hồi ID cũ hoặc tái kích hoạt nhầm khi có detection khác đi vào vùng dự đoán.

## 5. Lỗi còn lại · diagnose và trình xem

Số sự kiện của `C-chosen` trên bốn seed `tuning`, mật độ `normal`. Hai cờ ngữ cảnh có thể cùng xuất hiện trong một sự kiện. [diagnose_tuning.csv](../../src/robot/results/diagnose_tuning.csv)

| Seed | Đổi ID | `swap_0gap` | `gap_2_29` | `reentry_30plus` | `while_turning` | `lookalike` |
|---:|---:|---:|---:|---:|---:|---:|
| 437895 | 113 | 8 | 57 | 48 | 82 | 17 |
| 96735 | 95 | 10 | 44 | 41 | 56 | 11 |
| 909103 | 153 | 11 | 93 | 49 | 83 | 11 |
| 207702 | 102 | 9 | 52 | 41 | 57 | 8 |
| **Tổng** | **463** | **38** | **246** | **179** | **278** | **47** |

Nhóm `gap_2_29` có nhiều nhất, với **246/463** sự kiện. Cờ đi kèm thường gặp nhất là `while_turning`, có **278/463** sự kiện. Kết quả gợi ý nên kiểm tra các khoảng mất dấu ngắn khi robot quay. Cờ được tính trên cả khoảng lấy lại dấu, nên tự nó chưa xác định nguyên nhân của từng lần đổi ID.

Ở seed **437895**, người **10** đổi ID từ **11 → 20** tại **9.0 s**, với khoảng cách từ lần ghép trước là **3 khung** và `turning=True`. Khung **8.7 s** trong trình xem cho thấy hai track còn nằm cạnh nhau. Đến **9.0 s**, hai box dự đoán chồng lên cùng khu vực và phép gán chẩn đoán ghép người 10 với ID 20. Chuỗi hai khung ở giữa có detection quanh vùng đó nhưng độ chồng với box thật thấp. Cần thêm thông tin phân biệt hai người qua vài khung liên tiếp, chẳng hạn đặc trưng ngoại hình ổn định khi bị che và lịch sử chuyển động của các ứng viên. [diagnose_tuning_events.csv](../../src/robot/results/diagnose_tuning_events.csv)

Trên cùng seed, người **19** đổi ID **19 → 25** ở **16.0 s**, sau khoảng cách **70 khung**. Kiểm tra các khung sát sự kiện cho thấy người này vừa trở lại vùng chấm. Để nhận lại danh tính qua một khoảng dài như vậy, tracker cần lưu đặc trưng của ID cũ và dùng ràng buộc vị trí hoặc vùng nhìn để giảm ghép nhầm người có ngoại hình gần giống. Có thể tái tạo đúng cấu hình của trình xem bằng lệnh `view` ngay sau `diagnose` và trước D.

## 6. Thí nghiệm D · xuất box dự đoán qua khoảng mất đo

**Giả thuyết ban đầu**

> Codex dự đoán output_coast=1 sẽ tăng HOTA trung bình trên tuning normal và dense vì box dự đoán bù được một khung thiếu detection. Dự đoán output_coast=3 kém hơn 1 vì dễ xuất thêm box sai khi người khuất hoặc robot quay. Chọn nhãn bằng trung bình HOTA tuning của hai mật độ.

Chẩn đoán ở C cho thấy nhiều lần mất dấu ngắn. Thí nghiệm D đổi duy nhất `output_coast`, số khung tối đa tiếp tục xuất box của track đã xác nhận dù khung hiện tại chưa ghép được detection. Vòng đời và phép gán kế thừa từ C. Hai lượt thử dùng tuning. Sau đó runner chỉ chạy `D --final` cho `coast-3`, cấu hình có HOTA trung bình cao nhất khi tính đồng trọng số hai mật độ. [D_tuning.csv](../../src/robot/results/D_tuning.csv)

| Nhãn | `output_coast` | HOTA tuning normal | HOTA tuning dense | Trung bình hai mật độ |
|---|---:|---:|---:|---:|
| `C-chosen` | 0 | 0.4064 | 0.3467 | 0.37655 |
| `coast-1` | 1 | 0.4231 | 0.3640 | 0.39355 |
| `coast-3` | 3 | 0.4310 | 0.3745 | **0.40275** |

Tệp `configs/D-coast-3.json` dùng ở lượt tuning đã chốt. [Cấu hình JSON](../../src/robot/configs/D-coast-3.json)

```json
{
  "output_coast": 3
}
```

Kết quả chốt, trung bình bốn seed mỗi split và mật độ. [D.csv](../../src/robot/results/D.csv)

| Thiết lập | HOTA tuning normal | HOTA tuning dense | HOTA eval normal | HOTA eval dense | IDSW eval normal | IDSW eval dense |
|---|---:|---:|---:|---:|---:|---:|
| `C-chosen` | 0.4064 | 0.3467 | 0.4158 | 0.3583 | 97.00 | 155.50 |
| `coast-3` | 0.4310 | 0.3745 | 0.4404 | 0.3877 | 96.75 | 152.00 |

| Mật độ eval | FN trước → sau | FP trước → sau |
|---|---:|---:|
| `normal` | 1476.00 → 1041.50 | 4.75 → 242.75 |
| `dense` | 2555.25 → 1865.25 | 11.25 → 364.25 |

Dự đoán đúng rằng `coast-1` tăng HOTA tuning, nhưng sai về thứ hạng. `coast-3` có nhiều FP hơn trên tuning và vẫn đạt HOTA cao hơn nhờ bù được thêm các khung thiếu kết quả. Trên eval, HOTA tăng **0.0246** ở `normal` và **0.0294** ở `dense`. FN giảm rõ trong cả hai trường hợp, kèm mức tăng FP lớn. Mức IDSW thay đổi ít vì việc xuất thêm box chỉ thay đổi đầu ra đem chấm, còn các cặp update và NIS giữ nguyên. Trường hợp chồng box ở mục 5 vẫn cần cải thiện liên kết để sửa danh tính.

## 7. Metric

Ở B, chuyển từ Hungarian một tầng sang ByteTrack ở `eval normal` làm **MOTA tăng từ 0.5325 lên 0.5553** và **IDF1 giảm từ 0.3765 xuống 0.3741**. FN giảm từ **2315.00** xuống **2181.00**, lớn hơn mức tăng FP từ **0.75** lên **5.25** và IDSW từ **122.00** lên **133.50**, nên tổng lỗi trong công thức MOTA giảm. IDF1 chấm nối ID xuyên suốt chuỗi, nên thêm detection được ghép ở các đoạn ID bị phân mảnh có thể cải thiện độ phủ trong khi điểm nhất quán danh tính giảm. [Kết quả tổng hợp](../../src/robot/results.json)

## Tái lập

Chạy trong `src/robot` với môi trường đã cài `requirements.txt`. `--rerun` kiểm mã đã khóa, test, dấu vết dự đoán và tái tính số liệu A–C cùng mọi lượt D tuning và lượt eval đã chốt.

```bash
python run_lab.py check --mssv 2A202603483
python -m pytest -q tests
python verify.py --mssv 2A202603483 --rerun
```

Khi tạo bộ kết quả mới, ghi nguyên văn từng dự đoán ở trên bằng `run_lab.py predict` trước khi chạy phần tương ứng. Sau A–C, thứ tự lệnh để tái lập chẩn đoán và D là như sau.

```bash
python run_lab.py diagnose --mssv 2A202603483
python run_lab.py view --mssv 2A202603483 --index 0
# Ghi dự đoán D bằng run_lab.py predict D trước các lượt sau.
python run_lab.py D --mssv 2A202603483 --config configs/D-coast-1.json --label coast-1
python run_lab.py D --mssv 2A202603483 --config configs/D-coast-3.json --label coast-3
python run_lab.py D --final --mssv 2A202603483 --label coast-3
```
