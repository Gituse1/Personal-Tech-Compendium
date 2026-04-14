## 1. Створення потоків (Creation)

В Java є три основні способи створити потік.

### 1.1 Успадкування від `Thread`

Найстаріший спосіб. Не рекомендований, бо Java не підтримує множинне успадкування (якщо успадкувався від `Thread`, не зможеш від іншого класу).

Java

```
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in: " + getName());
    }
}
// Запуск: new MyThread().start();
```

### 1.2 Реалізація `Runnable` (Рекомендовано)

Це функціональний інтерфейс. Дозволяє відділити задачу (логіку) від виконання (потоку).

Java

```
Runnable task = () -> System.out.println("Running inside: " + Thread.currentThread().getName());
Thread thread = new Thread(task);
thread.start();
```

### 1.3 `Callable` та `Future` (Для повернення результату)

`Runnable` повертає `void` і не може кидати `checked exceptions`. `Callable` вирішує ці проблеми.

Java

```
Callable<Integer> task = () -> {
    Thread.sleep(1000);
    return 123;
};
ExecutorService executor = Executors.newFixedThreadPool(1);
Future<Integer> future = executor.submit(task);

// future.get() заблокує поточний потік, доки результат не буде готовий
System.out.println(future.get()); 
executor.shutdown();
```

### ⚠️ Головне питання NIX: `start()` vs `run()`

- **`t.start()`**: Створює **новий стек пам'яті**, реєструє потік в ОС і викликає `run()` паралельно.
    
- **`t.run()`**: Просто викликає метод у **поточному** потоці (як звичайний виклик методу). Багатопотоковості не буде.
    

---

## 2. Життєвий цикл потоку (Lifecycle)

Потік може бути в одному зі станів (`Thread.State`):

1. **NEW**: Створений, але `start()` ще не викликаний.
    
2. **RUNNABLE**: Виконується (або чекає на час процесора в черзі ОС).
    
3. **BLOCKED**: Чекає на монітор (хтось інший зайшов у `synchronized`).
    
4. **WAITING**: Чекає на сигнал (`wait()`, `join()`).
    
5. **TIMED_WAITING**: Чекає певний час (`sleep(1000)`, `wait(1000)`).
    
6. **TERMINATED**: Завершив роботу (успішно або з помилкою).
    

---

## 3. Синхронізація та Пам'ять (Synchronization)

Кожен об'єкт в Java має **Monitor** (Lock/Mutex). Це механізм блокування.

### 3.1 Ключове слово `synchronized`

Гарантує, що блок коду виконується **тільки одним потоком одночасно**.

- **Instance Method (`synchronized void method()`):**
    
    - Блокує поточний об'єкт (`this`).
        
    - Поки один потік тут, інші не можуть зайти в _жоден_ синхронізований метод цього об'єкта.
        
- **Static Method (`static synchronized void method()`):**
    
    - Блокує об'єкт класу (`MyClass.class`). Глобальний лок.
        
- **Synchronized Block (Рекомендовано):**
    
    - Дозволяє зменшити зону блокування (Critical Section).
        
    
    Java
    
    ```
    Object lock = new Object();
    void safeMethod() {
        // ... код, який можна виконувати паралельно ...
        synchronized (lock) {
            // ... код, який треба захистити (зміна спільних змінних) ...
        }
    }
    ```
    

### 3.2 `volatile` (Видимість, а не атомарність)

Вирішує проблему **кешування CPU**.

- **Проблема:** Ядро 1 взяло змінну `flag=true` у свій кеш. Ядро 2 змінило `flag=false` у RAM. Ядро 1 все ще думає, що `flag=true`.
    
- **Рішення:** `volatile boolean flag`. JVM гарантує, що читання і запис йдуть прямо в RAM.
    
- **Happens-before:** Запис у `volatile` змінну гарантовано станеться _до_ читання цієї змінної іншим потоком.
    

**Пастка:** `volatile int count++` — **НЕ безпечно**! Це операція "Read-Modify-Write". Поки один потік читає, інший може вже змінити. Тут треба `Atomic`.

### 3.3 `wait()`, `notify()`, `notifyAll()`

Методи для спілкування між потоками.

- Знаходяться в класі `Object` (бо монітор є у об'єкта).
    
- **Обов'язково** викликати всередині `synchronized` блоку по цьому об'єкту. Інакше — `IllegalMonitorStateException`.
    
- **`wait()`**: Відпускає монітор і засинає.
    
- **`notify()`**: Будить один випадковий потік, що чекає на цьому моніторі.
    

---

## 4. Проблеми багатопотоковості

### 4.1 Race Condition (Стан гонитви)

Помилка проектування, коли результат залежить від того, в якому порядку потоки доберуться до даних.

- _Приклад:_ Два потоки роблять `if (map.containsKey("key"))` одночасно, обидва бачать `false` і обидва роблять вставку.
    
- _Лікування:_ `synchronized` або `Concurrent` колекції.
    

### 4.2 Deadlock (Взаємне блокування)

Ситуація, коли потік А тримає ресурс 1 і чекає 2, а потік Б тримає 2 і чекає 1.

- _Лікування:_ Завжди захоплювати ресурси в **однаковому порядку** (спочатку 1, потім 2).
    

![Зображення: Deadlock diagram resource allocation](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcQVlafrK3zIDgAXcLZq-3zF0m5RUs5uxXGp_8qtZrJk9qMSskYmNIt4Zk_ahVUuG2Mxn7UoGFpaSBX6W0FjEtDiSEzDesds1MKlhKiIQiIQpDVlR-8)

Shutterstock

Огляд

---

## 5. java.util.concurrent (JUC) — Сучасний підхід

### 5.1 Atomic Variables (`AtomicInteger`, `AtomicBoolean`)

Працюють **без блокувань** (Lock-free), використовуючи інструкцію процесора **CAS (Compare-And-Swap)**.

- _Логіка:_ "Запиши в пам'ять нове значення, тільки якщо старе значення все ще дорівнює тому, що я прочитав".
    
- Набагато швидше за `synchronized`.
    

### 5.2 ConcurrentHashMap

- **Java 7:** Segment Locking (розбивала карту на сегменти, блокувала тільки частину).
    
- **Java 8+:**
    
    - Читання (`get`): **Non-blocking** (взагалі без блокувань, завдяки `volatile` в Node).
        
    - Запис (`put`): Використовує **CAS** для вставки в порожній бакет. Якщо бакет зайнятий — використовує `synchronized` **тільки на першій ноді** цього бакета.
        
    - _Результат:_ Одночасний доступ тисяч потоків майже без втрати швидкості.
        

### 5.3 ExecutorService (Thread Pools)

Замість створення нових потоків (`new Thread`), ми перевикористовуємо існуючі.

- `FixedThreadPool(n)`: Фіксована кількість потоків.
    
- `CachedThreadPool`: Створює скільки треба, видаляє зайві.
    
- `ScheduledThreadPool`: Для запуску по таймеру.
    

---

### Чек-ліст для самоперевірки перед NIX:

1. У чому різниця між `synchronized` Map і `ConcurrentHashMap`? (Відповідь: рівень блокування — вся карта проти однієї ноди).
    
2. Як працює `volatile`? (Відповідь: visibility + happens-before, але не atomicity).
    
3. Чи може `Deadlock` статися з одним потоком? (Ні, потрібно мінімум два).
    
4. Чому `wait` в `Object`? (Бо монітор прив'язаний до об'єкта).