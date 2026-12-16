# demo_git
 MrNlee

-----thực hành trên hệ điều hành linux ở trường-----
1. tạo repo trên github
2. clone về local - git clone [link git]
3. git config --global use.email "abc@example.com"
   git congig --global use.name "your name"
4. git push -> usename và password(Personal access token)
5. git status(kiểm tra những gì file bị thay đổi)
7. git commit -m "tên file"
8. git push



-----hệ điều hành windows-----
// sau khi thay đổi trong readme.md
1. git add readme.md (modified file)
2. git status (kiểm tra thay đổi)
3. git commit -m "demo_git1" (cập nhật lại file readme.md)
4. git push (update trên github)


----branch các bước phân nhánh
git checkout main
git pull origin main
1. git branch [name stag]
2. git push -u origin [name stag]


---- đồng bộ stag trên git
1. git checkout main
2. git pull origin main
3. git checkout stag-demo
4. git merge main
5. git push origin stag-demo

//Giải thích: Lệnh này lấy code mới nhất của main về máy, gộp (merge) sang nhánh stag-demo, rồi đẩy (push) bản cập nhật lên lại GitHub. Tải lại trang GitHub (F5), thông báo behind main sẽ biến mất.


---- xóa nhánh cũ khi đã merge xong, chuyển về main để cập nhật sau đó mới xóa trên local và không ảnh hưởng đến git, nếu chưa merge mà vẫn ép xóa thì thay đổi "-d" --> "-D" để ép xóa
1. git checkout main
2. git pull origin main
3. git branch -d feature/ten-chuc-nang

--- xóa trực tiếp nhánh trên github
git push origin --delete stag-demo