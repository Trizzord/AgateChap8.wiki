# Technical Design Document Incremental Game

Content version history

### Time	        Ver	Author	     Changes/improvement
1. 05/10/2021	0.0	Tegar	     Pembuatan Game
2. 06/10/2021   0.1     Tegar        Pembuatan Save Local dan Firebase
			

## 1. Introduction
Incremental Game ini merupakan sebuah game yang mana meminta player untuk tap-tap sebuah coin untuk mengumpulkan gold yang nanti di gunakan untuk upgrade level dan classnya. 

### 1.1 Purpose & Objective
Incremetnal Game ditargetkan untuk pemain casual, terutama penggemar game casual yang ingin bermain game santai di tengah-tengah kesibukannya sehari-hari.
Target utama game ini adalah mengumpulkan gold sebanyak-banyaknya yang mana nanti gold ini bisa di gunakan untuk upgrade level dan unlock berbagai class baru

### 1.2	 Project Scope
• Pembuatan Canvas UI beserta componentnya. 
• Membuat sistem Auto Collect Resource. 
• Menampilkan info gold
• Membuat fungsi Tap Tap untuk collect resource beserta angka outputnya. 
• Mengimplementasi fitur Unlock dan Upgrade Resource. 
• Mengimplementasikan Achievement di dalam gamenya.

## 2. Technical Overview

### 2.1 Target System Requirements
Platform/OS: Android 4.1 API level 16

### 2.2. Tools Used
Users      tool          use            
prog     Unity       2018.3.3f1          
prog     Java SDK    JDK & JRE 8             
prog     Firebase        -       

### 2.3. Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine dan Database yang digunakan menggunakan Firebase.

### 2.4. File Format
Type     Extension       Description            
Asset    .png            Asset gambar didalam game          
Code     .cs             Game Script  

### 2.5. Technical Code
_2.5.1. Technical specification_
Type                     Description                    
Platform             :   Android Mobile                 
Programming language :   C# 

## 3. Technical Feature
## 3.1. Unlock Resource
Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada cost resources yang belum di unlock, maka player dapat membuka resource terkunci tersebut

_3.1.1. Implementation 1 – Active/Deadactive Game Object_
Semua resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan di unlock

_3.1.2. Selected Implementation_
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

_3.2. Tap to Collect Gold_
Player dapat melakukan tap gambar coin pada layar untuk mendapatkan gold. Jumlah gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

_3.2.1. Implementation 1 – Tap Area_
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.

_3.2.2. Selected Implementation_
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut.

_3.3. Auto Collect Gold_
Player bisa mendapatkan gold secara otomatis tanpa perlu tap coin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap coin)

_3.3.1. Implementation 1 – Game Manager_
Game Manager akan menjalankan fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager

_3.3.2. Selected Implementation 1_
Selected Implementation 1 yaitu game manager karena belum menemukan solusi lain

_3.4. Save data local_
Load data dari storage local.

_3.4.1. Implementation 1 – PlayerPrefs_
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

_3.4.2. Selected Implementation_
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

_3.5. save data cloud_
Load data dari storage cloud

_3.5.1. Implementation 1 – FireBase_
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

_3.5.2. Selected Implementation_
Selected Implementation 1 yaitu Firebase karena belum menemukan solusi lain

## 4. Technical Design

### 4.1. Class Diagram

![](https://github.com/Trizzord/AgateChap8/blob/main/ClassDiagram.jpg)

### 4.2. Activity Diagram

![](https://github.com/Trizzord/AgateChap8/blob/main/ActivityDiagram.jpg)

## 5. Administrative Data
5.1. Cloud Firebase
