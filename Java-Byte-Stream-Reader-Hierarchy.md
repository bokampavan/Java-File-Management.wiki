## 🔷 Java Byte Stream Reader Hierarchy (up to `ByteArrayInputStream`)

### 📦 Class Hierarchy Tree
```
java.io.InputStream (Abstract)
├── FileInputStream (Concrete)
├── ByteArrayInputStream (Concrete)
├── PipedInputStream (Concrete)
├── FilterInputStream (Abstract)
│   └── DataInputStream (Concrete)
└── BufferedInputStream (Concrete)
```

---

### 📋 Class Summary Table

| Class               | Type      | Example Construction                                                   | Common Methods                           |
|---------------------|-----------|------------------------------------------------------------------------|-------------------------------------------|
| `InputStream`        | Abstract  | ❌ Cannot be instantiated directly                                     | `read()`, `read(byte[])`, `close()`       |
| `FileInputStream`    | Concrete  | `new FileInputStream("file.bin")`                                     | `read()`, `read(byte[])`, `close()`       |
| `BufferedInputStream`| Concrete  | `new BufferedInputStream(new FileInputStream("file.bin"))`            | `read()`, `read(byte[])`, `close()`       |
| `ByteArrayInputStream`| Concrete| `new ByteArrayInputStream(new byte[]{1, 2, 3})`                        | `read()`, `read(byte[])`, `reset()`       |
| `PipedInputStream`   | Concrete  | `new PipedInputStream(pipedOutputStream)`                             | `read()`, `read(byte[])`, `close()`       |
| `FilterInputStream`  | Abstract  | ❌ Not used directly                                                   | Base for others like `DataInputStream`    |
| `DataInputStream`    | Concrete  | `new DataInputStream(new FileInputStream("data.bin"))`                | `readInt()`, `readUTF()`, `readByte()`    |

---

### 📝 Class Usage & Examples

```java
// 1. InputStream (Abstract)
// Base class for all byte input streams
// Cannot be instantiated directly

// 2. FileInputStream
FileInputStream fis = new FileInputStream("file.bin");
int b1 = fis.read();

// 3. BufferedInputStream
BufferedInputStream bis = new BufferedInputStream(new FileInputStream("file.bin"));
int b2 = bis.read();

// 4. ByteArrayInputStream
ByteArrayInputStream bais = new ByteArrayInputStream(new byte[]{10, 20, 30});
int b3 = bais.read();

// 5. PipedInputStream (used with PipedOutputStream)
PipedOutputStream pos = new PipedOutputStream();
PipedInputStream pis = new PipedInputStream(pos);

// 6. FilterInputStream (Abstract)
// Designed for creating filters over byte streams
// Not used directly

// 7. DataInputStream
DataInputStream dis = new DataInputStream(new FileInputStream("data.bin"));
int val = dis.readInt();
```