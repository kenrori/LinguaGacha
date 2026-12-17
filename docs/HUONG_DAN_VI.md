<a id="top"></a>

# Hướng dẫn LinguaGacha bằng tiếng Việt

Áp dụng cho **0.151.0** · [README tiếng Việt](../README_VI.md) · [Wiki gốc](https://github.com/neavo/LinguaGacha/wiki)

Bản lược dịch theo chủ đề từ Wiki của neavo. Tên tiếng Anh trong ngoặc giúp bạn tìm nút khi đang dùng giao diện English. Ví dụ tiếng Việt do người biên soạn bổ sung.

**Bạn muốn làm gì?**

- [Dịch thử lần đầu](#m81) · [Cấu hình DeepSeek](#m83) · [Chọn định dạng](#m84)
- [Dịch bản cập nhật mà vẫn giữ lời thoại cũ](#m85) · [Sửa lỗi xưng hô](#m91)
- [Làm phụ đề](#m96) · [Dịch truyện tranh](#m97)
- Dịch game [Godot](#m98) · [Ren’Py](#m99) · [Tyrano](#m100) · [WOLFRPG](#m101) · [RPG Maker](#m102)

<a id="m81"></a>

## 1. Dịch thử từ đầu đến cuối
1. Mở **Quản lý mô hình** (Model management). [Cấu hình DeepSeek](#m83) hoặc chọn nhà cung cấp bạn đang dùng. Chỉ bắt đầu sau khi kiểm tra kết nối thành công.
2. Tạo một tệp `thu.txt` chứa vài câu hội thoại. Kéo tệp vào ô nhập của **AGENT** trong dự án chưa đặt tên. Chọn ngôn ngữ nguồn và **Tiếng Việt** ở bên dưới ô nhập.
3. Đọc yêu cầu được điền sẵn. Thêm yêu cầu về cách xưng hô rồi nhấn Enter. Nếu được hỏi nơi lưu, chọn một thư mục riêng cho tệp dự án `.lg`.
4. Đợi AGENT xử lý. Nếu đã hiệu đính và cần xuất lại, chọn **Instructions → Export translations**.
5. Theo mặc định, mở thư mục cạnh tệp dự án. Ví dụ với `Thu.lg`, tìm `Thu_Translated`. Thư mục `Thu_Translated_Bilingual` chỉ xuất hiện khi có đầu ra song ngữ.

Mở bản dịch và so với bản gốc. Nếu lời thoại lẫn vai, sửa [prompt](#m91) rồi thử lại với đoạn ngắn trước khi dịch cả bộ.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BasicTutorialEN) · [Mục lục](#top)

<a id="m82"></a>

## 2. Quản lý mô hình
Vào **Model management**. Nhóm Search providers phục vụ tìm kiếm trên mạng, Preset providers gồm các nhà cung cấp có sẵn, còn My providers là nơi bạn quản lý cấu hình riêng.

| Vai trò | Khi nào cần |
| --- | --- |
| Main model | Điều phối AGENT. Chọn mô hình đọc được hình ảnh khi dịch truyện tranh. |
| Translation model | Dịch hàng loạt. Có thể dùng chung mô hình chính lúc mới bắt đầu. |
| Media model | Kiểm tra lại đoạn âm thanh hoặc video khó nghe. Chọn mô hình nhận được loại đầu vào tương ứng. |
| Search model | Tra cứu trên mạng. Có thể để trống nếu không cần. |

Nếu gặp lỗi, kiểm tra tên mô hình và địa chỉ API trước khi tăng thời gian chờ. Nếu nhà cung cấp giới hạn số yêu cầu, giảm số tác vụ đồng thời. Che khóa API khi gửi ảnh báo lỗi.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/ModelManagementEN) · [Mục lục](#top)

<a id="m83"></a>

## 3. Thiết lập DeepSeek
1. Tạo khóa API trong tài khoản của bạn trên [DeepSeek Platform](https://platform.deepseek.com/).
2. Mở **Model management → My providers → DeepSeek → Settings**.
3. Dán khóa vào **API key** và bấm ra ngoài ô để lưu.
4. Trong **Models**, chọn **Edit → Test model** ở dòng `deepseek-flash`. Nếu kiểm tra thất bại, kiểm tra lại khóa, hạn mức tài khoản và kết nối.

Phần tìm kiếm có cấu hình riêng. Bạn có thể bỏ qua phần này khi chỉ dịch văn bản.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/DeepSeekEN) · [Mục lục](#top)

<a id="m84"></a>

## 4. Chọn cách nhập tệp
| Nội dung | Cách nhập |
| --- | --- |
| Truyện, tài liệu | Kéo `.txt`, `.md`, `.epub` vào AGENT hoặc thêm ở Workbench → Files. Với EPUB, kiểm tra lại mục lục, hình và ngắt chương. |
| Phụ đề, lời bài hát | Thêm `.ass`, `.ssa`, `.srt`, `.vtt` hoặc `.lrc`. Kiểm tra mốc thời gian và kiểu chữ sau khi xuất. |
| JSON | Hỗ trợ cấu trúc khóa–giá trị và danh sách lời thoại của các công cụ như MTool, SExtractor, VNTextPatch. |
| Unity, Naninovel, Kirikiri và game có cấu trúc riêng | Kéo cả thư mục game vào AGENT. Làm theo chỉ dẫn áp dụng bản vá cho đúng trò chơi. |
| Tệp lạ, bảng dữ liệu | Yêu cầu AGENT kiểm tra cấu trúc và nêu các trường định dịch trước khi cho ghi tệp. |

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/SupportedFileFormatEN) · [Mục lục](#top)

<a id="m85"></a>

## 5. Câu hỏi thường gặp và chuyển bản dịch
**Game ra bản mới, có phải dịch lại từ đầu?**

1. Giữ nguyên dự án cũ. Tạo dự án khác và thêm dữ liệu phiên bản mới trong **Workbench → Files**.
2. Mở **Treasure Box → Translation transfer**. Chọn dự án cũ ở **Source project**, dự án mới ở **Base project**. Kiểm tra lại thứ tự trước khi tạo.
3. Chọn **Fill** để chỉ điền các mục trống. Dùng **Overwrite** nếu muốn bản dịch cũ thay cả những mục đã dịch tương ứng.
4. Bấm **Generate new project**. Mở dự án vừa tạo, dịch những dòng chưa khớp, kiểm tra lại hội thoại đổi người nói rồi xuất. Hai dự án đầu vào được giữ nguyên.

**Có thể dịch mà không dùng AGENT?** Với định dạng hỗ trợ trực tiếp, vào **Workbench → Files → Add**, thêm tệp, chọn **Translation**, chọn mô hình rồi bấm **Start translation**. Dùng [CLI](#m94) nếu cần chạy từ tập lệnh.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/FAQEN) · [Mục lục](#top)

<a id="m86"></a>

## 6. Làm việc với AGENT
Mỗi game hoặc bộ truyện nên có một dự án riêng. Trước khi gửi yêu cầu, kiểm tra tên dự án và cặp ngôn ngữ. Gõ `@` để chọn tài liệu tham chiếu hoặc kéo tệp vào khung trò chuyện.

Bốn thao tác trong **Instructions** có thể dùng theo thứ tự sau.

1. **Extract terminology** lấy tên riêng và thuật ngữ. Kiểm tra giới tính và cách gọi nhân vật.
2. **Translate full text** dịch toàn bộ với quy tắc đã chọn.
3. **Review translation** rà soát lỗi, đặc biệt là biến bị mất hoặc sai thẻ.
4. **Export translations** tạo tệp để đọc hoặc áp dụng vào game.

Nếu chỉ sửa một câu, gửi câu gốc, câu mong muốn và vị trí. Yêu cầu AGENT chỉ sửa đoạn đó rồi xuất lại.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/AgentEN) · [Mục lục](#top)

<a id="m87"></a>

## 7. Hiệu đính
Mở **Workbench → Proofreading**. Lọc theo trạng thái dịch, loại cảnh báo hoặc thuật ngữ chưa áp dụng. Sửa lỗi mất biến và mã điều khiển trước, sau đó rà tên riêng và lời thoại. Đọc cả câu trước và sau khi đổi đại từ.

Ví dụ, với “{player} nhận được {count} vật phẩm”, hãy kiểm tra cả hai biến vẫn còn nguyên. Sau khi lưu, xuất lại và thử đúng cảnh có phần thưởng.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/ProofreadingEN) · [Mục lục](#top)

<a id="m88"></a>

## 8. Thuật ngữ
Trích xuất bằng AGENT hoặc nhập bảng có sẵn. Rà từng mục trước khi áp dụng rộng rãi.

| Gốc | Bản dịch | Ghi chú |
| --- | --- | --- |
| 春香 | Haruka | Tên nhân vật nữ |
| 白夜城 | Thành Bạch Dạ | Địa danh |

Tránh ép một từ đa nghĩa thành một cách dịch trong mọi ngữ cảnh. Dùng bộ mẫu (preset) khi nhiều phần truyện có chung thế giới. Xuất bảng ra JSON hoặc XLSX để lưu và chia sẻ.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/GlossaryEN) · [Mục lục](#top)

<a id="m89"></a>

## 9. Bảo vệ văn bản
Chọn **Smart** để dùng quy tắc theo định dạng. **Custom** chỉ dùng quy tắc bạn cung cấp, vì vậy hãy kiểm tra cả mã mặc định cần giữ. **Off** phù hợp với văn xuôi thuần túy.

Ví dụ, `\C[2]回復\C[0]` có thể trở thành `\C[2]Hồi phục\C[0]`. Nếu mất mã cuối, màu chữ có thể kéo dài sang câu kế tiếp. Kiểm tra trên một cảnh trước khi áp dụng hàng loạt.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/TextPreserveEN) · [Mục lục](#top)

<a id="m90"></a>

## 10. Thay thế trước và sau khi dịch
Dùng **Pre-translation replacement** để chuẩn hóa đầu vào, chẳng hạn sửa lỗi OCR lặp lại. Dùng **Post-translation replacement** để thống nhất chính tả đầu ra. Ví dụ, đổi “ma pháp thạch” thành “đá ma pháp” khi đây là tên vật phẩm cố định.

Kiểm tra các câu có chứa cụm cần thay. Chỉ bật biểu thức chính quy (Regex) với mẫu cần khớp nhiều biến thể. Thử cả một dòng phải khớp và một dòng phải giữ nguyên. Lưu quy tắc dùng lại bằng preset hoặc xuất JSON/XLSX.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/ReplacementEN) · [Mục lục](#top)

<a id="m91"></a>

## 11. Prompt tùy chỉnh cho lời thoại tiếng Việt
Mở **Custom prompts** và ghi ngắn gọn bối cảnh, quan hệ giữa các nhân vật cùng ngoại lệ. Ví dụ cho một visual novel:

> Dịch sang tiếng Việt tự nhiên. Mai là chị của An. Khi nói riêng, Mai xưng “chị”, gọi An là “em”. An xưng “em”, gọi Mai là “chị”. Trong lời kể ngôi thứ ba, dùng tên khi có thể nhầm người. Giữ nguyên biến, mã định dạng và xuống dòng của game. Không thêm chú giải.

Dịch thử cảnh có cả đối thoại và độc thoại. Nếu quan hệ thay đổi theo chương, giới hạn chỉ dẫn theo cảnh. Tách danh sách tên riêng sang bảng thuật ngữ.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/CustomPromptEN) · [Mục lục](#top)

<a id="m92"></a>

## 12. Cài đặt chức năng
Trong **Function settings**, số dòng ngữ cảnh trước và sau mặc định đều bằng 0. Nếu bản dịch hay nhầm chủ thể, thử thêm hai dòng trước và một dòng sau, rồi so sánh trên cùng đoạn. Thêm ngữ cảnh sẽ tăng lượng văn bản gửi đi.

Thời gian chờ mặc định là 180 giây. Các tùy chọn còn lại điều khiển nơi lưu dự án, nơi xuất bản dịch, tự mở thư mục sau khi xuất và tăng cường prompt. Nếu không tìm thấy kết quả, kiểm tra **Translation export location**.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/SettingsEN) · [Mục lục](#top)

<a id="m93"></a>

## 13. Tối ưu MTool
JSON từ MTool đôi khi chứa cả câu đầy đủ và các dòng tách ra từ câu đó. **MTool optimizer** dịch câu đầy đủ rồi phân bổ lại nội dung khi xuất. Tùy chọn này bật sẵn theo dự án. Mở **Quality → MTool optimizer** để kiểm tra. Khi đối chiếu kết quả, xem cả câu nhiều dòng trong game.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/MToolOptimizerEN) · [Mục lục](#top)

<a id="m94"></a>

## 14. Chạy bằng dòng lệnh
Cấu hình và kiểm tra mô hình bằng giao diện trước. Trên Windows, mở PowerShell ở thư mục có `cli.exe` và đặt tệp `thu.txt` trong đó.

```powershell
.\cli.exe translate --help
.\cli.exe translate --input ".\thu.txt" --output-dir ".\ket-qua" --source-language JA --target-language VI
```

Trên macOS dùng `LinguaGacha --cli`, trên Linux dùng `./LinguaGacha.AppImage --cli` thay phần gọi chương trình. Lặp lại `--input` để thêm tệp. Mã `ALL` chỉ dùng ở nguồn. Có thể thêm `--prompt` cho tệp TXT, `--glossary`, `--pre-replacement`, `--post-replacement` hoặc `--text-preserve` cho JSON/XLSX. Khi tự động hóa, đọc sự kiện JSONL từ stdout và kiểm tra stderr cùng mã thoát.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/CLIModeEN) · [Mục lục](#top)

<a id="m95"></a>

## 15. Proxy của ứng dụng
LinguaGacha mặc định dùng proxy hệ thống. Để dùng proxy riêng, đặt biến môi trường `LG_PROXY` trước khi mở ứng dụng. Biến này tác động đến yêu cầu mô hình, kết nối mạng của AGENT và trang web bên trong ứng dụng. Địa chỉ cục bộ vẫn kết nối trực tiếp. Xóa biến rồi mở lại ứng dụng để trở về cấu hình hệ thống.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/AdvancedFeaturesEN) · [Mục lục](#top)

<a id="m96"></a>

## 16. Âm thanh và video
Kéo tệp vào AGENT. Lần đầu, chờ ứng dụng chuẩn bị môi trường xử lý. Nếu có nhiều đường tiếng hoặc phụ đề, chỉ rõ đường cần dịch. Với phim có chữ trên màn hình, yêu cầu kiểm tra cả biển hiệu và phụ đề cháy.

Video thường xuất phụ đề ASS tiếng Việt và ASS song ngữ. Với tệp chỉ có âm thanh, còn có MP4 phổ âm kèm phụ đề song ngữ. Nếu thấy chữ hiện hai lần trong MP4 này, tắt phụ đề rời của trình phát.

Khi phát hiện lỗi, gửi mốc thời gian cụ thể cho AGENT, chẳng hạn “Nghe lại đoạn 00:03:12–00:03:18, người nói gọi Haruka chứ không phải Haru”. Xuất lại và kiểm tra độ khớp giữa tiếng và chữ.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/MediaEN) · [Mục lục](#top)

<a id="m97"></a>

## 17. Truyện tranh và hình ảnh
1. Chọn mô hình chính đọc được ảnh. Đặt tên trang theo thứ tự như `001.png`, `002.png` rồi kéo thư mục vào AGENT.
2. Kiểm tra chiều đọc và tên nhân vật. Chờ xử lý môi trường lần đầu, nhận diện chữ, dịch và chèn chữ.
3. Mở bản đối chiếu trong thư mục song ngữ. Kiểm tra thứ tự bong bóng thoại, chữ nghiêng và dấu tiếng Việt sát mép.
4. Nếu một ô bị tràn chữ, gửi số trang và vị trí, ví dụ “Trang 12, ô trên bên phải, rút gọn câu cuối thành ‘Đợi chị với!’”. Sửa ở **Proofreading** nếu cần rồi xuất lại.

**Chuẩn bị chung khi dịch game**

Sao lưu game và thư mục save. Làm việc trên bản sao sạch, chạy thử bản gốc trước. Sau khi nhập theo hướng dẫn từng engine, chạy [bốn bước AGENT](#m86). Với gói ghi đè, mở thư mục game bên trong `_Translated`, chép nội dung sang bản sao đúng cấu trúc. Thử menu, hội thoại, lựa chọn và nạp save. Nếu chữ thành ô vuông, thử **Change game font** với phông TTF hỗ trợ tiếng Việt trên engine tương thích. Kiểm tra các chữ ă, ơ, ư, ễ, ự.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/ImageEN) · [Mục lục](#top)

<a id="m98"></a>

## 18. Godot 4 và ACTION GAME MAKER
Kéo thư mục game hoặc tệp EXE vào AGENT. Godot 4 có thể chứa dữ liệu trong EXE hoặc tệp PCK riêng. Nếu có nhiều PCK, xác định gói chính theo yêu cầu của ứng dụng. Quy trình này không hỗ trợ Godot 3 trở về trước hoặc gói mã hóa. Sau khi xuất, áp dụng gói ghi đè trên bản sao và kiểm tra cả chữ ở menu.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForGodotEN) · [Mục lục](#top)

<a id="m99"></a>

## 19. Ren’Py
Chọn thư mục chứa `game`, `renpy` và `lib`, hoặc kéo EXE. Có thể nhập game dùng RPA. Nếu thiếu tệp RPYC, chạy bản gốc một lần rồi nhập lại.

- **Standalone tl** phù hợp khi muốn tháo bản dịch dễ dàng. Yêu cầu AGENT xuất gói ngôn ngữ độc lập. Đặt gói vào đúng cấu trúc `game/tl/<ngôn ngữ>/`, tránh tạo thêm một tầng `game/game`.
- **Overwrite** là lựa chọn mặc định khi cần dịch trực tiếp trong kịch bản. Chép nội dung từ thư mục game trong bản xuất sang bản sao sạch.

Thử một câu có tên người chơi như `[player_name]`. Nếu game báo lỗi, gửi ảnh lỗi và tên tệp kịch bản cho AGENT. Kiểm tra phông tiếng Việt riêng sau khi cài gói.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRenPyEN) · [Mục lục](#top)

<a id="m100"></a>

## 20. TyranoScript và TyranoBuilder
Nhập EXE hoặc thư mục có `resources/app.asar` hay cặp thư mục `data` và `tyrano`. Tránh chọn riêng ASAR hoặc KS. Bản tích hợp bảng chuyển ngôn ngữ tại `data/others/lang/` hoặc kiểm tra ASAR nghiêm ngặt có thể không tương thích.

Áp dụng gói xuất vào bản sao. Kiểm tra cả nút lựa chọn. Đổi phông chỉ tác động đến phần chữ được engine vẽ bằng phông tương ứng. Chữ có sẵn trong ảnh cần xử lý riêng.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForTyranoEN) · [Mục lục](#top)

<a id="m101"></a>

## 21. WOLFRPG
1. Trên Windows, mở **Properties → Details → File version** của `Game.exe`. Nếu đã là phiên bản 3, có thư mục Data rời và không còn gói WOLF, chuyển thẳng đến bước 4.
2. Với dữ liệu còn đóng gói, dùng UberWolf trên bản sao. Chọn `Game.exe`, chạy **Process/Unpack** và đợi **Done**. Kiểm tra thư mục Data trước khi chuyển các gói cũ ra ngoài bản sao.
3. Chỉ với bản trước Ver3, dùng bộ Editor3 Pro theo liên kết trong bài gốc bên dưới. Giải nén vào bản sao, chạy `EditorPro.exe`, chọn **Convert (Data Conversion)**. Theo hướng dẫn của phiên bản trong Wiki, chọn **No** ở hộp xác nhận. Chuyển các thư mục `Backup_Before_Ver3` ra ngoài thư mục nhập. Chạy thử game sau khi chuyển đổi.
4. Kéo thư mục đã chuẩn bị vào AGENT. Dịch và xuất vào bản sao đã chuyển đổi. Kiểm tra tên vật phẩm, kỹ năng và các câu tham chiếu dữ liệu trước khi chơi tiếp.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForWOLFRPGEN) · [Mục lục](#top)

<a id="m102"></a>

## 22. RPG Maker
- **MV / MZ** — Nhập thư mục game hoặc EXE. Nếu có nhiều EXE đóng gói, chọn đúng tệp bạn dùng để chơi.
- **XP / VX / VX Ace** — Nhập cả thư mục chứa `Game.ini` và gói RGSS. Chọn riêng INI hay RGSS sẽ thiếu dữ liệu liên quan.

Dùng bản sạch để tránh trộn dữ liệu do MTool chỉnh sửa với bản dịch trực tiếp. Sau khi xuất, kiểm tra mã màu, tên nhân vật và các biến số trong hội thoại. Công cụ đổi phông tích hợp dành cho MV/MZ. Với các bản cũ hơn, kiểm tra `Game.ini` và phông đã cài trên hệ thống.

[Bài gốc tiếng Anh](https://github.com/neavo/LinguaGacha/wiki/BestPracticeForRPGMakerEN) · [Mục lục](#top)

