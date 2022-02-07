# FRQ Takeaways

[link to all frqs](https://replit.com/@PaulBokelman/all-frqs#Main.java)
**FRQ5 Question 1 & 2 have input the rest are just showcasing code**

## FRQ 2

My biggest takeaway in FRQ2 was actually learning about the basic structure of Java files and how they are layed out. Because I did this FRQ very early into the trimester I had very minimal understanding of how object oriented programming worked and this helped me understand that in a very basic way.

__Light Sequence__

```java
public class LightSequence {
    String sequence;
    public String toString() {
        return sequence;
    }
    public LightSequence(String sequence) {
        this.sequence = sequence;
    }
    public String insertSegment(String segment, int ind) {
        String newSequence = "";
        for (int i = 0; i < segment.length(); i++) {
            if (i == ind) {
                newSequence = segment.substring(0, ind) + segment + segment.substring(ind, segment.length() - 1);
            }

        }
        return newSequence;
    }
    public void changeSequence(String newSequence) {
        sequence = newSequence;
    }
}

class RunLightSequence {
    public static void run() {
        LightSequence show = new LightSequence("0101 0101 0101");
        System.out.println("Display");
        show.changeSequence("0011 0011 0011");
        String resultSeq = show.insertSegment("1111 1111", 4);
        String previousSequence = show.toString();
        String newSeq = previousSequence.replaceFirst("11", "");
        double result = Math.sqrt(1*1 + 2*2);
    }
}
```

## FRQ 3

Each question in FRQ3 taught me something new. The first question about drawing a square on the grid helped me greater understand the mathematical operators in Java and helped me think about the problem on a more technical level. This FRQ question also helped me get started and understand the `Math` helper class in Java. The second question in the FRQ was the RSVP question. This question really just refined my logical conditioning understanding in the world of Java and was overall pretty simple for me to complete.

## FRQ 4

FRQ4 was a very important FRQ for me because it finally forced me to use a constructor and actually understand what it did. This FRQ also helped me understand the best practices when writing methods and static variables/methods.

## FRQ 5

Before this FRQ I had never used lists in Java. They were always a concept that I wanted to learn but didn't want to put the time in to understand, this FRQ changed that. This FRQ forced me to use, understand and actually implement a Java list into a real world problem.

## FRQ 6

Expanding on FRQ 5, FRQ 6 had me use Array Lists instead of just basic lists. On top of just using array lists the FRQ had me use the built in methods that were wrapped around the Array class.

## FRQ 7

Expanding further on my understanding of lists and array lists, this FRQ gave me a greater understanding of actually working with arrays in a Java program. This FRQ helped me traverse, search and sort array lists and helped me get a greater understanding of their use cases. 

## FRQ 8

A very important concept for FRQ 8 that had me really thinking was a 2d array. A 2d array is a very similar concept to a regular array but with 1 big difference; they can be nested hence 2d. This makes them very useful in lots of complex algorithms and use-cases .

## FRQ 9

This FRQ focused a-lot on the object oriented part of Java. In this FRQ I learned more about sub and super classes. Although I still don't have a great understanding of super and sub classes I can still understand them in context. 