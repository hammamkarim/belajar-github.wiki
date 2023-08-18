# GITHUB : BRANCH
***
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/718f44c9-ab76-41f7-ab69-dcd3c21f6fbd)


## Definisi

Branch adalah cabang dari sebuah commit yang telah dibuat, branch membuat rekaman jejak perubahan tanpa mengganggu jalur utama/master brach dan biasanya dibuat ketika akan melakukan fitur experiment. Dalam suatu repo bisa dibuat berapa branch. Branch juga sering digunakan ketika berkeja dalam tim, semisil tim tersebut memiliki sebuah repo dan akan dilakukan pembagian tugas, misal cabang A dikerjakan oleh si A, dan cabang B dikerjakan oleh B, dan akhirnya pekrjaan tersebut akan digabungkan dengan merge.

## Merge
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/5d62a949-7b6c-45a7-ba9a-d022dbaffe46)

Merge digunakan untuk membuat branch yang bercabang menjadi satu kembali. Merge akan mengombinasikan beberapa tahapan commits menjadi satu branch yang terunifikasi. Biasanya merge dilakukan untuk menggabungkan dua branch menjadi satu (satu source branch dan satu target branch). Namun, kita juga bisa melakukan merge dengan banyak branch sekaligus (banyak source branch dan satu target branch) dengan cara octopus strategy.

## Pengimplementasian
Dalam tahap ini akan disajikan bagaimana pengimplementasian dari branch pada GitHub.

### File Readme
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/bb87ee32-f277-4561-98f5-e64b65ab6566)

Ketika membuka sebuah repository secara otomatis yang dibuka oleh github pertama  kali adalah file README nya, dan setiap repository memiliki file README. README digunakan untuk mendeskripsikan repository tersebut untuk apa.

### Cara Membuat Branch Baru

**1. Melakukan Edit langsung di File yang Ingin diubah** 
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/d336d3b0-0067-451f-a7cc-5504b1838250)
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/a1569c4e-7c23-4633-8831-accecb2ce73b)

**2. Dibuat di halaman awal ketika membuka repository tertentu, dan mengubah main branch menjadi nama branch cabang**
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/4c18de2f-8ce6-4200-b6be-5e1946d79dce)
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/2171c325-5b24-4f8f-8de0-10ac3193a91b)

**Tampilan Commit Ketika Terdapat Branch**

![image](https://github.com/hammamkarim/belajar-github/assets/114963944/e8c6f6fe-0f2b-4560-a163-56a3e74e073d)

### Merging
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/eac529a0-c51e-4b3d-9884-cc504d21af6b)
![image](https://github.com/hammamkarim/belajar-github/assets/114963944/eceddca5-cecd-470d-bf9a-c7358df54671)


Merge berarti menggabungkaan branch, caranya adalh dengan menggunakan fitu compare & pull reust. kemungkinan ada branch yang tidak dapat di merge dan harus diperbaiki terlebih dahulu karena terdapat konflik didalamnya, biasanya hal ini disebabkan karena terdapat baris yang sama berubah.

Pull Request sendiri adalah ketika kitaa membuat suatu branch baru dan ingin merge branch tersebut, maka kita harus meminta izin terlebih dahulu kepada admin yang punya repository agar perubahan bisa masuk (Meskipun repository tersebut adalah milik kita dan kita juga adalah adminnya, tetap harus melakukan pull request). Merge tidak secara otomatis bisa dilakukan, karena kita akan merubah repo seseorang, oleh karena itu kita harus meminta izin terlebih dahulu kepada orang yang punya repo.