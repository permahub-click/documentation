# Hướng dẫn nhanh

[Trang tài liệu](README.md) · [English quickstart](quickstart.md)

Permahub cung cấp Git công khai, deploy website tĩnh và tên FlashNS. Công cụ tải tệp lên ArDrive Turbo; API và định tuyến chạy trên Cloudflare.

## Cài đặt

Cần Git, Bun, Rust/Cargo và môi trường build tương ứng với hệ điều hành của bạn. Đây là quy trình build từ source hiện có; dự án chưa công bố gói cài đặt global hay binary dựng sẵn trong hướng dẫn này.

```bash
git clone https://github.com/permahub-click/permahub.git
cd permahub
bash scripts/install-local.sh
export PATH="$HOME/.local/bin:$PATH"
permahub --help
```

Script cài `permahub` và `git-remote-permahub` vào `~/.local/bin`. Thêm thư mục này vào file cấu hình shell để sử dụng lâu dài.

## Tạo identity và bảo vệ khóa

```bash
permahub init
```

Lưu chuỗi public identity bắt đầu bằng `ed25519:` mà lệnh in ra. Hai private key nằm ở `~/.permahub/`. Sao lưu an toàn cả `key.json` lẫn `upload-key.json`; không đăng tải, chia sẻ hoặc thêm chúng vào Git. Chi tiết: [identity và an toàn khóa](identity.md).

## Git: đẩy và clone repository

Trong repository Git của bạn, thay `PUBLIC_KEY` bằng 64 ký tự hex public key của mình và `my-repo` bằng tên hợp lệ:

```bash
git remote add permahub permahub://ed25519:PUBLIC_KEY/my-repo
git push permahub main
git clone permahub://ed25519:PUBLIC_KEY/my-repo
```

Remote Permahub chỉ đọc/ghi công khai; không có quy trình repository riêng tư. Máy clone cần cài `git-remote-permahub`; visitor muốn duyệt mã có thể mở dashboard mà không cần private key.

## Deploy website tĩnh

Build ứng dụng trước; thư mục deploy phải chứa `index.html`:

```bash
permahub deploy ./dist --project my-site
```

Thay `my-site` bằng tên DNS hợp lệ, chưa được dùng. CLI in URL HTTPS và ID `Manifest`. Lệnh tải lên **mọi file** trong thư mục đã chọn, không áp dụng `.gitignore`; kiểm tra thư mục để tránh tải nhầm secret hoặc dữ liệu riêng tư. Xem [hướng dẫn deployment](deployments.md).

## Gắn tên FlashNS

Dùng ID manifest từ lệnh deploy:

```bash
permahub flashns link ten-cua-ban.bernie --manifest MANIFEST_ID --mode permanent
```

Sao chép URL HTTPS mà CLI in ra để chia sẻ. Tên như `ten-cua-ban.bernie` là tên FlashNS, không được đăng ký thành domain public DNS; Permahub tạo một Cloud HTTPS alias để truy cập thông thường. Mặc định record là tạm thời, hết hạn sau 86.400 giây; `permanent` không hết hạn.

## Dashboard

Mở https://dashboard.permahub.click, nhập đầy đủ owner identity và chọn **Explore owner** để xem repository, deployment và FlashNS. Không cần private key để đọc dữ liệu công khai. Chỉ tải `key.json` khi cần ký thao tác; không chọn `upload-key.json`. [Hướng dẫn Dashboard](dashboard.md).

## Lưu ý trước khi publish

**Hãy coi nội dung đã tải lên là công khai và lâu dài.** Không dùng Permahub để lưu trữ private repo, credential, dữ liệu cá nhân hoặc nội dung cần giữ bí mật. Xóa Git ref, rollback website hay để FlashNS hết hạn không xóa các object đã tải lên. Lưu trữ lâu dài không đồng nghĩa mọi URL vĩnh viễn hoạt động; routing còn phụ thuộc dịch vụ API/gateway/edge. Permahub cũng không đảm bảo lưu trữ miễn phí không giới hạn hoặc SLA.
