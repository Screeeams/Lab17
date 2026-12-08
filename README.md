# Домашнее задание к работе номер 17

## Условие задачи:

Провести вычислительный эксперимент по сравнению простых алгоритмов сортировки (выбором, пузырьковая, коктейльная, вставками) для различных размеров выборок: 100, 1000, 10000 значений, Вариант 1

## 1.Алгоритм и блок схема:

### Алгоритм:

1.Начало  
2.Инициализация массива размеров выборок sizes[3] = {100, 1000, 10000}   
3.Вывод заголовка таблицы результатов эксперимента   
4.Проход в цикле for от s = 0 до 2: получение текущего размера n = sizes[s] и динамическое выделение памяти под массивы base и work   
5.Проверка выделения памяти: если base == NULL или work == NULL, освобождение памяти и завершение функции   
6.Заполнение исходного массива base случайными целыми числами через full_array(base, n)   
7.Поочередное копирование base в work и замер времени выполнения сортировок sort_bubble, sort_kokteil, sort_select и sort_insert с помощью функции clock()   
8.Вывод строки таблицы с размером выборки n и временем работы каждого алгоритма   
9.Освобождение динамической памяти массивов base и work   
10.Конец  

### Блок-схема:

<img width="1530" height="2720" alt="image" src="https://github.com/user-attachments/assets/d61f1b05-bc70-4771-8758-ce9b1ad8c5e6" />


## 2.Реализация программы

```c
void task_three() {
    int sizes[3] = { 100, 1000, 10000 };

    puts("Вычислительный эксперимент (время в секундах):");
    printf("%10s | %12s | %12s | %12s | %12s\n", "Размер", "Пузырьковая", "Шейкерная", "Выбором", "Вставками");
    printf("-----------+--------------+--------------+--------------+-------------\n");

    for (int s = 0; s < 3; s++) {
        int n = sizes[s];
        int* base = (int*)malloc(n * sizeof(int));
        int* work = (int*)malloc(n * sizeof(int));

        if (base == NULL || work == NULL) {
            free(base);
            free(work);
            return;
        }

        full_array(base, n);

        copy_array(base, work, n);
        clock_t t = clock();
        sort_bubble(work, n);
        double t_bubble = (clock() - t) * 1. / CLOCKS_PER_SEC;

        copy_array(base, work, n);
        t = clock();
        sort_kokteil(work, n);
        double t_kokteil = (clock() - t) * 1. / CLOCKS_PER_SEC;

        copy_array(base, work, n);
        t = clock();
        sort_select(work, n);
        double t_select = (clock() - t) * 1. / CLOCKS_PER_SEC;

        copy_array(base, work, n);
        t = clock();
        sort_insert(work, n);
        double t_insert = (clock() - t) * 1. / CLOCKS_PER_SEC;

        printf("%10d | %12.6lf | %12.6lf | %12.6lf | %12.6lf\n", n, t_bubble, t_kokteil, t_select, t_insert);

        free(base);
        free(work);
    }
    printf("\n");
}
```

## 3.Вывод: Я написал консольную программу на C с реализацией простых алгоритмов сортировки и проведением вычислительного эксперимента по оценке их времени работы на выборках из 100, 1000 и 10000 элементов

## 4.Информация о разработчике:

Серебряков Артем Григорьевич, бТИИ-261
