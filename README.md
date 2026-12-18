# ☕ Java Pattern Programs

A collection of **Java pattern programming** and number-logic solutions, written to strengthen my understanding of **loops, nested loops and problem solving**.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

## 📚 Topics I practice

- ⭐ Star patterns: right triangle, pyramid, inverted pyramid, diamond, hollow shapes
- 🔢 Number patterns: Floyd's triangle, Pascal's triangle, number pyramids
- 🔤 Character and alphabet patterns
- 🧮 Number logic: prime, palindrome, Armstrong, factorial, Fibonacci and more

## ▶️ Example: Pyramid

```java
public class Pyramid {
    public static void main(String[] args) {
        int n = 5;
        for (int i = 1; i <= n; i++) {
            System.out.print(" ".repeat(n - i));
            System.out.println("* ".repeat(i));
        }
    }
}
```

```
    *
   * *
  * * *
 * * * *
* * * * *
```

## ▶️ How to run

```bash
javac Pyramid.java
java Pyramid
```

## 👤 Author

**Mavilla Nithin Kumar** — [Portfolio](https://nithin0566.github.io/nithinmavilla/) · [GitHub](https://github.com/Nithin0566)
