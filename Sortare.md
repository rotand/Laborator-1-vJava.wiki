Welcome to the Laborator-1-vJava wiki!
Sortare
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package algoritmdecautare;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;

/**
 *
 * @author User
 */
public class AlgoritmDeCautare {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) throws IOException {
        // TODO code application logic here
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        System.out.println("Introduceti Inceputul vectorului:");
        String string = reader.readLine();
        int numberMin = Integer.parseInt(string);
        System.out.println("Introduceti Sfirsitul vectorului");
        String stringmax = reader.readLine();
        int numberMax = Integer.parseInt(stringmax);
        System.out.println("Introduceti pasul dorit");
        String stringPas = reader.readLine();
        int numberPas = Integer.parseInt(stringPas);
        
        ArrayList<Integer> vector = new ArrayList<Integer>();
        for (int i = numberMin; i < numberMax; i = i + numberPas) {
            vector.add(i);
            System.out.println(i);
        }
        
        
        
        
        }
    
}
