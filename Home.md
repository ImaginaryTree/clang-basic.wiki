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
            
        //Block input dan ouput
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
| Struktur | Keterangan |
|:----:|:----|
|``int alas, tinggi; ``| Mendeklarasikan variable alas dan ditinggi untuk mendapatkan nilai inputan dari user|
|``limasSegitiga hitung = new limasSegitiga();``|Deklarasi Object untuk bisa terhubung ke class Segitigas|
|||
|||
|||


### file Segitiga.java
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
