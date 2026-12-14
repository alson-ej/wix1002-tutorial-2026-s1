# **Tutorial 7: *File Input and Output***
# 24226197 Liang Wen Je

### ✦Question 1  
Write statements for each of the following

#### a. Store ten random integers within 0 to 1000 to a text file name integer.txt.
```java
try {
    PrintWriter out = new PrintWriter(new FileOutputStream("integer.txt"));
    for (int i = 0; i < 10; i++) {
        out.println((int) (Math.random() * 1001));
    }
    out.close();
} catch (FileNotFoundException e) {
    System.out.println("Problem with file output");
}
```

#### b. Read from the text file generated in a. Display all the integer and the largest integer.
```java
try {
    Scanner in = new Scanner(new FileInputStream("integer.txt"));
    int largest = Integer.MIN_VALUE;
    while (in.hasNextInt()) {
        int num = in.nextInt();
        System.out.println(num);
        if (num > largest) largest = num;
    }
    in.close();
    System.out.println("Largest integer: " + largest);
} catch (FileNotFoundException e) {
    System.out.println("Problem with file input");
}
```

#### c. Store ten random integers within 0 to 1000 to a binary file name integer.dat.
```java
try {
    ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("integer.dat"));
    for (int i = 0; i < 10; i++) {
        out.writeInt((int) (Math.random() * 1001));
    }
    out.close();
} catch (IOException e) {
    System.out.println("Problem with file output");
}
```

#### d. Read from the binary file generated in c. Display all the integer and the average.
```java
try {
    ObjectInputStream in = new ObjectInputStream(new FileInputStream("integer.dat"));
    int sum = 0, count = 0;
    try {
        while (true) {
            int num = in.readInt();
            System.out.println(num);
            sum += num;
            count++;
        }
    } catch (EOFException e) {
        // end of file reached
    }
    in.close();
    System.out.println("Average: " + (double) sum / count);
} catch (IOException e) {
    System.out.println("Problem with file input");
}
```

### ✦Question 2  
Correct the error for the following statements.

#### a.  
```text
Question
    PrintWriter out = new PrintWriter(new FileOutputStream("d:\data\matrix.txt"));
```
```java
Answer
    PrintWriter out = new PrintWriter(new FileOutputStream("d:\\data\\matrix.txt"));
```

#### b.  
```text
Question
    try {
      PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
      out.close();
    } catch (FileNotFoundException e) {
      System.out.println("Problem with file output");
    }
```
```java
Answer
    PrintWriter out = null;
    try {
        out = new PrintWriter(new FileOutputStream("data.txt"));
    } catch (FileNotFoundException e) {
        System.out.println("Problem with file output");
    }
    out.close();
```

#### c.  
```text
Question
    int num;
    Scanner a = new Scanner(new FileInputStream("data.dat"));
    num = a.readInt();
    a.close();
```
```java
Answer
    int num;
    ObjectInputStream a = new ObjectInputStream(new FileInputStream("data.dat"));
    num = a.readInt();
    a.close();
```

#### d.  
```text
Question
    ObjectOutputStream o = new ObjectOutputStream(new FileOutputStream("data.dat"));
    o.print('A');
    o.close();
```
```java
Answer
    ObjectOutputStream o = new ObjectOutputStream(new FileOutputStream("data.dat"));
    o.writeChar('A');
    o.close();
```

### ✦Question 3  
Write a program that convert a sentence into binary number (ASCII code 8 bit) and store it in a text file named data.txt. Then, read from the text file and display the sentence.

```java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.PrintWriter;
import java.util.Scanner;

public class SentenceToBinary {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter a sentence: ");
        String sentence = input.nextLine();

        try {
            PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
            for (int i = 0; i < sentence.length(); i++) {
                String binary = Integer.toBinaryString(sentence.charAt(i));
                while (binary.length() < 8) {
                    binary = "0" + binary;
                }
                out.print(binary + " ");
            }
            out.close();
        } catch (FileNotFoundException e) {
            System.out.println("Problem with file output");
        }

        try {
            Scanner in = new Scanner(new FileInputStream("data.txt"));
            String result = "";
            while (in.hasNext()) {
                String binary = in.next();
                System.out.print(binary + " ");
                result += (char) Integer.parseInt(binary, 2);
            }
            in.close();
            System.out.println();
            System.out.println("Sentence: " + result);
        } catch (FileNotFoundException e) {
            System.out.println("Problem with file input");
        }
    }
}
```
