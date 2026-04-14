Comparable<Назва класу> Цей інтерфейс (який наслідується до класу у якому ми хочемо змінити фільтрування) потрібний для того щоб перевизначити метод compareTo для того щоб змінити фільтрування. 
На виході з compareTo ми маємо отримати число яке є різницею чисел які ми порівнюємо 

@Override  
public int compareTo(Car o) {  
    return o.getFuel() - this.fuel;// по спаданню  
    //return  this.fuel -o.getFuel(); // по зростанню
    }
Використання у методах.
Collections.sort( listCar) 
    
Comparator<Назва класу> найчастіше ініціалізується у окремому класі який буде використовуватися тільки для формування фільтру для певного класу і назва методу трохи 
відрізняється як і структура.

@Override  
public int compare(Car o1,Car o2){  
    return o1.getMaxSpeed()- o2.getMaxSpeed();  
}

Використання у Collections
	Collections.sort( listCar, speedComparator ) 
де listCar це наш list з об'єктами
speedComparator це наш клас з наслідуваним Comparator і перевизначеним compare();

І якщо ви ініціалізуємо Comparable у основному класі і Comparator у іншому але для першого то при Collections.sort( listCar, speedComparator )  виконається фільтрація тільки за Comparator.

