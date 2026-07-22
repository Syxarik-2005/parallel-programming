# ⚡ Лабораторная работа №1: Низкоуровневая многопоточность WinAPI

<div align="center">

![C++](https://img.shields.io/badge/C%2B%2B-11%2F14-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![WinAPI](https://img.shields.io/badge/Windows-API-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![BSU](https://img.shields.io/badge/ВГУ-ПММ-0055A5?style=for-the-badge)

*Практическое исследование создания, управления и синхронизации системных потоков с использованием си-функций **Windows API** (`_beginthreadex`, `WaitForMultipleObjects`).*

</div>

---

## 📌 Описание проекта
Первая лабораторная работа по дисциплине **"Параллельное программирование"** (ПММ ВГУ). Разработана для демонстрации баз управления потоками на уровне ОС Windows.

Сравниваются результаты работы последовательного (однопоточного) и параллельного (многопоточного) алгоритмов поиска симметричных пар элементов в массиве.

---

## 🎯 Алгоритмическая задача
Поиск количества элементов $i$ в массиве длины $N$, для которых выполняется условие:
$$arr[i-1] == arr[i+1]$$

### Особенности реализации:
- **Последовательная версия (`count_nonparallel`):** Итерируется по массиву в едином потоке.
- **Параллельная версия (`count_parallel`):** Массив разделяется на $K$ равных диапазонов (чанков). Вычисления выполняются в независимых рабочих потоках, создаваемых через `_beginthreadex`.
- Главный поток также берет на себя вычисление последнего диапазона, после чего ожидает завершения дочерних потоков с помощью `WaitForMultipleObjects`.

---

## 🛠️ Стек технологий и API

- **Язык:** `C++` (Visual Studio 2022)
- **Заголовочные файлы:** `<Windows.h>`, `<process.h>`
- **Ключевые функции WinAPI:**
  - `_beginthreadex` / `_endthreadex` — безопасное создание и завершение потоков с инициализацией C Runtime Library (CRT).
  - `WaitForMultipleObjects` — блокирующее ожидание сигнального состояния всех потоков.
  - `GetCurrentThreadId` — получение системного идентификатора потока.
  - `CloseHandle` — освобождение хэндлов завершившихся потоков.

---

## 💻 Пример вывода программы

```text
Generated array:
14 7 14 3 8 3 19 2 19 5 ...

--- Non-parallel ---
Result: 12

--- Parallel ---
Thread ID from WinAPI: 18432 | processes range [0, 27) | and found 3 elements.
Thread ID from WinAPI: 21096 | processes range [27, 54) | and found 3 elements.
Thread ID from WinAPI: 9540  | processes range [54, 81) | and found 4 elements.
Thread ID from WinAPI: 14012 | processes range [81, 110) | and found 2 elements.

Aggregated result: 12
```

---

<div align="center">
  <sub>Разработано в рамках курса "Параллельное программирование" на факультете ПММ ВГУ.</sub>
</div>
