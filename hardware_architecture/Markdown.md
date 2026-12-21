# Решения заданий

## 1. Логическое выражение при X = 4

**Условие:** Определить значение логического выражения:

![](/img/hardware1.png)

### Решение

**Шаг 1.** Подставим значение X = 4 в каждое условие:

## Задача 1

**Решение:**

- $X > 3 \Rightarrow 4 > 3 \Rightarrow \text{истина};$
- $X < 3 \Rightarrow 4 < 3 \Rightarrow \text{ложь};$
- $X < 1 \Rightarrow 4 < 1 \Rightarrow \text{ложь};$
- $\text{истина} \vee \text{ложь} \vee \text{ложь} = \text{истина}.$

**Ответ: истина.**

## 2. Утверждение о параллельных прямых

**Условие:** Если одна из двух параллельных прямых пересекает данную плоскость, то и другая прямая пересекает эту плоскость.

### Решение

using System;

namespace LogicStatementApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Проверка логического утверждения:");
            Console.WriteLine("Если прямая l перпендикулярна прямым a и b в плоскости pi,");
            Console.WriteLine("и неперпендикулярна прямой c в этой же плоскости, то a || b.");
            Console.WriteLine(new string('-', 60));

            // Ввод значений простых высказываний
            bool A = ReadBool("A: прямая l перпендикулярна прямой a? (true/false): ");
            bool B = ReadBool("B: прямая l перпендикулярна прямой b? (true/false): ");
            bool C = ReadBool("C: прямые a и b лежат в плоскости pi? (true/false): ");
            
            // D: прямая l НЕ перпендикулярна прямой c
            bool isPerpendicularToC = ReadBool("Прямая l перпендикулярна прямой c? (true/false): ");
            bool D = !isPerpendicularToC; 

            bool E = ReadBool("E: прямая c лежит в плоскости pi? (true/false): ");
            bool F = ReadBool("F: прямые a и b параллельны? (true/false): ");

            // Логическая формула: ((A && B) && C) && (D && E) -> F
            // Импликация P -> Q эквивалентна (!P || Q)
            bool premise = ((A && B) && C) && (D && E);
            bool result = !premise || F;

            Console.WriteLine(new string('-', 60));
            Console.WriteLine($"Условие (посылка) истинно: {premise}");
            Console.WriteLine($"Заключение (F) истинно: {F}");
            Console.WriteLine($"Вся импликация истинна: {result}");

            if (premise && !F)
            {
                Console.WriteLine("\n!!! НАЙДЕН КОНТРПРИМЕР: Посылка истинна, а заключение ложно !!!");
            }
            else
            {
                Console.WriteLine("\nУтверждение не опровергнуто введёнными значениями.");
            }
        }

        // Вспомогательный метод для безопасного ввода булевых значений
        static bool ReadBool(string message)
        {
            while (true)
            {
                Console.Write(message);
                string input = Console.ReadLine()?.Trim().ToLower();

                if (input == "true" || input == "1" || input == "да" || input == "д")
                    return true;
                
                if (input == "false" || input == "0" || input == "нет" || input == "н")
                    return false;

                Console.WriteLine("Введите 'true' или 'false'. Попробуйте снова.");
            }
        }
    }
}

**Ответ: утверждение неверно.**
3. Логическое выражение. Таблица истинности
Условие:

![](/img/hardware2.png)

Решение
Составим таблицу истинности для всех возможных значений переменных X, Y и Z.

| X | Y | Z | ¬X ∨ Y | X ∧ Z | ¬Z ∨ ¬X ∨ Y | Результат |
|:-:|:-:|:-:|:------:|:-----:|:-----------:|:---------:|
| 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Обозначения:
- 1 — истина.
- 0 — ложь.
- ¬ — НЕ (отрицание).
- ∧ — И (конъюнкция).
- ∨ — ИЛИ (дизъюнкция).
- → — импликация.
Ответ: итоговый столбец таблицы истинности:

|0,|0,|0|0,|1,|1,|0,|1|

