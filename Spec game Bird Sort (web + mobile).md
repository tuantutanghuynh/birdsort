# Spec game Bird Sort (web + mobile)

Dec 5, 2026 · @tu

## Tổng quan

Mục tiêu: làm một game xếp chim theo màu (thể loại sort puzzle). Game chạy trên trình duyệt trước, sau đó đóng gói thành app Android, iOS để tuỳ chọn. Viết bằng **Phaser 3 + TypeScript + Vite**, một người làm trong khoảng 6 tuần.

**Phạm vi MVP (bản đầu tiên)**

- 50 màn, độ khó tăng dần, tất cả đều được kiểm chứng là giải được.
- Chọn cành, chuyển chim, chim bay đi khi đủ 4 con cùng màu, thắng màn.
- Undo, thêm một cành phụ, chơi lại màn, gợi ý.
- Lưu tiến độ trên máy, có âm thanh và hiệu ứng cơ bản.

**Ngoài phạm vi MVP**: tài khoản online, bảng xếp hạng, shop, sự kiện theo mùa, quảng cáo. Những thứ này để giai đoạn sau.

**Nền tảng**: web (desktop + mobile browser) trước, rồi Android. iOS chỉ làm khi có máy Mac.

## Luật chơi

Mỗi màn có N cành, mỗi cành chứa tối đa 4 chim. Có K màu, mỗi màu đúng 4 con. Luôn có ít nhất 1–2 cành trống lúc bắt đầu.

1. Chạm một cành có chim: chọn **nhóm chim cùng màu ở đầu cành** (phía ngoài cùng). Các con được chọn nhún lên để báo hiệu.
2. Chạm một cành khác: nếu hợp lệ thì chuyển nhóm sang. Nếu không hợp lệ thì cành rung và bỏ chọn.
3. Nước đi hợp lệ khi cành đích còn chỗ, và cành đích trống hoặc con đầu cành cùng màu.
4. Nếu cành đích chỉ còn ít chỗ hơn số chim được chọn, chỉ chuyển số con vừa đủ, phần còn lại ở yên chỗ cũ.
5. Cành nào có đủ 4 con cùng màu thì cả nhóm bay đi, cành trở thành trống.
6. Hết chim trên mọi cành thì thắng màn.
7. Hết nước đi hợp lệ thì báo "Hết nước đi" và gợi ý Undo, thêm cành hoặc chơi lại.

**Trường hợp biên cần xử lý**

- Chạm lại đúng cành đang chọn: bỏ chọn.
- Chạm cành trống khi chưa chọn gì: không làm gì.
- Đang chạy animation mà người chơi chạm tiếp: khoá input cho tới khi animation xong (hoặc xếp hàng chờ).
- Chuyển chim vào cành trống khi còn cành trống khác: vẫn hợp lệ, nhưng bộ gợi ý không nên đề xuất nước này.

## Tech stack và chuẩn bị

Chọn Phaser + TypeScript vì gần với kiến thức web bạn đã có, chạy ngay trên trình duyệt và đóng gói ra mobile bằng Capacitor. Không cần học engine mới như Unity ngay từ đầu.

| Hạng mục | Công nghệ chọn | Lý do | Phương án thay thế |
| --- | --- | --- | --- |
| Ngôn ngữ | TypeScript | Bắt lỗi kiểu dữ liệu sớm, quen thuộc với dân web | JavaScript thuần |
| Game engine | Phaser 3 | Engine 2D cho web phổ biến nhất, sẵn có tween, input, scene, audio | PixiJS (nhẹ hơn nhưng phải tự làm nhiều), Godot |
| Build tool | Vite | Khởi động nhanh, hot reload, có template Phaser chính thức | Webpack |
| Test logic | Vitest | Chạy chung cấu hình với Vite, test logic không cần mở trình duyệt | Jest |
| Lưu tiến độ | localStorage (web), Capacitor Preferences (app) | Không cần server cho MVP | IndexedDB |
| Đóng gói mobile | Capacitor | Bọc bản web thành app Android/iOS thật | Cordova, chuyển sang Godot |
| Vẽ hình | Figma hoặc Inkscape (vector), Krita | Miễn phí, xuất PNG/SVG | Aseprite (pixel art, có phí) |
| Đóng gói sprite | Free Texture Packer | Gộp nhiều ảnh thành 1 atlas, game nhẹ hơn | TexturePacker (có phí) |
| Âm thanh | Kenney.nl, Freesound, chỉnh bằng Audacity | Miễn phí, giấy phép rõ ràng | sfxr/jsfxr để tự tạo |
| Phát hành web | itch.io hoặc Vercel / GitHub Pages | Miễn phí, chỉ cần upload thư mục build | Netlify |
| Quản lý code | Git + GitHub | Theo dõi lịch sử, đưa vào portfolio | GitLab |

