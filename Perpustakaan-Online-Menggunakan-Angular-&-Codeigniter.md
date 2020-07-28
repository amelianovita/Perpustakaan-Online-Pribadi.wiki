Pertama kita buat komponen yang akan digunakan pada aplikasi, yaitu login, home, tambah-data, detail-data, dan dialog-konfirmasi, dengan mengetikkan perintah berikut:
```
ng g c login
ng g c home
ng g c tambah-data
ng g c detail-data
ng g c dialog-konfirmasi
```
kemudian menginstal material desain berikut,
`ng add @angular/material`

Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.

```javascript
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatRadioModule } from '@angular/material/radio';
import { MatSelectModule } from '@angular/material/select';
import { MatSliderModule } from '@angular/material/slider';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatMenuModule } from '@angular/material/menu';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatListModule } from '@angular/material/list';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatCardModule } from '@angular/material/card';
import { MatStepperModule } from '@angular/material/stepper';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatDialogModule } from '@angular/material/dialog';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';

export const MaterialDesign = [
   MatCheckboxModule,
   MatCheckboxModule,
   MatButtonModule,
   MatInputModule,
   MatAutocompleteModule,
   MatDatepickerModule,
   MatFormFieldModule,
   MatRadioModule,
   MatSelectModule,
   MatSliderModule,
   MatSlideToggleModule,
   MatMenuModule,
   MatSidenavModule,
   MatToolbarModule,
   MatListModule,
   MatGridListModule,
   MatCardModule,
   MatStepperModule,
   MatTabsModule,
   MatExpansionModule,
   MatButtonToggleModule,
   MatChipsModule,
   MatIconModule,
   MatProgressSpinnerModule,
   MatProgressBarModule,
   MatDialogModule,
   MatTooltipModule,
   MatSnackBarModule,
   MatTableModule,
   MatSortModule,
   MatPaginatorModule
]
```

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { TambahDataComponent } from './tambah-data/tambah-data.component';
import { DetailDataComponent } from './detail-data/detail-data.component';
import { DialogKonfirmasiComponent } from './dialog-konfirmasi/dialog-konfirmasi.component';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule} from '@angular/forms';
import { LoginComponent } from './login/login.component';
import { HomeComponent } from './home/home.component';
import { MaterialDesign } from './material/material';


