

Різниця у тому що при неправильні структурі клас OrderProcessor виконує не лишень обробку замовлення а ще і збереження і надсилання листа. Якщо нам буде потрібно збільшити функціонал тоді код стане гігантський і не читаємий . 
Навіть якщо функціонал описаний у класі потрібен тільки у цьому класі ми все-одно маємо винести додаткові функції у інші класи. 
```java
  
// Неправильное решение  
public class OrderProcessor {  
  
    public void process(Order order){  
        if (order.isValid() && save(order)) {  
            sendConfirmationEmail(order);  
        }  
    }  
  
    private boolean save(Order order) {  
        MySqlConnection connection = new MySqlConnection("database.url");  
        // сохраняем заказ в базу данных  
        return true;  
    }  
  
    private void sendConfirmationEmail(Order order) {  
        String name = order.getCustomerName();  
        String email = order.getCustomerEmail();  
        // Шлем письмо клиенту  
    }  
}
```

```java 
  
public class MySQLOrderRepository {  
    public boolean save(Order order) {  
        MySqlConnection connection = new MySqlConnection("database.url");  
        // сохраняем заказ в базу данных  
        return true;  
    }  
}  
  
public class ConfirmationEmailSender {  
    public void sendConfirmationEmail(Order order) {  
        String name = order.getCustomerName();  
        String email = order.getCustomerEmail();  
        // Шлем письмо клиенту  
    }  
}  
  
public class OrderProcessor {  
    public void process(Order order){  
        MySQLOrderRepository repository = new MySQLOrderRepository();  
        ConfirmationEmailSender mailSender = new ConfirmationEmailSender();  
        if (order.isValid() && repository.save(order)) {  
            mailSender.sendConfirmationEmail(order);  
        }  
    }  
}
```