**Phần mềm cần cài**

- [ ] Node.js bản LTS và npm
- [ ] VS Code, extension ESLint và Prettier
- [ ] Git, tạo repo GitHub `bird-sort`
- [ ] Trình duyệt Chrome (dùng DevTools, chế độ giả lập điện thoại)
- [ ] Figma (bản web) hoặc Inkscape, Audacity
- [ ] Android Studio + JDK 17 (chỉ cần từ tuần 6, khi đóng gói Android)
- [ ] Xcode trên máy Mac (chỉ khi làm iOS)

**Tài khoản cần có**

- [ ] GitHub (miễn phí)
- [ ] itch.io (miễn phí, để đăng bản web)
- [ ] Google Play Console: phí một lần 25 USD, cần khi đưa lên Play Store
- [ ] Apple Developer: 99 USD mỗi năm, chỉ khi làm iOS

**Kiến thức cần ôn hoặc học trước**

- [ ] TypeScript cơ bản: class, interface, type, module
- [ ] Mảng và stack: `push`, `pop`, `splice`, sao chép mảng 2 chiều
- [ ] Thuật toán BFS/DFS (dùng cho bộ giải và gợi ý)
- [ ] Phaser: Scene, GameObject, Container, Tween, Input. Nên làm theo tutorial "Making your first Phaser 3 game" trên phaser.io
- [ ] Khái niệm game loop, toạ độ màn hình, scale theo kích thước màn hình

**Tài nguyên cần chuẩn bị**

- [ ] 8–12 kiểu chim, mỗi màu một con. Tự vẽ hoặc lấy asset miễn phí, **không dùng nhân vật Angry Birds** hay hình từ quảng cáo
- [ ] Ảnh nền, ảnh cành cây, icon nút (undo, thêm cành, gợi ý, cài đặt)
- [ ] Âm thanh: chạm, chim nhảy, đi sai, chim bay đi, thắng màn, nhạc nền
- [ ] Font chữ có hỗ trợ tiếng Việt (ví dụ Be Vietnam Pro, Nunito trên Google Fonts)

## Kiến trúc và cấu trúc thư mục

Quy tắc quan trọng nhất: thư mục `core` là TypeScript thuần, **không import Phaser**. Scene chỉ gọi hàm trong `core`, nhận kết quả rồi chạy animation. Nhờ vậy logic test được bằng Vitest mà không cần mở trình duyệt.

&#91;embedded content: kiến trúc · 3 tầng\]

GameScene gọi `move()` trong core, core trả về trạng thái mới và danh sách sự kiện (chim đã di chuyển, nhóm đã bay đi). Scene đọc danh sách đó để biết cần chạy animation nào.

