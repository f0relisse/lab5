# Лабораторна робота №5 (1)
Лабораторна робота виконана за допомогою Jetpack Compose.

## Структура проєкту
Весь код програми знаходиться в одному файлі `MainActivity.kt`. Та написаний на Jetpack Compose.

## Детальний опис коду для пояснення

### Початок файлу: імпорт бібліотек

```kotlin
package com.example.lab5_krichun

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlin.random.Random
```

### Основний клас програми: MainActivity
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    GridScreen()
                }
            }
        }
    }
}
```

**Ключові елементи MainActivity:**
- **ComponentActivity:** Базовий клас активності для Jetpack Compose
- **onCreate():** Метод життєвого циклу активності, що викликається при створенні
- **setContent {}:** Визначає вміст користувацького інтерфейсу
- **MaterialTheme {}:** Застосовує стилі Material Design до всіх компонентів
- **Surface {}:** Створює базову поверхню з фоновим кольором
- **GridScreen():** Головний компонент, що відображає сітку елементів

### Клас даних для елемента сітки: GridItem
```kotlin
data class GridItem(
    val value: Int,
    val backgroundColor: Color
)
```

**Структура класу GridItem:**
- **value:** Ціле число, що буде відображатися в елементі сітки
- **backgroundColor:** Колір для фону елемента сітки

### Функція для відображення екрану з сіткою: GridScreen
```kotlin
@Composable
fun GridScreen() {
    val gridSize = 40

    val gridItems = remember {
        List(gridSize) {
            GridItem(
                value = Random.nextInt(1, 100),
                backgroundColor = Color(
                    red = Random.nextFloat(),
                    green = Random.nextFloat(),
                    blue = Random.nextFloat(),
                    alpha = 1f
                )
            )
        }
    }

    var showDialog by remember { mutableStateOf(false) }
    var selectedValue by remember { mutableIntStateOf(0) }

    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 96.dp),
        modifier = Modifier.fillMaxSize()
    ) {
        items(gridItems) { item ->
            GridItemCell(
                item = item,
                onItemClick = {
                    selectedValue = item.value
                    showDialog = true
                }
            )
        }
    }

    if (showDialog) {
        AlertDialog(
            onDismissRequest = { showDialog = false },
            title = { Text("Значення елемента") },
            text = { Text("Обране значення: $selectedValue") },
            confirmButton = {
                TextButton(onClick = { showDialog = false }) {
                    Text("OK")
                }
            }
        )
    }
}
```

**Ключові компоненти GridScreen:**
- **@Composable:** Анотація, що вказує на функцію компоновки інтерфейсу
- **Створення даних:**
  - `gridSize = 40`: Визначає кількість елементів у сітці
  - `gridItems`: Список об'єктів GridItem з випадковими значеннями та кольорами
  - `remember {}`: Запам'ятовує дані між перекомпозиціями для оптимізації

- **Змінні стану:**
  - `showDialog`: Керує видимістю діалогового вікна
  - `selectedValue`: Зберігає значення обраного елемента

- **Відображення сітки:**
  - `LazyVerticalGrid`: Ефективно відображає великі списки у вигляді сітки
    - Завантажує та відображає тільки видимі елементи (на екрані)
    - Автоматично обробляє прокрутку для великої кількості елементів
    - Працює за принципом RecyclerView, повторно використовуючи елементи
  - `GridCells.Adaptive(minSize = 96.dp)`: 
    - Автоматично обчислює кількість стовпців залежно від ширини екрану
    - Гарантує, що кожен елемент матиме ширину не менше 96.dp
    - Адаптується при зміні орієнтації пристрою або розміру вікна
  - `Modifier.fillMaxSize()`: Сітка займає весь доступний простір екрану
  - `items(gridItems)`: Визначає, як кожен елемент із колекції буде відображений
    - Автоматично створює та розміщує всі елементи в сітці
    - Кожен елемент відображається через компонент GridItemCell

- **Обробка подій:**
  - При кліку на елемент: зберігає значення та показує діалог

- **Діалогове вікно:**
  - `AlertDialog`: З'являється при виборі елемента
  - Компоненти діалогу: заголовок, текст і кнопка підтвердження

### Функція для відображення однієї комірки сітки: GridItemCell
```kotlin
@Composable
fun GridItemCell(item: GridItem, onItemClick: () -> Unit) {
    Box(
        modifier = Modifier
            .size(96.dp)
            .padding(4.dp)
            .clip(CircleShape)
            .background(item.backgroundColor)
            .clickable(onClick = onItemClick),
        contentAlignment = Alignment.Center
    ) {
        Text(
            text = item.value.toString(),
            color = Color.White,
            fontSize = 24.sp,
            fontWeight = FontWeight.Bold
        )
    }
}
```

**Структура GridItemCell:**
- **Параметри функції:**
  - `item`: Об'єкт GridItem з даними для відображення
  - `onItemClick`: Функція зворотного виклику при натисканні

- **Контейнер Box:**
  - Простий контейнер для розміщення контенту

- **Модифікатори:**
  - `.size(96.dp)`: Фіксований розмір комірки
  - `.padding(4.dp)`: Відступи навколо елемента
  - `.clip(CircleShape)`: Обрізає контейнер у формі кола
  - `.background(item.backgroundColor)`: Встановлює колір фону
  - `.clickable(onClick = onItemClick)`: Додає обробник кліків

- **Зміст комірки:**
  - `Text`: Відображає числове значення
  - `contentAlignment = Alignment.Center`: Центрує текст у контейнері
  - Стиль тексту: білий колір, розмір 24sp, жирний шрифт
