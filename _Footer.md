mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space
$ git clone https://github.com/takmita/modern-dx.git
Cloning into 'modern-dx'...
warning: You appear to have cloned an empty repository.

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space
$ ls
modern-dx/

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space
$ cd modern-dx/

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ clasp --version
2.4.1

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ clasp login
Logging in globally…
🔑 Authorize clasp by visiting this url:
https://accounts.google.com/o/oauth2/v2/auth?access_type=offline&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fscript.deployments%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fscript.projects%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fscript.webapp.deploy%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive.metadata.readonly%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive.file%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fservice.management%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Flogging.read%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.profile%20https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform&response_type=code&client_id=1072944905499-vm2v2i5dvn0a0d2o4ca36i1vge8cvbn0.apps.googleusercontent.com&redirect_uri=http%3A%2F%2Flocalhost%3A51639

Authorization successful.

Default credentials saved to: C:\Users\mita\.clasprc.json.

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ clasp create
? Create which script? webapp
Created new webapp script: https://script.google.com/d/1LU6xIVqa7R1hyNAipDhxRPZ2N-Qz5J87IWvIT0u5t1XUTOnQkKUA8zgl/edit
Warning: files in subfolder are not accounted for unless you set a 'C:\work_space\modern-dx\.claspignore' file.
Cloned 1 file.
└─ C:\work_space\modern-dx/appsscript.json

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ clasp push
└─ appsscript.json
└─ sample.js
Pushed 2 files.

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ clasp pull
Warning: files in subfolder are not accounted for unless you set a 'C:\work_space\modern-dx\.claspignore' file.
Cloned 2 files.
└─ .//sample.js
└─ .//appsscript.json

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ git add 
Nothing specified, nothing added.
hint: Maybe you wanted to say 'git add .'?
hint: Turn this message off by running
hint: "git config advice.addEmptyPathspec false"

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ git add . 
warning: LF will be replaced by CRLF in .clasp.json.
The file will have its original line endings in your working directory
warning: LF will be replaced by CRLF in appsscript.json.
The file will have its original line endings in your working directory

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ git commit -m "初回プッシュ"
[main (root-commit) 9769ce2] 初回プッシュ
 3 files changed, 9 insertions(+)
 create mode 100644 .clasp.json
 create mode 100644 appsscript.json
 create mode 100644 sample.js

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 511 bytes | 56.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/takmita/modern-dx.git
 * [new branch]      main -> main

mita@DESKTOP-N0IDPFJ MINGW64 /c/work_space/modern-dx (main)
$