```
bird-sort/
├── public/
│   └── assets/
│       ├── birds/          # birds.png + birds.json (atlas)
│       ├── ui/             # nút, icon
│       ├── bg/             # ảnh nền, cành cây
│       └── audio/          # tap.mp3, hop.mp3, fly.mp3, win.mp3, bgm.mp3
├── src/
│   ├── main.ts             # tạo Phaser.Game, cấu hình scale
│   ├── config.ts           # hằng số: CAPACITY = 4, kích thước, màu
│   ├── core/               # logic thuần, KHÔNG import Phaser
│   │   ├── types.ts
│   │   ├── GameState.ts
│   │   ├── rules.ts
│   │   ├── solver.ts
│   │   └── generator.ts
│   ├── scenes/
│   │   ├── BootScene.ts
│   │   ├── MenuScene.ts
│   │   ├── LevelSelectScene.ts
│   │   ├── GameScene.ts
│   │   └── WinScene.ts
│   ├── objects/
│   │   ├── BranchView.ts   # 1 cành: vị trí, vùng chạm
│   │   └── BirdSprite.ts   # 1 con chim: sprite + animation
│   ├── services/
│   │   ├── SaveService.ts
│   │   └── AudioService.ts
│   └── data/
│       └── levels.json
├── tools/
│   └── build-levels.ts     # script sinh + kiểm tra 50 màn
├── tests/
│   ├── rules.test.ts
│   └── solver.test.ts
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

Khởi tạo dự án: `npm create @phaserjs/game@latest`, chọn template Vite + TypeScript. Sau đó `npm i -D vitest`.

## Mô hình dữ liệu và logic lõi

Mỗi cành là một mảng, phần tử cuối mảng là con chim ở đầu cành. Cả màn chơi là mảng các cành. Mỗi nước đi tạo ra trạng thái mới, không sửa trực tiếp trạng thái cũ, nên Undo chỉ cần lấy lại trạng thái trước trong lịch sử.

```ts
// src/core/types.ts
export type Color = number;          // 0..K-1, map sang sprite trong config
export type Branch = Color[];        // cuối mảng = đầu cành
export type Board = Branch[];

export interface Level {
  id: number;
  capacity: number;                  // = 4
  branches: Board;                   // trạng thái ban đầu
  minMoves: number;                  // số nước tối ưu (từ solver), dùng cho sao
}

export type MoveEvent =
  | { type: 'moved'; from: number; to: number; count: number; color: Color }
  | { type: 'cleared'; branch: number; color: Color };

export interface MoveResult {
  ok: boolean;
  board: Board;
  events: MoveEvent[];
}
```

```ts
// src/core/rules.ts
import { Board, MoveResult, MoveEvent } from './types';

export function topGroup(b: number[]) {
  if (b.length === 0) return null;
  const color = b[b.length - 1];
  let count = 1;
  while (count < b.length && b[b.length - 1 - count] === color) count++;
  return { color, count };
}

export function canMove(board: Board, from: number, to: number, cap: number) {
  if (from === to) return false;
  const a = board[from], b = board[to];
  const g = topGroup(a);
  if (!g || b.length >= cap) return false;
  return b.length === 0 || b[b.length - 1] === g.color;
}

export function move(board: Board, from: number, to: number, cap: number): MoveResult {
  if (!canMove(board, from, to, cap)) return { ok: false, board, events: [] };
  const next = board.map(br => [...br]);       // copy, không sửa board cũ
  const g = topGroup(next[from])!;
  const count = Math.min(g.count, cap - next[to].length);
  next[to].push(...next[from].splice(next[from].length - count, count));
  const events: MoveEvent[] = [{ type: 'moved', from, to, count, color: g.color }];
  const t = next[to];
  if (t.length === cap && t.every(c => c === g.color)) {
    next[to] = [];
    events.push({ type: 'cleared', branch: to, color: g.color });
  }
  return { ok: true, board: next, events };
}

export const isWin = (board: Board) => board.every(b => b.length === 0);

