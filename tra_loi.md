# Trả lời bài C4 - Quay lui mà giữ dòng của mình

## Các lệnh đã gõ và kết quả

### 1. Dựng repo luyện tập
```bash
cd C4/starter
node tao_repo.js --lam-lai
```
**Kết quả:**
```
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

### 2. Xem trạng thái repo
```bash
cd todo-c4
git status --short
```
**Kết quả:**
```
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```bash
git log --oneline
```
**Kết quả:**
```
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

### 3. Xem agent đã đổi những tệp nào
```bash
git diff
```
**Kết quả:**
```
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

**Phân tích:** Agent đã đổi tên trường `due` thành `dueDate` trong `src/tasks.js` và sửa test trong `test/filters.test.js` để khớp với thay đổi đó. Điều này làm hỏng 2 test vì hàm `overdue` vẫn dùng tên trường `due`. Dòng của Nam trong `src/app.js` (in thời điểm cập nhật) vẫn còn nguyên.

### 4. Bỏ phần agent sửa, giữ dòng của Nam
```bash
git restore src/tasks.js test/filters.test.js
```
**Kết quả:** (không có lỗi, file đã được restore)

```bash
git status --short
```
**Kết quả:**
```
 M src/app.js
```

### 5. Commit dòng của Nam
```bash
git add src/app.js
```
**Kết quả:** (không có lỗi, file đã được staged)

```bash
git commit -m "In thời điểm cập nhật"
```
**Kết quả:**
```
[main ee37441] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

### 6. Kiểm tra trạng thái cuối cùng
```bash
git log --oneline
```
**Kết quả:**
```
ee37441 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```
**Kết quả:** (không in gì, working tree clean)

```bash
node --test
```
**Kết quả:**
```
✔ 09:00 ngày 07/12: chỉ T1 quá hạn (5.9188ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.2991ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (3.1539ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.8444ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 142.0364
```

### 7. Tự kiểm với script
```bash
cd ..
node kiem_tra.js
```
**Kết quả:**
```
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```

## Giải thích

1. **Vấn đề:** Agent đã đổi tên trường `due` thành `dueDate` trong `src/tasks.js` và sửa test tương ứng, nhưng hàm `overdue` trong `src/filters.js` vẫn dùng tên trường `due`, khiến 2 test fail.

2. **Giải pháp:** Sử dụng `git restore` để bỏ các thay đổi của agent trên `src/tasks.js` và `test/filters.test.js`, giữ nguyên dòng của Nam trong `src/app.js`.

3. **Tại sao không dùng `git restore .`:** Lệnh này sẽ restore tất cả các file, bao gồm cả dòng của Nam vừa thêm, làm mất thay đổi cần giữ.

4. **Commit sau khi sửa:** Sau khi restore các file của agent, chỉ còn thay đổi của Nam trong `src/app.js`. Add và commit file này với thông điệp "In thời điểm cập nhật".

5. **Kết quả:** Repo có 2 commit, commit mới nhất chứa dòng in thời điểm cập nhật của Nam, tất cả test đều pass.
