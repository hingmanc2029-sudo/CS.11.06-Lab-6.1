import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.Scanner;

public class AdventureTime {

    public static void main(String[] args) {
        String firstFile = "testInputOneTwo.txt";
        String secondFile = "testInputThreeFour.txt";

        int ans1 = challengeOne(firstFile);
        int ans2 = challengeTwo(firstFile);
        int ans3 = challengeThree(secondFile);
        int ans4 = challengeFour(secondFile);

        System.out.println("Challenge 1: " + ans1);
        System.out.println("Challenge 2: " + ans2);
        System.out.println("Challenge 3: " + ans3);
        System.out.println("Challenge 4: " + ans4);

        writeFileAllAnswers(ans1, ans2, ans3, ans4);
    }

    public static ArrayList<String> readFile(String filename) {
        ArrayList<String> list = new ArrayList<String>();
        File f = new File(filename);
        
        try {
            Scanner sc = new Scanner(f);
            while (sc.hasNextLine()) {
                String currentLine = sc.nextLine();
                currentLine = currentLine.trim();
                list.add(currentLine);
            }
            sc.close();
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + filename);
            e.printStackTrace();
        }
        
        return list;
    }

    public static void writeFileAllAnswers(int a1, int a2, int a3, int a4) {
        try {
            FileWriter fw = new FileWriter("AdventureTime.txt");
            PrintWriter pw = new PrintWriter(fw);
            
            String line1 = "Challenge 1 Answer: " + a1;
            String line2 = "Challenge 2 Answer: " + a2;
            String line3 = "Challenge 3 Answer: " + a3;
            String line4 = "Challenge 4 Answer: " + a4;
            
            pw.println(line1);
            pw.println(line2);
            pw.println(line3);
            pw.println(line4);
            
            pw.flush();
            pw.close();
            fw.close();
            
            System.out.println("Successfully wrote answers to AdventureTime.txt");
        } catch (IOException e) {
            System.out.println("An error occurred writing to the file.");
            e.printStackTrace();
        }
    }

    public static int challengeOne(String filename) {
        ArrayList<String> data = readFile(filename);
        int result = 0;
        
        return result; 
    }

    public static int challengeTwo(String filename) {
        ArrayList<String> data = readFile(filename);
        int result = 0;
        
        return result;
    }

    public static int challengeThree(String filename) {
        ArrayList<String> data = readFile(filename);
        int result = 0;
        
        return result;
    }

    public static int challengeFour(String filename) {
        ArrayList<String> data = readFile(filename);
        int result = 0;
        
        return result;
    }
}
