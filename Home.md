# Reader (abstract)

```
Reader (abstract)
├── BufferedReader
├── InputStreamReader
│   └── FileReader
├── CharArrayReader
└── StringReader
```

📘 **Notes**:
- **Reader** is the abstract base class for all character stream readers.
- **BufferedReader** adds efficient buffering and `readLine()`.
- **InputStreamReader** bridges byte streams to character streams.
- **FileReader** is a subclass using the default charset.
- **CharArrayReader** reads from a `char[]` array.
- **StringReader** reads directly from a `String`.

## 🔷 Java Character Reader Hierarchy (up to `CharArrayReader`)

| Class               | Type      | Example of Construction                                                | Common Methods to Read                      |
|---------------------|-----------|------------------------------------------------------------------------|---------------------------------------------|
| `Reader`            | Abstract  | ❌ Cannot be instantiated                                              | `read()`, `read(char[])`, `close()`         |
| `BufferedReader`    | Concrete  | `new BufferedReader(new FileReader("file.txt"))`                      | `read()`, `readLine()`, `read(char[])`      |
| `InputStreamReader` | Concrete  | `new InputStreamReader(new FileInputStream("file.txt"))`              | `read()`, `read(char[])`, `close()`         |
| `FileReader`        | Concrete  | `new FileReader("file.txt")`                                          | `read()`, `read(char[])`, `close()`         |
| `CharArrayReader`   | Concrete  | `new CharArrayReader(new char[]{'H','e','l','l','o'})`                | `read()`, `read(char[])`, `close()`         |
| `StringReader`      | Concrete  | `new StringReader("Hello World")`                                     | `read()`, `read(char[])`, `close()`         |

---

## 📝 Explanation

### `BufferedReader`
- **Wraps** another Reader (e.g., `FileReader`, `InputStreamReader`)
- **Adds buffering** and the powerful `readLine()` method

```java
BufferedReader br = new BufferedReader(new FileReader("data.txt"));
String line = br.readLine();
```
---

### `InputStreamReader`
- **Converts byte streams** (e.g., `FileInputStream`) into character streams
- Useful when you need to handle **character encodings** like UTF-8

```java
InputStreamReader isr = new InputStreamReader(new FileInputStream("data.txt"), "UTF-8");
int ch = isr.read();
```

---

### `FileReader`
- A **convenience class** for reading character files
- Equivalent to `new InputStreamReader(new FileInputStream(...))` with default charset

```java
FileReader fr = new FileReader("file.txt");
int ch = fr.read();
```

---

### `CharArrayReader`
- Reads from a `char[]` (character array)
- Good for **in-memory data** or **testing**

```java
CharArrayReader car = new CharArrayReader(new char[]{'A','B','C'});
int ch = car.read();
```

---

### `StringReader`
- Reads characters from a **`String` as a stream**

```java
StringReader sr = new StringReader("Hello");
int ch = sr.read();
```