@NgModule({
  declarations: [
    AppComponent,
    TambahDataComponent,
    DetailDataComponent,
    DialogKonfirmasiComponent,
    LoginComponent,
    HomeComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    HttpClientModule,
    MaterialDesign,
    FormsModule
  ],
  entryComponents:[
    TambahDataComponent,
    DetailDataComponent,
    DialogKonfirmasiComponent
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

Selanjutnya membuat navigasi antar halaman, dengan mengatur routingnya.
Buka app-routing.module.ts kemudian import LoginComponent dan peronComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.

```javascript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { LoginComponent } from './login/login.component';
import { HomeComponent } from './home/home.component';

const routes: Routes = [
  { 
    path: 'login', component: LoginComponent 
},
    {
    path : '', redirectTo:'login', pathMatch:'full'
  },
  { 
    path: 'home', component: HomeComponent
}

];

@NgModule({
  imports: [
    RouterModule.forRoot(routes)
  ],
  exports: [
    RouterModule
  ],
  declarations: []
})
export class AppRoutingModule { }
```
Jadi ketika path nya kosong atau sedang berada di localhost saja, maka akan redirect otomatis ke localhost/login. Tambah-data, detail-data dan dialog-konfirmasi tidak memerlukan routing karena masih di halaman yang sama pada home
Kemudian atur tampilan awal, pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.

```html
<mat-toolbar color="primary">
  <span>
    Perpustakaan Online
  </span>
  <span class="spacer"></span>
</mat-toolbar>

<router-outlet></router-outlet> 
```

router-outlet di gunakan untuk menampung atau menampilkan halaman yang sudah kita routing. Jadi dibawah toolbar akan diberi tampilan halaman yang diarahkan.
Kemudian edit login.component.html dengan membuat tampilan form login contoh kodenya seperti berikut,

```html
<div class="login-form-flex">
  <mat-card>
    <mat-form-field>
      <mat-label>Username</mat-label>
      <input matInput [(ngModel)]="data.username">
    </mat-form-field>
    <mat-form-field>
      <mat-label>Password</mat-label>
      <input type="password" matInput [(ngModel)]="data.password">
    </mat-form-field>
    <mat-card-actions>
      <div class="button-flex-container">
        <button mat-raised-button color="primary" (click)="masuk(data)">Login</button>
      </div>
    </mat-card-actions>
  </mat-card>
</div>
```
Jangan lupa tambahkan css pada login.component.css dengan kode css berikut.

```css
.login-form-flex {
    display: flex;
    justify-content: center;
    margin-top: 160px;
  }
  
  .button-flex-container {
    display: flex;
    width: 100%;
    justify-content: flex-end;
  }
  
  mat-card {
    width: 30%;
  }
  
  mat-form-field {
    width: 100%;
  }
```

Selanjutnya untuk login ke aplikasi kita menggunakan logika if, buka file login.component.ts dan kodenya seperti ini, (dalam kasus belum ada table user)

```javascript
import { Component, OnInit } from '@angular/core';
import {Router} from '@angular/router';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {
  constructor(public router: Router)
  {  }
  ngOnInit(): void {
  }
  data: any = {};
  masuk(data) {
    if ((data.username == 'admin') && (data.password == 'admin')) {
      this.router.navigate(['/home']); 
    }
    
  }

} 
```
Tampilan login akan menjadi seperti ini.
![image](https://user-images.githubusercontent.com/62319865/88667376-7cfca900-d10b-11ea-9d67-327dd1772db3.png)

Kemudian selanjutnya mengatur tampilan home, buka home.component.html kemudian tambahkan kode html berikut.

```html
<button class="btn-tambah" mat-raised-button color="primary" (click)="buatData()">Tambah Koleksi</button>
<div class="container">
  
    <mat-card>
      <mat-card-header>
        <mat-card-title>Daftar Buku</mat-card-title>
        <!-- <button mat-icon-button [matMenuTriggerFor]="sort">
          <mat-icon>filter_list</mat-icon>
        </button>
        <mat-menu #sort="matMenu">
          <button mat-menu-item (click)="idbesar()">Terlama</button>
         <button mat-menu-item (click)="idkecil()">Terbaru</button>
          <button mat-menu-item (click)="ja">Judul A-Z</button>
          <button mat-menu-item (click)="jz">Judul Z-A</button>   
        </mat-menu>-->
  
        <!--<md-input #myInput placeholder="Pencarian" [(ngModel)]="datatbl.Nama" (input)="filterItem(myInput.value)"></md-input>
        <input [(ngModel)]="filterName">
      <div *ngFor="let item of datatbl.Nama | search:'id,text':filterName"></div>
      -->
      </mat-card-header>
      <mat-card-content >
        <mat-list>
          <mat-list-item *ngFor="let item of datatbl">
            <img  MatList src="{{item.gambar}}" alt="...">
            <h3 matLine> {{item.Nama}} </h3>
            <p matLine>
              {{item.Pengarang}}
            </p>
            <p matLine>
              {{item.Penerbit}}
            </p>
            <button mat-icon-button [matMenuTriggerFor]="menu">
              <mat-icon>more_vert</mat-icon>
            </button>
            <mat-menu #menu="matMenu">
              <button mat-menu-item (click)="detailData(item)">Detail</button>
              <button mat-menu-item (click)="editData(item)">Edit</button>
              <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>
            </mat-menu>
          </mat-list-item>
        </mat-list>
      </mat-card-content>
    </mat-card>
  </div>
```

Tambahkan juga css pada home.component.css
```css
.container{
    padding: 50px 100px 50px 100px;
  }
  .spacer{
    flex-grow: 1;
  }
  mat-list-item img {
    padding: 5px;
    width: 50px;
    float: left;
    margin-bottom: 10px;
  }
  .btn-tambah {
    float :right;
    margin: 10px 10% 10px 0 ;
    
  }
```
Kemudian kita lanjutkan ke tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya,

```html
<h3 mat-dialog-title>Tambah Koleksi</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Judul</mat-label>
        <input matInput [(ngModel)]="data.Nama">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Pengarang</mat-label>
        <input matInput [(ngModel)]="data.Pengarang">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Penerbit</mat-label>
        <input matInput [(ngModel)]="data.Penerbit">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Publikasi</mat-label>
        <input matInput [(ngModel)]="data.terbit">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Bahasa</mat-label>
        <input matInput [(ngModel)]="data.bahasa">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Page</mat-label>
        <input matInput [(ngModel)]="data.page">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Sinopsis</mat-label>
        <textarea matInput [(ngModel)]="data.sinopsis"></textarea>
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Gambar</mat-label>
        <input matInput [(ngModel)]="data.gambar">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Preview</mat-label>
        <input matInput [(ngModel)]="data.preview">
    </mat-form-field>

</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" (click)="simpan(data)">Simpan</button>
  </mat-dialog-actions>
```

Buat css juga,

```css
textarea{
    height: 100px;
}
```

Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat barusan, sehingga Ketika diklik tampilannya menjadi seperti ini.

![image](https://user-images.githubusercontent.com/62319865/88667970-378cab80-d10c-11ea-8ed5-7917d3f7ff6a.png)

Selanjutnya membuat rest-api,
Pertama download dulu coigniter 4 di https://codeigniter.com/download
Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi rest-api  dan Ketika ingin menjalankan dapat dengan peritah php spark serve. Selanjutnya buat databasenya seperti ini,
![image](https://user-images.githubusercontent.com/62319865/88668062-58550100-d10c-11ea-8e04-44296acecefd.png)
Ganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env), Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.

```java
database.default.hostname = localhost
database.default.database = peron-data
database.default.username = root
database.default.password = 
database.default.DBDriver = MySQLi
```

Pada folder Models, buat file baru Pmodel.php kemudian isi dengan kode berikut.

```
<?php

namespace App\Models;

use CodeIgniter\Model;

class Pmodel extends Model
{
   protected $table = 'todo';

   public function getperon($id = false)
   {
      if ($id === false) {
         return $this->findAll();
      } else {
         return $this->getWhere(['id' => $id])->getRowArray();
      }
   }
}
```

Fungsi getdata akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.
Kemudian dilanjut dengan mebuat file controller dengan nama peron.php. Setelah itu sesuaikan kodenya menjadi seperti berikut.

```php
<?php

namespace App\Controllers;

use App\Models\Pmodel;
use CodeIgniter\RESTful\ResourceController;

class Peron extends ResourceController
{
   protected $format = 'json';
   protected $modelName = 'use App\Models\Pmodel';

   public function __construct()
   {
      $this->mtodo = new Pmodel();
   }

   public function index()
   {
      $mtodo = $this->mtodo->getperon();

      foreach ($mtodo as $row) {
         $mtodo_all[] = [
            'id' => intval($row['id']),
            'judul' => $row['judul'],
            'deskripsi' => $row['deskripsi'],
            'jadwal_selesai' => $row['jadwal_selesai'],
         ];
      }

      return $this->respond($mtodo_all, 200);
   }
}
```
ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, deletedan lainnya akan mempermudah kita dalam membuat CRUD.
Kemudian variabel $format bertugas untuk mengatur format data yang ditampilkan dalam hal ini adalah json. Dan objek $pmodel untuk mengakses fungsi yang ada di dalam model Pmodel.php.
Buka file Routes.php kemudian tambahkan kode berikut ini dibawah
`$routes->get('/', 'Home::index'); `
sehingga menjadi seperti berikut.

```
$routes->get('/', 'Home::index');
$routes->resource('todo');
```

Kode diatas berfungsi untuk menangani resource controller. 
Tahap selanjutnya tambahkan fungsi insert berikut ini.
```php
public function insertperon($data)
   {
      $query = $this->db->table($this->table)->insert($data);
      if ($query) {
         return true;
      } else {
         return false;
      }
   }
```
Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database. Kemudian buka controller peron.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.

``` php
public function create()
   {
      $judul = $this->request->getPost('judul');
      $deskripsi = $this->request->getPost('deskripsi');
      $jadwal_selesai = $this->request->getPost('jadwal_selesai');

      $data = [
         'judul' => $judul,
         'deskripsi' => $deskripsi,
         'jadwal_selesai' => $jadwal_selesai
      ];

      $simpan = $this->mtodo->insertperon($data);

      if ($simpan == true) {
         $output = [
            'status' => 200,
            'message' => 'Berhasil menyimpan data',
            'data' => ''
         ];
         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Gagal menyimpan data',
            'data' => ''
         ];
         return $this->respond($output, 400);
      }
   }
```

Tambahkan pula kode berikut pada poron.php,

```php
public function show($id = null)
   {
      $mtodo = $this->mtodo->getperon($id);

      if (!empty($mtodo)) {
         $output = [
            'id' => intval($mtodo['id']),
            'judul' => $mtodo['judul'],
            'deskripsi' => $mtodo['deskripsi'],
            'jadwal_selesai' => $mtodo['jadwal_selesai'],
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Data tidak ditemukan',
            'data' => ''
         ];

         return $this->respond($output, 400);
      }
   }

   public function edit($id = null)
   {
      $mtodo = $this->mtodo->getperon($id);

      if (!empty($mtodo)) {
         $output = [
            'id' => intval($mtodo['id']),
            'judul' => $mtodo['judul'],
            'deskripsi' => $mtodo['deskripsi'],
            'jadwal_selesai' => $mtodo['jadwal_selesai'],
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Data tidak ditemukan',
            'data' => ''
         ];
         return $this->respond($output, 400);
      }
   }
```

Fungsi tersebut berguna untuk manampilkan detail dari data berdasarkan id. Dilanjutkan dengan membuka file model kemudian tambahkan fungsi updatedata untuk melakukan update pada data.

```php
public function updateperon($data, $id)
   {
      return $this->db->table($this->table)->update($data, ['id' => $id]);
   }
```

Kemudian bukan file peron.php dan tambahkan fungsi update berikut.

```php
public function update($id = null)
   {
      // menangkap data dari method PUT, DELETE
      $data = $this->request->getRawInput();

      // cek data berdasarkan id
      $mtodo = $this->mtodo->getperon($id);

      //cek todo
      if (!empty($mtodo)) {
         // update data
         $updateperon = $this->mtodo->updateperon($data, $id);

         $output = [
            'status' => true,
            'data' => '',
            'message' => 'sukses melakukan update'
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => false,
            'data' => '',
            'message' => 'gagal melakukan update'
         ];

         return $this->respond($output, 400);
      }
   }
```

Selanjutnya tambahkan fungsi untuk menghapus data, buka model dan tambahkan fungsi deletedata,

```php
public function deleteperon($id)
   {
      return $this->db->table($this->table)->delete(['id' => $id]);
   }
```
Kemudian untuk  controllernya tambahkan fungsi delete,

```php
public function delete($id = null)
   {
      // cek data berdasarkan id
      $mtodo = $this->mtodo->getperon($id);

      //cek todo
      if (!empty($mtodo)) {
         // delete data
         $deleteperon = $this->mtodo->deleteperon($id);

         $output = [
            'status' => true,
            'data' => '',
            'message' => 'sukses hapus data'
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => false,
            'data' => '',
            'message' => 'gagal hapus data'
         ];

         return $this->respond($output, 400);
      }
   }
```

Untuk pengecekkan menggunakan aplikasi postman. Dengan medownload di (https://www.postman.com/downloads/). Jalankan server CI terlebih dahulu dengan perintah php spark serve. Kemudian buka postman tulisankan localhost:8080/nama_controllernya dengan method GET, maka hasilnya akan seperti ini.
![image](https://user-images.githubusercontent.com/62319865/88668766-3c9e2a80-d10d-11ea-98d1-3c1f0aed0704.png)
Langkah selanjutnya menyambungkan koneksi antara angular dengan rest api CodeIgniter yang sudah telah dibuat. 
Hidupkan xampp, kemudian pindahkan projek rest api yang sudah dibuat ke dalam folder htdocs di xampp kalian dan ganti namanya menjadi rest-api. Lalu buat api service pada angular dengan perintah berikut.
`ng g service api`

kemudian sesuaikan kode pada api.service.ts,

```javascript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class ApiService {

  constructor(private http: HttpClient) { }
  apiUrl: any = 'http://localhost/rest-api/public/todo';

  baca() {
    return this.http.get(this.apiUrl);
  }
}
```

apiUrl merupakan base url dari rest api yang di gunkan untuk mengakses fungsi CRUD, sedangkan fungsi baca() merupakan digunakan untuk membaca data dari api. Kemudian buka file home.component.ts dan tambahkan seperti ini,

```javascript
// api service
import { ApiService } from '../api.service'; // import apiservice

@Component({
  selector: 'app-todo',
  templateUrl: './todo.component.html',
  styleUrls: ['./todo.component.css']
})
export class peronComponent implements OnInit {

  constructor(
    public dialog: MatDialog, //menambahkan variabel dialog
    public api: ApiService
  ) {
    this.getData()
  }

  todo: any = []
  getData() {
    this.api.baca().subscribe(res => {
      this.todo = res
    })
  }
...
...
```

Buka home.component.html dan sesuaikan kode yang ada menjadi seperti berikut.

```html
<div class="container">
  <button class="btn-tambah" mat-raised-button color="primary" (click)="buatKegiatan()">Add Activities</button>
  <mat-card>
    <mat-card-header>
      <mat-card-title>To Do List</mat-card-title>
    </mat-card-header>
    <mat-card-content>
      <mat-list>
        <mat-list-item *ngFor="let item of todo">
          <img matListAvatar src="assets/todo.png" alt="...">
          <h3 matLine> {{item.judul}} </h3>
          <p matLine>
            <span> {{item.deskripsi}} </span>
          </p>
          <p matLine>
            <span>Deadline : {{item.jadwal_selesai}}</span>
          </p>
          <button class="btn-edit" mat-raised-button color="accent">Edit</button>
          <button class="btn-selesai" mat-raised-button color="warn">Done</button>
        </mat-list-item>
      </mat-list>
    </mat-card-content>
  </mat-card>
</div>
```

Kita melakukan perulangan di dalam list item tersebut sehingga hasilnya menjadi seperti ini.
![image](https://user-images.githubusercontent.com/62319865/88667681-e8467b00-d10b-11ea-9f9f-d181c4a8f638.png)

Selanjutnya pada api.service.ts ditambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.

```javascript
simpan(data: any) {
    console.log(data)
    return this.http.post(this.apiUrl, data)
  }
```

Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.

Lalu buka `tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.
```javascript
import { Component, OnInit, Inject } from '@angular/core';
import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { ApiService } from '../api.service';

@Component({
  selector: 'app-tambah-data',
  templateUrl: './tambah-data.component.html',
  styleUrls: ['./tambah-data.component.css']
})
export class TambahDataComponent implements OnInit {

  data: any = {}
  constructor(
    public api: ApiService,
    public dialogRef: MatDialogRef<TambahDataComponent>,
    @Inject(MAT_DIALOG_DATA) public itemData: any
  ) {
    if (itemData != null) {
      this.data = itemData;
    }
  }

  ngOnInit(): void {
  }

  insert(data) {
      this.api.simpan(data).subscribe(res => {
        this.dialogRef.close(true)
      })
  }
}
```

fungsi insert untuk memanggil api dan melakukan penambahan data sesuai method pada api. Setelah itu, buka tambah-data.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.

```html
<h3 mat-dialog-title>Add New Activities</h3>
<div mat-dialog-content>
  <mat-form-field style="width: 100%;">
    <mat-label>Title</mat-label>
    <input matInput [(ngModel)]="data.judul">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Description</mat-label>
    <input matInput [(ngModel)]="data.deskripsi">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Deadline</mat-label>
    <input matInput [(ngModel)]="data.jadwal_selesai">
  </mat-form-field>
</div>
<mat-dialog-actions>
  <span class="spacer"></span>
  <button mat-button mat-dialog-close>Cancel</button>
  <button mat-raised-button color="primary" [mat-dialog-close]="true" (click)="insert(data)">Save</button>
</mat-dialog-actions>
```

Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.

```javascript
ubah(data) {
    return this.http.put(this.apiUrl + '/' + data.id, data)
  }
```
Fungsi diatas akan melakukan edit data sesuai dengan id data dan kita menggunakan method put.
Lalu tambahkan fungsi editdata pada file home.component.ts untuk memunculkan dialog edit.

```javascript
//fungsi untuk menampilkan dialog edit data
  editperon(data) {
    const dialogRef = this.dialog.open(TambahDataComponent, {
      width: '450px',
      data: data
    });
    dialogRef.afterClosed().subscribe(res => {
      this.getData() // menampilkan data setelah diperbarui
    });
  }
```

Dan jangan lupa di todo.component.html tambahkan trigger click pada button edit seperti ini.

```javascript
<button class="btn-edit" mat-raised-button color="accent" (click)="editperon(item)">Edit</button>
```

Selanjutnya buka tambah-data.component.ts dan sesuaikan fungsi insert menjadi seperti berikut.

```javascript
insert(data) {
    if (data.id == undefined) {
      this.api.simpan(data).subscribe(res => {
        this.dialogRef.close(true)
      })
    } else {
      this.api.ubah(data).subscribe(res => {
        this.dialogRef.close(true)
      })
    }
  }
```

Oke jadi ketika id nya kosong maka insert data baru, namun ketika idnya ada maka akan di update sesuai id.
Buka lagi file api.service.ts dan tambahkan fungsi hapus dengan method delete by id seperti berikut.

```javascript
hapus(id) {
    return this.http.delete(this.apiUrl + '/' + id)
  }
```
Terakhir di todo.component.ts tambahkan fungsi hapusperon dengan paramter id sehingga seperti ini.

```javascript
//fungsi untuk menghapus data
  hapusperon(id) {
    console.log('data dihapus')
    this.api.hapus(id).subscribe(res => {
      this.getData()
    })
  }
```
Dan tambahkan trigger onclick pada button hapus di file todo.component.html

```html
<button class="btn-selesai" mat-raised-button color="warn" (click)="hapusperon(item.id)">Done</button>
```

Kode diatas berfungsi untuk menghapus data berdasarkan id nya.
<br>
***

                                             Sekian dan terima kasih, telah membaca hingga selesai!

***