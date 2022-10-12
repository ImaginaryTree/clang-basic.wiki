``` java
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */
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