export function isStuck(board: Board, cap: number) {
  for (let i = 0; i < board.length; i++)
    for (let j = 0; j < board.length; j++)
      if (canMove(board, i, j, cap)) return false;
  return !isWin(board);
}
```

**GameState** giữ `board` hiện tại, mảng `history: Board[]` để Undo, `selected: number | null`, số nước đã đi và số lần dùng trợ giúp. Các hàm: `select(i)`, `undo()`, `addBranch()`, `restart()`.

## Tạo màn chơi, độ khó và bộ giải

Màn được sinh sẵn bằng script trên máy bạn, kiểm tra bằng bộ giải, rồi lưu vào `levels.json`. Game không sinh màn lúc người chơi đang chơi, nên màn nào cũng chắc chắn giải được.

**Cách sinh một màn (tools/build-levels.ts)**

1. Tạo túi gồm K màu, mỗi màu 4 con, xáo trộn bằng Fisher–Yates với seed cố định (để sinh lại được y hệt).
2. Chia vào K cành đầy, thêm E cành trống.
3. Loại bỏ nếu có cành đã đủ 4 con cùng màu ngay từ đầu.
4. Chạy bộ giải. Không giải được thì bỏ, sinh lại.
5. Giải được thì ghi lại `minMoves`. Giữ màn nếu `minMoves` nằm trong khoảng của mức độ khó đang cần.

**Bộ giải (solver.ts)**

- Dùng BFS trên không gian trạng thái để tìm số nước ít nhất. Mỗi trạng thái là một `Board`.
- Chuẩn hoá trạng thái trước khi lưu vào `Set` đã duyệt: chuyển mỗi cành thành chuỗi rồi **sắp xếp các cành**, vì thứ tự cành không ảnh hưởng lời giải. Việc này giảm số trạng thái rất nhiều.
- Cắt tỉa: bỏ nước chuyển cả cành đồng màu sang cành trống; chỉ thử một cành trống khi có nhiều cành trống.
- Đặt giới hạn số trạng thái (ví dụ 500.000). Vượt giới hạn thì coi là "quá khó" và bỏ màn đó.
- Cùng bộ giải này dùng cho nút **Gợi ý**: giải từ trạng thái hiện tại và hiện nước đầu tiên. Nếu chạy lâu trên điện thoại thì chuyển sang Web Worker.

**Bậc độ khó (điều chỉnh sau khi chơi thử)**

| Màn | Số màu (K) | Cành trống (E) | Tổng cành | minMoves mục tiêu |
| --- | --- | --- | --- | --- |
| 1–3 (hướng dẫn) | 2–3 | 2 | 4–5 | 3–8 |
| 4–15 | 4–5 | 2 | 6–7 | 10–20 |
| 16–30 | 6–7 | 2 | 8–9 | 20–35 |
| 31–45 | 8–9 | 2 | 10–11 | 30–45 |
| 46–50 | 9–10 | 1–2 | 11–12 | 40+ |

**Chấm sao**: 3 sao nếu số nước ≤ minMoves + 2 và không dùng trợ giúp; 2 sao nếu ≤ minMoves × 1,5; còn lại 1 sao.

## Màn hình, UI/UX, animation và asset

Thiết kế theo khung dọc **1080 × 1920**, dùng chế độ `Phaser.Scale.FIT` + `CENTER_BOTH` để tự co giãn trên mọi màn hình. Cành xếp thành 2 cột giống quảng cáo; nhiều hơn 10 cành thì thu nhỏ chim lại.

**Các màn hình**

| Scene | Nội dung | Chuyển sang |
| --- | --- | --- |
| BootScene | Tải toàn bộ asset, thanh tiến trình | MenuScene |
| MenuScene | Logo, nút Chơi, Cài đặt (âm thanh, rung) | LevelSelectScene hoặc màn đang dở |
| LevelSelectScene | Lưới 50 màn, số sao, màn chưa mở bị khoá | GameScene |
| GameScene | Cành, chim, HUD: số màn, Undo, Thêm cành, Gợi ý, Chơi lại | WinScene |
| WinScene | Sao đạt được, nút Màn tiếp, Chơi lại | GameScene |

**Animation (dùng Tween của Phaser)**

- Chọn: nhóm chim nhảy lên 20px, 120ms.
- Chuyển: chim bay theo đường cong (đường Bezier bậc 2 qua điểm cao giữa 2 cành), mỗi con trễ 60ms, tổng khoảng 350ms. Lật hướng chim khi đổi cột.
- Đi sai: cành rung trái phải 3 lần, 150ms, kèm âm thanh báo sai.
- Bay đi: 4 con lần lượt bay lên ra khỏi màn hình, có hạt sao lấp lánh (particle).
- Thắng: pháo giấy, sao hiện lần lượt.
- Chim đứng yên: chớp mắt ngẫu nhiên mỗi 2–5 giây, cho cảm giác sống động.

**Nguyên tắc UX**

- Vùng chạm của mỗi cành lớn hơn hình cành (tối thiểu 48dp cao), chạm cả vào chim cũng tính là chạm cành.
- Ngoài màu sắc, mỗi loại chim có hình dáng hoặc chi tiết khác nhau (mào, mắt, đuôi) để người mù màu vẫn chơi được.
- Màn 1–3 có bàn tay chỉ hướng dẫn, không cần văn bản dài.
- Rung nhẹ khi chạm trên điện thoại (Capacitor Haptics), tắt được trong Cài đặt.

**Danh sách asset**

| Loại | Số lượng | Quy cách |
| --- | --- | --- |
| Chim | 10–12 loại × 3 trạng thái (đứng, nhắm mắt, bay) | PNG nền trong, 256×256, gộp 1 atlas |
| Cành cây | 2 (trái, phải) | PNG dài, lật ngang để dùng chung |
| Nền | 1–3 cảnh (rừng đêm, ngày, hoàng hôn) | 1080×1920, JPG/WebP |
| Nút và icon | Khoảng 10 | SVG hoặc PNG 128×128 |
| Âm thanh hiệu ứng | 6 | MP3 + OGG, dưới 1 giây |
| Nhạc nền | 1–2 bài | MP3, lặp vô hạn, giấy phép CC0 hoặc CC-BY |

Ghi lại nguồn và giấy phép của từng asset vào file `CREDITS.md`.

## Lưu trữ, tính năng phụ và kiếm tiền

MVP lưu mọi thứ trên máy người chơi, không cần backend. `SaveService` là lớp duy nhất đọc/ghi, bên trong tự chọn localStorage (web) hoặc Capacitor Preferences (app).

```ts
interface SaveData {
  version: 1;                         // tăng khi đổi cấu trúc, để migrate
  unlockedLevel: number;
  stars: Record<number, 1 | 2 | 3>;   // levelId -> số sao tốt nhất
  boosters: { undo: number; extraBranch: number; hint: number };
  settings: { sound: boolean; music: boolean; haptics: boolean };
}
```

**Trợ giúp (booster)**

| Tên | Tác dụng | Giới hạn MVP |
| --- | --- | --- |
| Undo | Quay lại 1 nước | Không giới hạn, nhưng tính vào điểm sao |
| Thêm cành | Thêm 1 cành trống cho màn hiện tại | 1 lần mỗi màn |
| Gợi ý | Nháy sáng cành nguồn và cành đích của nước tốt nhất | 3 lần mỗi màn |

**Kiếm tiền (sau MVP, tuỳ chọn)**: quảng cáo thưởng để nhận thêm trợ giúp (plugin AdMob cho Capacitor), quảng cáo xen giữa sau mỗi 3–4 màn, gói bỏ quảng cáo qua In-App Purchase. Chỉ thêm khi game đã chơi hay, vì quảng cáo làm tăng thời gian xét duyệt và cần chính sách quyền riêng tư.

**Giai đoạn sau nếu muốn dùng backend**: đồng bộ tiến độ và bảng xếp hạng bằng Express + PostgreSQL (stack bạn đã quen), hoặc Firebase/Supabase để nhanh hơn.

## Kiểm thử

Logic được test tự động bằng Vitest; giao diện được test bằng tay trên máy thật theo checklist. Chạy `npx vitest` sau mỗi thay đổi trong `core`.

**Test tự động (tests/rules.test.ts, tests/solver.test.ts)**

- `topGroup`: cành trống trả về null; cành `[1,2,2]` trả về màu 2, 2 con.
- `move` hợp lệ vào cành trống và vào cành cùng màu.
- `move` bị từ chối: cành đích đầy, khác màu, cùng một cành, cành nguồn trống.
- `move` chuyển một phần khi cành đích chỉ còn 1 chỗ mà nhóm có 3 con.
- `move` sinh sự kiện `cleared` khi đủ 4 con cùng màu và cành trở về rỗng.
- `move` không làm thay đổi board cũ (bất biến).
- `isStuck` đúng với một board cố ý bị kẹt.
- `solve` tìm được lời giải cho board dễ và trả về null cho board không giải được.
- Toàn bộ 50 màn trong `levels.json`: mỗi màu đúng 4 con, không cành nào quá 4, và đều giải được.

**Checklist test bằng tay**

- [ ] Chơi qua màn 1–10 trên Chrome desktop và Chrome DevTools giả lập điện thoại
- [ ] Chạm liên tục thật nhanh trong lúc chim đang bay: không bị lỗi, không mất chim
- [ ] Undo nhiều lần liền, kể cả sau khi một nhóm vừa bay đi
- [ ] Tắt app giữa màn rồi mở lại: tiến độ và cài đặt còn nguyên
- [ ] Xoay màn hình, đổi kích thước cửa sổ: bố cục không vỡ
- [ ] Chạy trên ít nhất 1 điện thoại Android thật, đạt khoảng 60 FPS
- [ ] Nhờ 3–5 người chơi thử, ghi lại màn họ bị kẹt hoặc chán để chỉnh độ khó

## Build và phát hành

Web phát hành được ngay khi xong MVP và miễn phí. Android cần thêm Android Studio và phí 25 USD một lần. iOS cần máy Mac và 99 USD mỗi năm.

**Web**

1. `npm run build` tạo thư mục `dist/`.
2. Nén `dist/` thành file zip, upload lên itch.io dạng HTML game; hoặc đẩy lên GitHub rồi nối với Vercel.
3. Thử link trên điện thoại thật trước khi chia sẻ.

**Android (Capacitor)**

1. `npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/preferences @capacitor/haptics`
2. `npx cap init "Bird Sort" com.tu.birdsort --web-dir=dist`
3. `npx cap add android`, sau mỗi lần sửa code chạy `npm run build && npx cap sync`.
4. `npx cap open android` để mở Android Studio, chạy thử trên máy thật qua cáp USB.
5. Khoá hướng màn hình dọc, đặt icon và màn hình chờ (splash) bằng `@capacitor/assets`.
6. Tạo keystore, build file `.aab` đã ký, upload lên Google Play Console.
7. Chuẩn bị cho trang Store: icon 512×512, ảnh bìa 1024×500, 4–8 ảnh chụp màn hình, mô tả, link chính sách quyền riêng tư, khai báo độ tuổi.
8. Chạy thử nội bộ / closed testing theo quy định hiện hành của Google Play cho tài khoản cá nhân (kiểm tra lại yêu cầu số người test và số ngày trước khi nộp), rồi mới đưa lên production.

**iOS (nếu có Mac)**: `npx cap add ios`, mở bằng Xcode, ký bằng tài khoản Apple Developer, upload qua TestFlight rồi gửi duyệt App Store.

## Lộ trình 6 tuần

Làm theo thứ tự: logic trước, hình đẹp sau. Cuối tuần 3 đã có bản chơi được với hình khối màu, dù chưa có hình chim.

| Tuần | Việc chính | Xong khi |
| --- | --- | --- |
| 1 | Cài đặt môi trường, làm tutorial Phaser, viết `types.ts` + `rules.ts` + test | `npx vitest` xanh toàn bộ test của rules |
| 2 | `GameState` (undo, thêm cành), `solver.ts`, `generator.ts`, script sinh 50 màn | Có `levels.json` 50 màn, test kiểm tra tất cả đều giải được |
| 3 | GameScene với hình tròn màu thay cho chim, chọn và chuyển, thắng màn | Chơi hết 1 màn bằng chuột và bằng cảm ứng giả lập |
| 4 | Asset chim, cành, nền; animation bay cong, rung, bay đi; âm thanh | Trông và nghe gần giống quảng cáo, không giật trên điện thoại |
| 5 | Menu, chọn màn, WinScene, sao, SaveService, gợi ý, hướng dẫn màn 1–3 | Người khác tự chơi được từ đầu mà không cần bạn giải thích |
| 6 | Chơi thử với 3–5 người, chỉnh độ khó, build web lên itch.io, đóng gói Android | Có link web công khai và file APK cài được trên điện thoại |

Sau tuần 6: đưa lên Google Play, thêm màn, rồi mới cân nhắc quảng cáo và backend. Repo này cũng có thể ghim trên GitHub làm portfolio, vì có thuật toán BFS, test và kiến trúc tách lớp rõ ràng.
