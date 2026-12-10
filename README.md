<div align="center">

<img src="assets/banner.svg" alt="NextCore Browser: trình duyệt nhiều profile, vân tay riêng, tự động hoá, điều phối AI agent" width="100%">

# NextCore Browser

**Trình duyệt nhiều profile tách biệt, kèm một đội AI agent tự nhận việc, tự chia máy, tự đổi tài khoản khi hết quota và tự nghiệm thu bằng bằng chứng.**

[![Bản mới nhất](https://img.shields.io/github/v/release/kennetvn/nextcore-browser-releases?label=b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t&color=0293DA&style=flat-square)](https://github.com/kennetvn/nextcore-browser-releases/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/kennetvn/nextcore-browser-releases/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=16181D&style=flat-square)](https://github.com/kennetvn/nextcore-browser-releases/releases)
![Nền tảng](https://img.shields.io/badge/n%E1%BB%81n%20t%E1%BA%A3ng-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-0293DA?style=flat-square)
![Giấy phép](https://img.shields.io/badge/gi%E1%BA%A5y%20ph%C3%A9p-th%C6%B0%C6%A1ng%20m%E1%BA%A1i%20%C2%B7%20m%C3%A3%20%C4%91%C3%B3ng-16181D?style=flat-square)

[**Tải về**](#tải-về) · [Có gì mới](#có-gì-mới-ở-03213) · [Trình duyệt](#1-trình-duyệt-tách-biệt) · [Agent](#3-nextcore-terminal) · [Command](#4-nextcore-command) · [Kernel](#5-nextcore-kernel) · [So sánh](#so-sánh) · [Hỏi đáp](#hỏi-đáp) · [English](README.en.md)

</div>

---

> **Repo này chỉ chứa bản cài, ghi chú phát hành và tài liệu giới thiệu.** NextCore Browser là phần mềm thương mại, mã nguồn đóng. Mỗi bản trên trang [Releases](https://github.com/kennetvn/nextcore-browser-releases/releases) trùng từng byte với kênh cập nhật của app; đối chiếu bằng `SHA512SUMS` (cùng sha512 với `latest.yml`, `latest-mac.yml`, `latest-linux.yml`).

## NextCore Browser là gì

Một ứng dụng cho Windows, macOS và Linux, gồm ba lớp:

| Lớp | Làm gì |
|---|---|
| **Trình duyệt** | Mỗi tài khoản một profile: Chromium riêng, vân tay ổn định riêng, proxy hoặc VPN riêng. Hàng trăm tài khoản trên một máy mà không dính nhau. |
| **Đội agent** | Claude Code, Codex, Gemini CLI, Antigravity chạy trong tab của app, trên nhiều máy, nhìn trên một màn hình. **NextCore Command** giao việc và nghiệm thu, **NextCore Kernel** ra quyết định, quota nhiều tài khoản được dùng như một bể chung. |
| **Công cụ cho developer** | MCP và Local API để agent hay script điều khiển mọi thứ trong app; NextCore E2E đo trang web trên profile đã đăng nhập; NEXTCORE DESIGN vẽ giao diện trước khi viết mã. |

<div align="center">
<img src="assets/screens/nb-danh-sach.webp" alt="Màn Quản lý profile: profile chia theo nhóm, mỗi hàng có proxy, mã 2FA và trạng thái" width="860">
<br><sub>Quản lý profile. Ảnh chụp từ app thật, dữ liệu mẫu.</sub>
</div>

## Có gì mới ở 0.3.213

- **Cập nhật vi sai, cài khi thoát:** app tự tải bản mới ở nền, chỉ tải phần khác biệt (khoảng 13 MB thay vì 155 MB), cài im lặng khi bạn thoát; tab terminal đang chạy không bị ngắt.
- **NEXTCORE TERMINAL chế độ IDE:** Chat chạy trên chính phiên CLI của tab, bảng «/» và «@» như CLI, tab «Thay đổi của phiên» xem diff và nhận xét từng dòng, trả lời thẻ câu hỏi của Claude ngay trong khung chat.
- **Ghép máy bằng mã QR**, duyệt bằng mã 6 số, thu hồi máy không dùng nữa. **Hộp thư** trong app để trả lời câu hỏi của agent.
- **Hạn mức Claude 5 giờ / 7 ngày** hiện ngay ở dòng máy; tài khoản `claude setup-token` dùng được ở mọi lối mở Claude, kể cả extension Claude Code trong VS Code / Cursor.
- NCB tập trung vào profile, agent, GROUPCRAWL, CUSTOMERPOST, Automations và NEXTCORE DESIGN; **CRM, PMS và SHEET đã gỡ khỏi app**.

Đầy đủ: [CHANGELOG.md](CHANGELOG.md) · [Releases](https://github.com/kennetvn/nextcore-browser-releases/releases).

## 1. Trình duyệt tách biệt

Mỗi profile tách ba lớp cùng lúc:

| Lớp | Tách bằng gì |
|---|---|
| **Dữ liệu** | Thư mục dữ liệu Chromium riêng: cookie, đăng nhập, Local Storage, IndexedDB, tiện ích |
| **Mạng** | Proxy riêng (HTTP, HTTPS, SOCKS5) hoặc node VPN riêng, có kiểm sống chết và đo độ trễ; proxy 4G tự dựng từ điện thoại Android hoặc modem USB |
| **Danh tính** | Một hạt giống vân tay riêng: màn hình, GPU, số nhân CPU, RAM, Canvas, WebGL, âm thanh, phông chữ suy ra từ đó nên lần mở nào cũng giống lần trước; múi giờ và ngôn ngữ khớp IP |

- **7 ô ghi chú** mỗi profile (tài khoản, mật khẩu, 2FA, email, mật khẩu email, cookie, ghi chú); ô 2FA tự sinh mã 6 số ngay trên hàng.
- **Kho proxy và kho VPN:** dùng chung nhiều profile, đếm lưu lượng; node VPN không ra mạng thì profile không mở, IP thật không lộ.
- **Thao tác hàng loạt, xếp cửa sổ thành lưới, sao lưu `.ncbak` mã hoá AES-256-GCM, thùng rác khôi phục được.**

<div align="center">
<img src="assets/screens/nb-chon-nhieu.webp" alt="Chọn nhiều profile và thao tác hàng loạt" width="760">
</div>

Chi tiết: [NextCore Chromium, vân tay và cách ly profile](docs/trinh-duyet-van-tay.md).

## 2. Tự động hoá và dữ liệu

| Mô-đun | Làm gì |
|---|---|
| **AUTOMATIONS** | Kịch bản 5 khối Nguồn → Hành động → Đích → Lịch → Thông báo, dựng bằng trình tạo 6 bước không cần viết mã. Đăng bài, bình luận, nuôi profile theo lịch; báo kết quả qua Telegram, Discord hoặc webhook. Mục Khám phá cho chạy thử một mẫu trước khi cấu hình. |
| **GROUPCRAWL** | Kho nhóm cục bộ có số liệu: thành viên, nhịp bài đăng, vai trò của từng profile; chấm chất lượng, lọc theo vùng và ngành. |
| **CUSTOMERPOST** | Thu bài khách đang tìm dịch vụ từ các nhóm theo chiến dịch, crawl bằng profile của bạn, lọc theo thời gian, khu vực, danh mục. |
| **GROUPINVEST · EXTENSIONS** | Quản lý mạng lưới nhóm đang vận hành; bộ tiện ích được app tự gán và cập nhật. |
| **AGENT · MEDIA · TOOLS** | Nối khoá API nhiều nhà cung cấp thành chuỗi dự phòng; tạo ảnh và video; tải video hàng loạt, tách lời thoại, chuyển đổi tệp, chạy trên máy bạn. |
| **Email OTP · NEXTCORE SSH** | Tự nhận máy chủ mail, đọc cả hộp thư rác, lấy mã OTP một chạm. SSH nhiều phiên, SFTP, đường hầm cổng thay Xshell. |

> Bạn chịu trách nhiệm tuân thủ điều khoản của các trang web mình sử dụng. NextCore Browser là công cụ quản lý và không thay đổi quy định của nền tảng nào.

## 3. NEXTCORE TERMINAL

NCB **không cài agent nào**: nó dùng Claude Code, Codex, Gemini CLI, Antigravity bạn đã cài và các gói bạn đã mua, rồi lo phần điều phối quanh chúng.

<div align="center">
<img src="assets/screens/nb-terminal.webp" alt="NEXTCORE TERMINAL: cây máy, repo, worktree và tab bên trái; phiên agent bên phải" width="860">
<br><sub>Cây Máy › Repo › Worktree bên trái, phiên agent bên phải. Dữ liệu mẫu.</sub>
</div>

- **Một màn hình cho mọi tab trên mọi máy.** Gõ vào tab của máy khác như gõ trên máy mình. Hộp «Cần người» gom mọi tab đang chờ bạn; `Ctrl+Alt+J` nhảy tới.
- **Chế độ IDE:** Chat và Terminal là cùng một phiên CLI. Bảng «/» liệt kê lệnh thật của engine và skill của dự án, «@» gợi ý tệp, `/model` chọn model và mức suy luận. Tab «Thay đổi của phiên» xem diff gộp và nhận xét từng dòng.
- **Giao issue GitHub bằng một phím** (`Alt+I`). Mỗi tab ghi rõ động cơ, model, tài khoản, hạn mức 5 giờ và 7 ngày còn lại.
- **Quota là một bể chung.** Gần ngưỡng thì đổi tài khoản mà Claude tiếp tục đúng phiên cũ, không đóng tab đang làm dở; cả đội máy dùng trước tài khoản sắp làm mới để quota không bỏ phí.
- **Nhập bằng giọng nói** chạy hoàn toàn trên máy (whisper.cpp), không gửi âm thanh lên đám mây.

<div align="center">
<img src="assets/screens/nb-terminal-tai-khoan.webp" alt="Tài khoản và quota: hạn mức 5 giờ và 7 ngày của từng tài khoản Claude, dự báo chạm ngưỡng, công tắc tự đổi" width="860">
</div>

> NCB chỉ cân bằng giữa các tài khoản và gói **của chính bạn**: không thêm quota, không dùng tài khoản người khác, không đổi giới hạn của nhà cung cấp.

Chi tiết: [NEXTCORE TERMINAL, NextCore Command và cân bằng quota](docs/terminal-command-quota.md).

## 4. NextCore Command

Mỗi tài khoản NextCore có **một** NextCore Command, đặt ở máy chính. Mỗi nhịp nó đọc toàn cảnh: sổ việc, mọi tab trên mọi máy, quota từng tài khoản, khoá tệp; rồi tự giao, theo dõi và nghiệm thu.

```mermaid
flowchart LR
  SRC["Issue GitHub · Sổ việc<br/>Quét tìm việc · Live Chat"] --> CMD
  subgraph MAIN["Máy chính"]
    CMD["NextCore Command<br/>chấm điểm · chọn model<br/>chọn máy, tab, tài khoản · khoá tệp"]
  end
  CMD <-->|trạm, không mở cổng| WA["Máy trạm Windows<br/>Claude · Codex · AGY"]
  CMD <-->|trạm, không mở cổng| WB["Máy trạm macOS<br/>Claude · AGY"]
  CMD <--> API["Khoá API<br/>Agent SDK · Batch"]
  WA & WB & API --> DONE["Báo xong → Đã kiểm → Nghiệm thu<br/>→ Chờ phát hành → Tới tay"]
  DONE -. "kết quả 24 giờ và 7 ngày" .-> CMD
  CMD -. "tình huống" .-> K["NextCore Kernel"]
  K -. "quyết định + mã lý do" .-> CMD
```

| Cơ chế | Cụ thể |
|---|---|
| **Chấm điểm và xếp hàng** | Mỗi việc chấm 4 trục: doanh thu, trải nghiệm người dùng, giảm việc cho người, giúp agent nhanh hơn (tối đa 24 điểm). Việc gần hạn 48 giờ được đẩy lên đầu. Repo khách chấm theo nhãn issue của chính khách. |
| **Chia vai cho đội tab** | Xử lý 50 %, khám phá 30 %, hỗ trợ 20 %; sổ cạn thì tăng khám phá để tự tìm việc (tối đa 3 đề xuất mỗi lượt), sổ đầy thì dồn sức xử lý. |
| **Nhiều động cơ, nhiều máy** | Bạn chọn thứ tự ưu tiên động cơ; động cơ sắp cạn quota tự bị xếp sau. Việc cần macOS chỉ giao máy Mac, việc cần một máy cụ thể thì ghim máy đó. Máy trạm được giữ thức khi còn tab đang làm. |
| **Khoá tệp, bàn làm việc chung** | Đọc khoá trước khi giao để hai agent không sửa trùng chỗ. Nhiều tab cùng một issue trao đổi qua một luồng có cấu trúc: hỏi, trả lời kèm bằng chứng, bàn giao, báo kẹt, quyết định. |
| **Bàn giao 6 bước, chỉ đi tới** | Đang làm → Báo xong → Đã kiểm → Nghiệm thu → Chờ phát hành → Tới tay. Chỉ tính là xong từ «Đã kiểm»: commit trên nhánh chính, CI, số đo. Việc chờ một bản phát hành chứa đúng commit thì giữ lại tới khi bản đó có mặt. |
| **Canh tab chết và kẹt** | Đo tiến triển thật của từng tab, phát hiện tab chết, tab xong mà chưa báo, tab chờ người; máy lỗi được tạm hoãn có thời hạn, việc được giao lại. |
| **Tổng quản, trợ lý, Live Chat** | Trợ lý trên khoá API trả lời theo khuôn cố định: kết luận, ít nhất 3 phương án có chấm điểm, bằng chứng, rủi ro. Bạn nhắn Command qua bong bóng Live Chat. |

**Command không làm:** tự viết mã thay tab thợ, nhập OTP, trả tiền, đổi giá bán, quyết định kinh doanh thay bạn. Không có sự kiện thì ngồi yên và không tốn token.

<div align="center">
<img src="assets/screens/nb-command-luong.webp" alt="NextCore Command: luồng một việc từ lệnh tới tay người dùng" width="760">
</div>

## 5. NextCore Kernel

Kernel là phần tri thức vận hành chạy bên trong NCB, bộ quyết định mà Command, E2E và mọi agent hỏi khi gặp tình huống. Agent nhận về **quyết định, mã lý do và hành động**, không nhận luật.

- **Gần 30 loại tình huống:** chọn model, thiếu công cụ, bàn giao, việc bị chặn, máy ghim đang tắt, CI đỏ, tab treo, app sập, việc lớn cần chia lát, việc lặp lại, tỉ lệ tab, chấm điểm, phạm vi sửa…
- **Chọn model theo rủi ro:** chấm 7 trục, ra 4 hạng: H0 Haiku, H1 Sonnet, H2 Opus, H3 Opus mức suy luận cao nhất. Luật cứng không cho hạ hạng việc chạm tiền hoặc phát hành; model nhỏ không được sửa mã sản xuất.
- **Chính sách ký số, cập nhật mỗi 5 phút** nên cách điều phối được cải thiện mà không cần cài bản mới; mất mạng vẫn quyết định cục bộ tối đa 24 giờ.
- **Học từ kết quả thật:** mỗi quyết định được gắn kết quả sau 24 giờ và 7 ngày (đạt, giao lại, mở lại, báo xong giả), kể cả khi người làm khác đi. Chỉ gửi mã và số đo, không gửi mã nguồn hay chữ tự do.

**NextCore E2E** đo trang web của bạn trên profile thật đã đăng nhập: nhiều khổ màn, sáng tối, màn chạm, mạng chậm; tràn ngang, chữ bị cắt, vùng bấm nhỏ, tương phản, lỗi console, Lighthouse, SEO. Không tự báo xanh khi chưa test gì. Chi tiết: [NextCore Kernel và E2E](docs/kernel-e2e.md).

## 6. Chạy 24/7 không cần người trông

| | |
|---|---|
| **Người gác** | Tiến trình tách rời tự mở lại app khi chết bất thường, giãn dần 3 · 10 · 30 giây, có trần để không mở lặp. |
| **Hộp đen** | Ghi sự cố xuống đĩa ngay lúc xảy ra, đã lọc bí mật; lần mở sau gửi gói chẩn đoán. |
| **Canh luồng chính** | Đo mỗi giây; app đứng quá ngưỡng thì tự chụp hồ sơ CPU đúng chỗ kẹt. |
| **Tự dọn** | Tệp tạm và rác của agent dọn mỗi 6 giờ, không đụng hội thoại hay dữ liệu của bạn. |
| **Cập nhật** | Hai kênh Release và Dev; tải vi sai ở nền, danh sách cập nhật có chữ ký ed25519. |

## 7. NEXTCORE DESIGN

Kho bản vẽ giao diện nằm ngay trong NCB. Nhiều agent vẽ song song qua MCP `ncd_*`, bạn góp ý trên bản vẽ, rồi mới viết mã bám đúng bản vẽ. Mỗi màn đủ 5 trạng thái × 4 khổ máy; nhập từ Penpot, Figma, Sketch, PDF, HTML, SVG; đồng bộ nhiều máy, mã hoá đầu cuối; xuất PNG, SVG, link xem cho người không cài app.

<div align="center">
<img src="assets/screens/nb-ncd-nhap.webp" alt="NEXTCORE DESIGN: trang vừa nhập, hai bảng khổ 1440 và 390" width="860">
</div>

Chi tiết: [NEXTCORE DESIGN](docs/design.md).

## Cho developer

```bash
# Mở profile, nhận wsEndpoint cho Playwright
curl -X POST -H "Authorization: Bearer $NCB_TOKEN" \
  http://127.0.0.1:19880/api/v1/profiles/p_7f3a/start
```

- **Local API và CDP:** Playwright, Puppeteer nối thẳng vào profile. Chỉ nghe `127.0.0.1`, token riêng mỗi máy.
- **MCP có sẵn trong app:** hơn 170 công cụ điều khiển app, cộng gần 80 công cụ trình duyệt `browser_*` cùng tên với Playwright MCP. Kết nối một chạm cho Claude Code, Cursor, VS Code, Antigravity; thư viện MCP cài sẵn máy chủ MCP khác, kể cả trên máy chưa có Node.
- **Một phiên MCP một profile**, nên hai agent không dẫm lên nhau.

Chi tiết: [Local API, CDP và MCP](docs/developer.md).

## So sánh

| | Playwright MCP | Một Chrome nhiều hồ sơ | Framework multi-agent (CrewAI, AutoGen, LangGraph) | NextCore Browser |
|---|---|---|---|---|
| Giữ đăng nhập, proxy và vân tay riêng từng tài khoản | Không | Chung proxy, chung phần cứng | Không có trình duyệt | **Có** |
| Agent CLI thật (Claude Code, Codex, Gemini, AGY) trên nhiều máy | Không | Không | Tự dựng, thường gọi API trong một tiến trình | **Có sẵn, qua trạm** |
| Cân bằng quota nhiều tài khoản, tự đổi khi chạm giới hạn | Không | Không | Không | **Có** |
| Chọn model theo rủi ro, khoá tệp giữa agent | Không | Không | Tự viết | **Có sẵn** |
| Nghiệm thu bám git, CI, số đo | Không | Không | Tự viết | **6 bước có sẵn** |
| Tự phục hồi: mở lại app, hộp đen, canh tab chết | Không | Không | Không | **Có** |
| Kiểm thử trên profile đã đăng nhập | Dựng tài khoản thử | Làm tay | Không | **NextCore E2E** |

Framework multi-agent mạnh ở chỗ linh hoạt cho người tự lập trình. NCB chọn hướng vận hành ngay: phần khó (quota, nhiều máy, khoá, nghiệm thu, tự phục hồi) đã làm sẵn và chạy hằng ngày trong chính đội NextCore.

## Bảo mật và quyền riêng tư

- **Dữ liệu ở lại máy bạn.** Profile, cookie, khoá 2FA nằm trên máy; trạm nhiều máy chỉ chở việc, trạng thái và quota, không chở mật khẩu, 2FA, OTP hay cookie.
- **Bí mật nằm trong kho của hệ điều hành** (DPAPI trên Windows, Keychain trên macOS). Sao lưu và đồng bộ bản vẽ mã hoá AES-256-GCM.
- **Agent làm việc mà không cầm bí mật:** kết quả trả agent tự che mật khẩu, 2FA, cookie; agent gõ mật khẩu vào trang bằng tên ô. Đọc nguyên văn phải gọi lệnh riêng, từng ô một, có ghi nhật ký.
- **Chống lệnh lạ:** phiên chỉ đọc chạy theo danh sách cho phép; thao tác phá huỷ chỉ nhận lệnh từ nguồn tin cậy (chủ tài khoản, issue của chủ, sổ việc), chữ đọc từ web, log, bình luận bị từ chối; trước khi chạy có chụp lại để hoàn tác.
- **Tôn trọng quy ước của khách:** với repo khách, NCB học quy ước hiện có, đề xuất, chờ bạn duyệt rồi mới áp.
- **Local API và MCP chỉ nghe `127.0.0.1`.** Báo lỗ hổng theo [SECURITY.md](SECURITY.md).

## Tải về

**Bản mới nhất: 0.3.213** (08/12/2026), cùng một bản trên cả ba nền tảng. Tải ở [trang Releases](https://github.com/kennetvn/nextcore-browser-releases/releases/latest) hoặc [nextcoreops.com](https://nextcoreops.com/vi/nextcore-browser/).

| Nền tảng | Tệp | Dung lượng |
|---|---|---|
| **Windows** 10 và 11, 64-bit | `NextCoreBrowser-Setup-0.3.213.exe` (cài đặt, tự cập nhật) | 150 MB |
| **Windows** Portable | `NextCoreBrowser-Portable-0.3.213.exe` (không cần cài) | 150 MB |
| **macOS** Apple Silicon | `NextCoreBrowser-0.3.213-mac-arm64.dmg` | 167 MB |
| **macOS** Intel | `NextCoreBrowser-0.3.213-mac-x64.dmg` | 176 MB |
| **Linux** x86_64 | `NextCoreBrowser-0.3.213-linux-x86_64.AppImage` | 186 MB |
| **Linux** Ubuntu, Debian | `NextCoreBrowser-0.3.213-linux-amd64.deb` | 143 MB |

Máy farm Windows cài bằng một dòng PowerShell:

```powershell
curl.exe -L -o "$env:TEMP\ncb-setup.exe" https://api.nextcoreops.com/downloads/nextcore-browser/moi-nhat/windows; & "$env:TEMP\ncb-setup.exe"
```

1. **Tải bộ cài.** Windows có thể hiện màn «Windows bảo vệ máy tính của bạn»: bấm *Thông tin bổ sung* rồi *Chạy dù thế nào đi nữa*.
2. **Đăng nhập NextCore.** App hiện mã, bấm *Cho phép* trên [nextcoreops.com](https://nextcoreops.com).
3. **Lần đầu:** app kiểm máy còn thiếu gì (Claude Code, GitHub, MCP) và hướng dẫn từng bước; máy thứ hai trở đi ghép bằng mã QR.

Kiểm toàn vẹn: tải `SHA512SUMS` cùng bản rồi `sha512sum -c SHA512SUMS`. App tự cập nhật ở nền, chỉ tải phần khác biệt.

## Hỏi đáp

<details>
<summary><b>NextCore Browser có cài sẵn agent AI không?</b></summary>

Không. NCB dùng Claude Code, Codex, Gemini CLI, Antigravity bạn đã cài và các gói bạn đã mua. Phần NCB làm là điều phối: hiển thị, giao việc, nghiệm thu, cân bằng quota.
</details>

<details>
<summary><b>Dữ liệu profile có lên máy chủ không?</b></summary>

Không. Profile, cookie và khoá 2FA nằm trên máy bạn. Máy chủ NextCore lo đăng nhập, giấy phép và quyết định của Kernel; trạm nhiều máy không chở mật khẩu, 2FA, OTP hay cookie.
</details>

<details>
<summary><b>Mất mạng thì sao?</b></summary>

Quyết định của Kernel chạy tiếp bằng bản lưu trên máy tối đa 24 giờ. App cần kết nối tới `nextcoreops.com` ít nhất 3 ngày một lần để giữ phiên đăng nhập.
</details>

<details>
<summary><b>Agent có tự tiêu tiền của tôi không?</b></summary>

Không. Chạy bằng khoá API chỉ bật trong cấu hình app (agent qua MCP không bật được), có trần ngân sách tháng do bạn đặt. Command không trả tiền, không nhập OTP, không đổi giá bán hay quyết định kinh doanh thay bạn.
</details>

<details>
<summary><b>Khác gì CrewAI, AutoGen hay LangGraph?</b></summary>

Đó là thư viện để lập trình viên tự dựng hệ agent. NCB là ứng dụng vận hành có sẵn cho đội agent CLI thật trên máy thật: quota nhiều tài khoản, nhiều máy, khoá tệp, nghiệm thu bám git và CI, tự phục hồi đã làm sẵn. Xem [So sánh](#so-sánh).
</details>

<details>
<summary><b>Tôi dùng NextCore Kernel riêng cho dự án khác được không?</b></summary>

Bạn được dùng Command và E2E cho công việc của mình, trên repo của mình. Kernel chỉ được áp dụng, không được bóc tách hay chưng cất. Xem [LICENSE.md](LICENSE.md).
</details>

<details>
<summary><b>Giá và gói dịch vụ?</b></summary>

Có dùng thử trước khi chọn gói. Chi tiết ở [nextcoreops.com](https://nextcoreops.com/vi/nextcore-browser/).
</details>

## Lộ trình

- **NCB Mobile** cho iPhone và Android: xem máy và quota, chat với Command, duyệt hộp xin quyền của agent từ xa ([chi tiết](docs/mobile.md)). Chưa phát hành công khai.
- Nhóm làm việc nhiều người: phân quyền theo nhóm profile, nhật ký ai mở profile nào.

## Tài liệu và hỗ trợ

| | |
|---|---|
| [Trình duyệt, vân tay](docs/trinh-duyet-van-tay.md) · [Terminal, Command, quota](docs/terminal-command-quota.md) · [Kernel và E2E](docs/kernel-e2e.md) | Cơ chế chi tiết |
| [NEXTCORE DESIGN](docs/design.md) · [Local API, CDP, MCP](docs/developer.md) · [NCB Mobile](docs/mobile.md) | Theo mô-đun |
| [Hướng dẫn đầy đủ](https://docs.nextcoreops.com/nextcore-browser/) | Từng màn, khắc phục lỗi |

- **Lỗi và góp ý:** [mở issue](https://github.com/kennetvn/nextcore-browser-releases/issues/new/choose) kèm phiên bản app và hệ điều hành. Đừng dán mật khẩu, token hay khoá 2FA.
- **Tài khoản và gói:** [nextcoreops.com](https://nextcoreops.com). **Lỗ hổng bảo mật:** [SECURITY.md](SECURITY.md), không đăng công khai.

## Giấy phép

Phần mềm thương mại, **mã nguồn đóng**, dùng theo [Điều khoản sử dụng](https://nextcoreops.com/vi/terms/) của NextCore. Không dịch ngược, không bóc tách, không dùng kết quả của app để dựng sản phẩm cạnh tranh. Chi tiết: [LICENSE.md](LICENSE.md).

---

<div align="center">
<sub>© 2026 NextCore · <a href="https://nextcoreops.com/vi/nextcore-browser/">nextcoreops.com/vi/nextcore-browser</a></sub>
</div>
