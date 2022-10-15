### file tugas1_rumussegitiga.java
``` java
package tugas1_rumussegitiga;

//import class
import Segitiga.*;
import java.util.Scanner;

/**
 *
 * @author ASUS TUF
 */

public class Tugas1_RumusSegitiga {

    /**
     * @param args the command line arguments
     */

    public static void main(String[] args) {
        // TODO code application logic here
        int alas, tinggi;
        
        {// Block menghitung limas Sgitiga
            limasSegitiga hitung = new limasSegitiga();
            Scanner inScanner = new Scanner(System.in);
            
            //input dan ouput
            System.out.println("Masukan alas   : ");
            alas = inScanner.nextInt();
            System.out.println("Masukan tinggi :");
            tinggi = inScanner.nextInt();
            
            //send data ke class limasSegitiga.java
            hitung.setInput(alas, tinggi);
            //get data dari class limasSegitiga.java
            System.out.println("Hasil = "+hitung.getInput());
        }
        
        
        
    }
    
}


```
### Penjelasan program dalam file tugas1_rumussegitiga.java
pada file **tugas1_rumussegitiga.java** dilakukan import class **limasSegitiga.java** untuk melakukan perhitungan luas permukaan limas segitiga dan class  **Scanner** untuk melakukan input output melalui user, lalu didalam method main dideklarasikan sebuah variable `alas` dan `tinggi` untuk menampung nilai inputan dari user yang berupa nilai alas dan nilai tinggi. didalam sebuah **Block** terdapat pendeklarasian object `inScanner` dan `hitung` untuk class `scanner` dan class `limasSegitiga` sehingga dapat menggunakan method dalam class tersebut melalui object yang dibuat. Setelah itu dengan menggunakan method dari class `scanner` variable `alas` dan `tinggi` akan menyimpan nilai alas dan tinggi yang di inputkan oleh user lalu nilai tersebut akan dikirimkan ke class `limassegitiga.java` menggunakan method `setter` yang dimiliki oleh class tersebut. Setelah dilakukan proses perhitungan pada class `limassegitiga` class tersebut akan memberikan pengmbalian nilai melalui method getter, sehingga pada method main dapat melakukan print untuk nilai hasil perhitungan luas permukaan limas segitiga. berikut adalah output dari class file tugas1_rumussegitiga.java.


``` java
run:
Masukan alas   : 8

Masukan tinggi :7
Hasil = 112.0
BUILD SUCCESSFUL (total time: 4 seconds)

```


### file limasSegitiga.java
``` java
package Segitiga;

/**
 *
 * @author ASUS TUF
 */
public class limasSegitiga {
    //field
    private int alas;
    private int tinggi;
    
    //setter
    public void setInput(int alas, int tinggi){
        this.alas = alas;
        this.tinggi = tinggi;
    }
    
    //method untuk menghitung luas limas segitiga
    private float HitungLimasSegitiga(){
        float hasil = (1/2f * this.alas * this.tinggi) + (3 * this.alas * this.alas);
        return hasil;
    }
    
    //getter
    public float getInput(){
        return HitungLimasSegitiga();
    }
}
```
### Penjelasan program dalam file limasSegitiga.java
pada file class `limasSegitiga.java` di deklarasikan class `Public` bernama limasSegitiga, file dan class diwajibkan memiliki nama yang sama dan alasan kenapa modifier dari class tersebut `Public `yaitu agar kedua file class dapat terhubung satu sama lain meskipun file class tersebut disimpat pada directory yang berbeda. Didalam class terdapat 3 method, dimana satunya bersifat `private` bernama `HitungLimasSegitiga()` dan sisanya `setInput()` dan `getInput` yang bersifat `public` karena kedua method tersebut yang akan menjadi jalanya keluar masuk suatu data. Lalu dideklarasikan juga 2 **field** integer alas dan tinggi yang bersifat `private` yang dimana modifier `private` digunakan agar sebuah **field** atau method hanya bisa digunakan oleh semua yang ada di dalam class itu sendiri dan tidak bisa digunakan oleh class lain melalui object yang di deklarasikan pada class tersebut. Method `setInput` akan menerima inputan dari class lain lalu inputan tersebut akan disimpan kedalam **field** alas dan tinggi. Lalu perhitungan akan dilakukan pada method method `HitungLimasSegitiga()` dan hasil pengembalian method tersebut akan menjadi pengembalian nilai dari method `getInput`. Sehingga pada class `tugas1_rumussegitiga` dapat melakukan print hasil pehitungan luas permukaan dari limas sgitiga.