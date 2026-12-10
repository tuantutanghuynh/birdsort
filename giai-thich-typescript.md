# Giải thích code TypeScript — Bird Sort

## Đoạn code gốc

```ts
type Color = number;
type Branch = Color[];
type Board = Branch[];

interface Level {
    id: number;
    branches: Board;
}

const level: Level = {
    id: 1,
    branches: [[0, 1, 1], [1, 0], []]
};

// Trả về màu con chim đầu cành hoặc null nếu cành trống
function topColor(branch: Branch): Color | null {
    if (branch.length === 0) return null;
    return branch[branch.length - 1];
}

// Trường type là nhãn để phân biệt các loại sự kiện
type MoveEvent =
    | { type: 'moved'; from: number; to: number; count: number }
    | { type: 'cleared'; branch: number }
    | { type: 'shaken'; branch: number };

function describe(event: MoveEvent): string {
    switch (event.type) {
        case 'moved':
            // Ở đây TypeScript biết chắc event có "count"
            return `${event.count} chim bay từ cành ${event.from} sang ${event.to}`;
        case 'cleared':
            return `Cành ${event.branch} đã đủ 4 con`;
        case 'shaken':
            return `Cành ${event.branch} bị rung vì đi sai`;
    }
}

console.log(topColor(level.branches[0])); // mong đợi: 1
console.log(topColor(level.branches[2])); // mong đợi: null
console.log(describe({ type: 'moved', from: 0, to: 2, count: 2 }));
console.log(describe({ type: 'cleared', branch: 2 }));
console.log(describe({ type: 'shaken', branch: 1 }));
console.log(!null);
console.log(!1);
console.log(!0);
```

---

## Phần 1: Quy ước "ngôn ngữ" của game (Kiểu dữ liệu)

```ts
type Color = number;    // Quy ước màu bằng số: ví dụ 0 = đỏ, 1 = xanh...
type Branch = Color[];  // 1 cành cây = 1 danh sách các số (các con chim trên cành)
type Board = Branch[];  // Cả bàn chơi = 1 danh sách gồm nhiều cành cây

interface Level {       // Mỗi màn chơi bắt buộc phải có 2 thứ:
    id: number;         // - Màn số mấy
    branches: Board;    // - Danh sách các cành cây
}
```

Hiểu đơn giản như xếp hộp lồng nhau:
- **Màu (`Color`)** là một con số (`0`, `1`, `2`...).
- Nhiều màu xếp thành một **Cành (`Branch`)**.
- Nhiều cành xếp thành một **Bàn chơi (`Board`)**.
- **Màn chơi (`Level`)** gồm số thứ tự màn (`id`) và bàn chơi (`branches`).

---

## Phần 2: Tạo màn chơi mẫu

```ts
const level: Level = {
    id: 1,
    branches: [
        [0, 1, 1], // Cành 0: có 3 con chim (ngoài cùng bên phải là màu 1)
        [1, 0],    // Cành 1: có 2 con chim (ngoài cùng bên phải là màu 0)
        []         // Cành 2: cành trống (0 con chim)
    ]
};
```

> **Lưu ý:** Trong lập trình, vị trí trong mảng luôn đếm từ `0`: cành đầu tiên là `level.branches[0]`, cành thứ hai là `level.branches[1]`, cành thứ ba là `level.branches[2]`.

---

## Phần 3: Hàm `topColor` — Xem màu con chim đứng ngoài cùng

```ts
function topColor(branch: Branch): Color | null {
    if (branch.length === 0) return null; // Nếu cành trống → trả về null
    return branch[branch.length - 1];     // Nếu có chim → lấy con cuối mảng
}
```

- Kiểu trả về `Color | null` (kiểu hợp / union type) nghĩa là: kết quả **hoặc** là một màu chim (`Color`), **hoặc** là `null` (trống).
- Vì mảng đếm từ `0`, phần tử cuối cùng luôn nằm ở vị trí `độ dài - 1`:
  - `level.branches[0]` là `[0, 1, 1]` (dài `3`) → lấy vị trí `3 - 1 = 2` → trả về **`1`**.
  - `level.branches[2]` là `[]` (dài `0`) → rơi vào dòng `if` → trả về **`null`**.

