Berikut adalah beberapa langkah-langkah untuk dapat menjalankan project ini di local komputer Anda masing-masing :

1. Pastikan Anda sudah meng-**clone** repository ini kedalam local komputer Anda, bila belum silahkan 
```
+ bila menggunakan HTTPS :
git clone https://github.com/phpid-jakarta/phpid-jakarta.github.io.git

+ atau bila menggunakan SSH : 
git clone git@github.com:phpid-jakarta/phpid-jakarta.github.io.git
```

2. Karena kita menggunakan platform [Jekyll](http://jekyllrb.com/) yang mana berbasis [Ruby](https://www.ruby-lang.org/en/) maka Anda harus meng-install Ruby ke dalam komputer Anda terlebih dahulu.
Anda bisa mendownload Ruby [disini](https://www.ruby-lang.org/en/downloads/) atau bila menggunakan windows bisa download [disini](https://rubyinstaller.org/).

3. Bila ruby telah terpasang dan Anda bisa menjalankan `ruby -v && gem -v` maka silahkan install Jekyll dan Bundler dengan cara : 
```
gem install jekyll bundler
```

4. Setelah itu Anda bisa masuk ke folder project ini di local komputer Anda, misal :
```
cd phpid-jakarta.github.io
```

5. Install depedency yang ada dengan : 
```
bundler install
```

6. Ada beberapa kasus dimana `bundler install` tidak dapat meng-_install_ semua depedency dan mesti manual menggunakan `gem install {nama_package} -v '{version_package}'`

7. Jalankan project tersebut dengan : 
```
bundle exec jekyll serve
``` 

8. Buka `http://localhost:4000` di browser kesayangan Anda.
