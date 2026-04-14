# Блок 1: Java Core — Глибоке занурення

## 1. OOP (Об'єктно-орієнтоване програмування)

### 2.2 `clone()`

- **Shallow Copy (Поверхнева):** Копіює примітиви та посилання. Якщо у об'єкта є поле `List`, копія буде посилатися на той самий список. Зміни в списку копії вплинуть на оригінал.
    
- **Deep Copy (Глибока):** Ми вручну створюємо `new List()` і копіюємо елементи.
    

**Нюанс для NIX:** Інтерфейс `Cloneable` — це маркер. Якщо його не імплементувати і викликати `clone()`, отримаєш `CloneNotSupportedException`. Але краще використовувати **Copy Constructor**:

Java

```
public User(User other) {
    this.name = other.name;
    this.age = other.age;
    this.roles = new ArrayList<>(other.roles); // Глибока копія списку
}
```



## 
### 4.3 Типи посилань (`java.lang.ref`)

1. **Strong:** `Object o = new Object()`. Поки є, GC не чіпає.
    
2. **Soft:** Видаляється, тільки якщо пам'ять закінчується (OutOfMemory). Ідеально для кешування.
    
3. **Weak:** Видаляється при _будь-якій_ збірці сміття. Використовується в `WeakHashMap`.
    
4. **Phantom:** Дозволяє відстежити, коли об'єкт видалили з пам'яті (заміна `finalize`).
    

---

## 5. Exceptions (Винятки)

### 5.1 Ієрархія

- `Object` -> `Throwable`
    
    - **`Error`:** Критичні помилки JVM (`StackOverflowError`, `OutOfMemoryError`). Додаток не може продовжити роботу.
        
    - **`Exception`:**
        
        - **Checked (Compile-time):** Успадковуються від `Exception` (але не `Runtime`). Ми **зобов'язані** їх обробити (`try-catch` або `throws`). Приклад: `IOException`, `SQLException`. Це "форс-мажори", які ми передбачаємо.
            
        - **Unchecked (Runtime):** Успадковуються від `RuntimeException`. Вказують на помилки в логіці програми. Приклад: `NullPointerException`, `IndexOutOfBoundsException`. Їх треба виправляти в коді, а не ловити.
            

### 5.2 Try-with-resources

До Java 7 ми писали `finally { stream.close(); }`. Тепер, якщо клас імплементує `AutoCloseable`, ресурс закриється сам:

Java

```
// Ресурс (файл) закриється автоматично, навіть якщо вилетить помилка
try (BufferedReader br = new BufferedReader(new FileReader("path"))) {
    return br.readLine();
} catch (IOException e) {
    e.printStackTrace();
}
```