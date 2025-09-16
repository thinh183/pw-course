# VERSION CONTROL SYSTEM
# Git
cd:Change directory:thay đổi thư mục,thay đổi sang folder ta muốn làm việc cùng. Trước khi git init.

## git là gì
là Control system, dùng để quản lý phiên bản dùng nhiều người với nhau
## git và github
### git
là một phần mềm,cài trên máy, commandline tool.
là công cụ quản lý phiên bản, đưa file vào Git repository
### github
## 3 vùng trong git
### working directory
git init: khởi tạo thư mục quản lý bởi git. 
Sau khi git init, các file sẽ nằm trong wd


git config user.name"name, config để làm gì

### staging area

git add ./flie, git add. đưa tất cả các file từ wd- stg

### repository
git commit -m"message": đưa file từ st-a->repo với tin nhắn "messange
## Git-Key takeaways
### Khởi tạo
- git init: khởi tạo thư mục quản lý(repo) bởi git
- sau khởi tạo, cần cấu hình git;
 +cài cấu hình cho toàn bộ máy tính(default), cấu hình global
 git config --global user.name "Nguyen Van A"
 git config --global user.email "a.personal@example.com"
 Từ giờ, mọi repo trên máy sẽ mặc định commit với:
 Tên: Nguyen Van A
 Email: a.personal@example.com
 +cho 1 repo( đứng tại repo đó)
 git config.user.name"<name>"
 git config.user.email"<email>"