import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.Scanner;

public class AdventureTime {

    public static void main(String[] args) {
        String fileOne = "inputOneTwo.txt";
        String fileTwo = "inputThreeFour.txt";

        int challengeOneAnswer = challengeOne(fileOne);
        int challengeTwoAnswer = challengeTwo(fileOne);
        int challengeThreeAnswer = challengeThree(fileTwo);
        int challengeFourAnswer = challengeFour(fileTwo);

        System.out.println("Challenge 1: " + challengeOneAnswer);
        System.out.println("Challenge 2: " + challengeTwoAnswer);
        System.out.println("Challenge 3: " + challengeThreeAnswer);
        System.out.println("Challenge 4: " + challengeFourAnswer);

        writeFileAllAnswers(challengeOneAnswer, challengeTwoAnswer, challengeThreeAnswer, challengeFourAnswer);
    }

    public static ArrayList<String> readFile(String filename) {
        ArrayList<String> list = new ArrayList<String>();
        File f = new File(filename);
        
        try {
            Scanner sc = new Scanner(f);
            while (sc.hasNextLine()) {
                String line = sc.nextLine();
                line = line.trim();
                if (line.length() > 0) {
                    list.add(line);
                }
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
            
            String out1 = "Challenge 1 Answer: " + a1;
            String out2 = "Challenge 2 Answer: " + a2;
            String out3 = "Challenge 3 Answer: " + a3;
            String out4 = "Challenge 4 Answer: " + a4;
            
            pw.println(out1);
            pw.println(out2);
            pw.println(out3);
            pw.println(out4);
            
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
        ArrayList<String> lines = readFile(filename);
        int count = 0;
        
        for (int i = 1; i < lines.size(); i++) {
            String prevStr = lines.get(i - 1);
            String currStr = lines.get(i);
            
            int prev = Integer.parseInt(prevStr);
            int curr = Integer.parseInt(currStr);
            
            if (curr > prev) {
                count = count + 1;
            }
        }
        
        return count;
    }

    public static int challengeTwo(String filename) {
        ArrayList<String> lines = readFile(filename);
        int count = 0;
        
        for (int i = 0; i < lines.size() - 3; i++) {
            int a = Integer.parseInt(lines.get(i));
            int b = Integer.parseInt(lines.get(i + 1));
            int c = Integer.parseInt(lines.get(i + 2));
            int d = Integer.parseInt(lines.get(i + 3));
            
            int sum1 = a + b + c;
            int sum2 = b + c + d;
            
            if (sum2 > sum1) {
                count = count + 1;
            }
        }
        
        return count;
    }

    public static int challengeThree(String filename) {
        ArrayList<String> lines = readFile(filename);
        int horizontal = 0;
        int depth = 0;
        
        for (int i = 0; i < lines.size(); i++) {
            String currentLine = lines.get(i);
            int spaceIndex = currentLine.indexOf(" ");
            String command = currentLine.substring(0, spaceIndex);
            String numberStr = currentLine.substring(spaceIndex + 1);
            int value = Integer.parseInt(numberStr);
            
            if (command.equals("forward")) {
                horizontal = horizontal + value;
            }
            if (command.equals("down")) {
                depth = depth + value;
            }
            if (command.equals("up")) {
                depth = depth - value;
            }
        }
        
        int answer = horizontal * depth;
        return answer;
    }

    public static int challengeFour(String filename) {
        ArrayList<String> lines = readFile(filename);
        int horizontal = 0;
        int depth = 0;
        int aim = 0;
        
        for (int i = 0; i < lines.size(); i++) {
            String currentLine = lines.get(i);
            int spaceIndex = currentLine.indexOf(" ");
            String command = currentLine.substring(0, spaceIndex);
            String numberStr = currentLine.substring(spaceIndex + 1);
            int value = Integer.parseInt(numberStr);
            
            if (command.equals("down")) {
                aim = aim + value;
            }
            if (command.equals("up")) {
                aim = aim - value;
            }
            if (command.equals("forward")) {
                horizontal = horizontal + value;
                depth = depth + (aim * value);
            }
        }
        
        int answer = horizontal * depth;
        return answer;
    }
}