---

## Phần 4: `MoveEvent` & `describe` — Mô tả chuyện vừa xảy ra trong game

Trong game có 3 loại sự kiện, mỗi loại cần dữ liệu khác nhau nên ta gắn cho mỗi loại một nhãn `type` để phân biệt:

- `type: 'moved'` — chim bay → cần biết bay từ cành nào (`from`), tới cành nào (`to`), mấy con (`count`).
- `type: 'cleared'` — cành đã đủ 4 con cùng màu → chỉ cần biết cành nào (`branch`).
- `type: 'shaken'` — người chơi đi sai nên rung cành → chỉ cần biết cành nào (`branch`).

Hàm `describe(event)` dùng `switch (event.type)` để **thu hẹp kiểu (narrowing)** và dịch sự kiện ra câu tiếng Việt:
- Khi `event.type === 'moved'`: TypeScript biết chắc `event` có `count`, `from`, `to`.
- Khi `event.type === 'cleared'` hoặc `'shaken'`: TypeScript biết chắc `event` có `branch`.

> **Gợi ý nhỏ:** Ở đoạn code gốc, nhánh `'shaken'` có chữ `"Cảnh"` (gõ nhầm dấu hỏi), nên sửa thành `"Cành"`.

---

## Phần 5: Kết quả chạy thử (`console.log`) và cái bẫy `!0`

Khi chạy toàn bộ các dòng `console.log`, màn hình sẽ in ra lần lượt:

```text
1
null
2 chim bay từ cành 0 sang 2
Cành 2 đã đủ 4 con
Cành 1 bị rung vì đi sai
true    <-- !null
false   <-- !1
true    <-- !0
```

### Tại sao 3 dòng `!null`, `!1`, `!0` lại cực kỳ quan trọng?

Dấu `!` nghĩa là **"phủ định / kiểm tra xem có rỗng không"**.

Trong JavaScript/TypeScript, cả `null` lẫn số **`0`** đều bị coi là **"giả" (falsy)**, còn số khác `0` (như `1`) là **"đúng" (truthy)**:

| Biểu thức | Kết quả | Giải thích |
| --- | --- | --- |
| `!null` | `true` | `null` là trống → đúng |
| `!1` | `false` | `1` là có chim → không trống |
| `!0` | **`true`** | **BẪY!** `0` cũng bị coi là trống |

Trong game Bird Sort, số **`0` là một màu chim thật**, không phải cành trống. Nếu viết tắt `if (!color)` để kiểm tra cành trống, cứ gặp chim màu `0` là game tưởng nhầm cành đó trống → **gây bug**.

**Quy tắc cần nhớ:** Khi kiểm tra cành trống, **luôn viết rõ `if (color === null)`**, không viết tắt `if (!color)`.

---

## Tóm tắt nhanh 5 khái niệm TypeScript xuất hiện trong bài

| Khái niệm | Ý nghĩa ngắn gọn | Ví dụ trong đoạn code |
| --- | --- | --- |
| **Bí danh kiểu (`type alias`)** | Đặt biệt danh cho một kiểu để dễ đọc | `type Branch = Color[]` |
| **Giao diện (`interface`)** | Bản thiết kế quy định cấu trúc một object | `interface Level { id: number; branches: Board }` |
| **Kiểu hợp (`union type`)** | "Hoặc cái này, hoặc cái kia" (dấu `\|`) | `Color \| null`, `MoveEvent` |
| **Thu hẹp kiểu (`narrowing`)** | Dùng `if` / `switch` để TS biết chính xác kiểu nào | `if (branch.length === 0)`, `switch (event.type)` |
| **Mô-đun (`module`)** | Chia code sang nhiều file bằng `export` / `import` | Tách `types.ts` và `game.ts` |
