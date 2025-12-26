# Автоматизация генерации тем Kvantum для noctalia

## Описание проблемы

При изменении цветовой схемы noctalia вручную приходится также обновлять тему Kvantum, чтобы обеспечить согласованность цветов во всех приложениях. Это неудобно и трудозатратно.

## Решение

Для автоматизации этого процесса можно создать скрипт, который будет:

1. Извлекать цвета из конфигурационных файлов noctalia
2. Создавать или обновлять тему Kvantum с новыми цветами
3. Применять новую тему в системе

## Архитектура автоматизации

### 1. Скрипт генерации темы

```bash
#!/bin/bash

# Скрипт для автоматической генерации темы Kvantum на основе цветовой схемы noctalia
# Запуск: ./noctalia-kvantum-theme-generator.sh [название_темы]

set -e  # Прерывать выполнение при ошибках

# Параметры
THEME_NAME="${1:-noctalia-dark}"
KVANTUM_CONFIG_DIR="$HOME/.config/Kvantum"
THEME_DIR="$KVANTUM_CONFIG_DIR/$THEME_NAME"
TEMPLATE_THEME="KvAdaptaDark"  # Тема, на основе которой создается новая

# Цвета по умолчанию (на случай, если не удастся извлечь из конфигурации noctalia)
DEFAULT_WINDOW_COLOR="#0B0E14"
DEFAULT_BASE_COLOR="#0B0E14"
DEFAULT_ALT_BASE_COLOR="#1a1d24"
DEFAULT_BUTTON_COLOR="#1a1d24"
DEFAULT_HIGHLIGHT_COLOR="#E6B450"
DEFAULT_INACTIVE_HIGHLIGHT_COLOR="#8e620b"
DEFAULT_TEXT_COLOR="#ffffff"
DEFAULT_WINDOW_TEXT_COLOR="#ffffff"
DEFAULT_BUTTON_TEXT_COLOR="#ffffff"
DEFAULT_DISABLED_TEXT_COLOR="#7a7a7a"
DEFAULT_TOOLTIP_TEXT_COLOR="#ffffff"
DEFAULT_HIGHLIGHT_TEXT_COLOR="#0B0E14"
DEFAULT_LINK_COLOR="#AAD94C"
DEFAULT_LINK_VISITED_COLOR="#E6B450"
DEFAULT_PROGRESS_INDICATOR_TEXT_COLOR="#0B0E14"

echo "Создание темы Kvantum '$THEME_NAME' на основе цветовой схемы noctalia..."

# Функции для извлечения цвета из конфигурационных файлов

# Функция для извлечения цвета из конфигурационного файла qt5ct/qt6ct по индексу
extract_color_by_index() {
    local file="$1"
    local key="$2"
    local index="$3"  # индекс цвета (начиная с 0)
    local default="$4"
    
    if [ -f "$file" ]; then
        # Извлекаем строку с цветами
        local color_line=$(grep "^$key=" "$file" | head -n 1 | cut -d'=' -f2-)
        if [ -n "$color_line" ]; then
            # Разбиваем строку по запятым и получаем цвет по индексу
            local color_array=()
            IFS=',' read -ra color_array <<< "$color_line"
            if [ $index -lt ${#color_array[@]} ]; then
                # Убираем пробелы в начале и конце
                local extracted_color=$(echo "${color_array[$index]}" | xargs)
                if [ -n "$extracted_color" ]; then
                    echo "$extracted_color"
                    return
                fi
            fi
        fi
    fi
    echo "$default"
}

# Функция для извлечения цвета из KDL-файла niri
extract_color_from_kdl() {
    local file="$1"
    local key="$2"
    local default="$3"
    
    if [ -f "$file" ]; then
        # Ищем цвет в формате key "#hex_value"
        local color=$(grep "$key" "$file" | head -n 1 | sed -E 's/.*"([^"]*)".*/\1/')
        if [ -n "$color" ] && [[ "$color" =~ ^# ]]; then
            echo "$color"
            return
        fi
    fi
    echo "$default"
}

# Попытка извлечь цвета из конфигурационных файлов noctalia
NOCTALIA_QT5_COLOR_FILE="$HOME/.config/qt5ct/colors/noctalia.conf"
NOCTALIA_QT6_COLOR_FILE="$HOME/.config/qt6ct/colors/noctalia.conf"
NOCTALIA_NIRI_FILE="$HOME/.config/niri/noctalia.kdl"

# Извлекаем цвета из файлов
# После анализа файла конфигурации noctalia.conf видим, что цвета идут в следующем порядке:
# [0] #ffffff (цвет текста), [1] #0B0E14 (темный фон окна), [2] #ffffff (цвет текста), [3] #cacaca (светлый цвет)
# Для темной темы noctalia:
# - цвет фона окна (window.color) - индекс 1 (#0B0E14)
# - цвет основы (base.color) для текстовых полей - индекс 1 (#0B0E14), в целях согласованности
WINDOW_COLOR=$(extract_color_by_index "$NOCTALIA_QT5_COLOR_FILE" "active_colors" 1 "$DEFAULT_WINDOW_COLOR")
BASE_COLOR=$(extract_color_by_index "$NOCTALIA_QT5_COLOR_FILE" "active_colors" 1 "$DEFAULT_BASE_COLOR")
HIGHLIGHT_COLOR=$(extract_color_from_kdl "$NOCTALIA_NIRI_FILE" 'active-color' "$DEFAULT_HIGHLIGHT_COLOR")

# Установим значения по умолчанию, если цвета не были извлечены
WINDOW_COLOR=${WINDOW_COLOR:-$DEFAULT_WINDOW_COLOR}
BASE_COLOR=${BASE_COLOR:-$DEFAULT_BASE_COLOR}
HIGHLIGHT_COLOR=${HIGHLIGHT_COLOR:-$DEFAULT_HIGHLIGHT_COLOR}

# Выводим информацию о найденных цветах
echo "Цвет фона: $WINDOW_COLOR"
echo "Цвет основы: $BASE_COLOR"
echo "Акцентный цвет: $HIGHLIGHT_COLOR"

# Проверяем наличие системной темы для использования в качестве шаблона
if [ ! -d "/usr/share/Kvantum/$TEMPLATE_THEME" ] && [ ! -d "$HOME/.local/share/Kvantum/$TEMPLATE_THEME" ]; then
    echo "Ошибка: Не найдена тема-шаблон $TEMPLATE_THEME. Убедитесь, что она установлена."
    exit 1
fi

# Создаем директорию для новой темы
mkdir -p "$THEME_DIR"

# Копируем файлы из системной темы (сначала проверим в системных местах)
if [ -d "/usr/share/Kvantum/$TEMPLATE_THEME" ]; then
    cp -r "/usr/share/Kvantum/$TEMPLATE_THEME"/* "$THEME_DIR/"
elif [ -d "$HOME/.local/share/Kvantum/$TEMPLATE_THEME" ]; then
    cp -r "$HOME/.local/share/Kvantum/$TEMPLATE_THEME"/* "$THEME_DIR/"
fi

# Переименовываем файлы темы
mv "$THEME_DIR/${TEMPLATE_THEME}.kvconfig" "$THEME_DIR/${THEME_NAME}.kvconfig" 2>/dev/null || true
mv "$THEME_DIR/${TEMPLATE_THEME}.svg" "$THEME_DIR/${THEME_NAME}.svg" 2>/dev/null || true

# Обновляем содержимое конфигурационного файла с новыми цветами
KVCONFIG_FILE="$THEME_DIR/${THEME_NAME}.kvconfig"

# Создаем резервную копию
cp "$KVCONFIG_FILE" "$KVCONFIG_FILE.bak"

# Заменяем цвета в конфигурационном файле
sed -i "s/window.color=.*/window.color=$WINDOW_COLOR/" "$KVCONFIG_FILE"
sed -i "s/base.color=.*/base.color=$BASE_COLOR/" "$KVCONFIG_FILE"
sed -i "s/alt.base.color=.*/alt.base.color=$DEFAULT_ALT_BASE_COLOR/" "$KVCONFIG_FILE"
sed -i "s/button.color=.*/button.color=$DEFAULT_BUTTON_COLOR/" "$KVCONFIG_FILE"
sed -i "s/highlight.color=.*/highlight.color=$HIGHLIGHT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/inactive.highlight.color=.*/inactive.highlight.color=$DEFAULT_INACTIVE_HIGHLIGHT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/text.color=.*/text.color=$DEFAULT_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/window.text.color=.*/window.text.color=$DEFAULT_WINDOW_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/button.text.color=.*/button.text.color=$DEFAULT_BUTTON_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/disabled.text.color=.*/disabled.text.color=$DEFAULT_DISABLED_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/tooltip.text.color=.*/tooltip.text.color=$DEFAULT_TOOLTIP_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/highlight.text.color=.*/highlight.text.color=$DEFAULT_HIGHLIGHT_TEXT_COLOR/" "$KVCONFIG_FILE"
sed -i "s/link.color=.*/link.color=$DEFAULT_LINK_COLOR/" "$KVCONFIG_FILE"
sed -i "s/link.visited.color=.*/link.visited.color=$DEFAULT_LINK_VISITED_COLOR/" "$KVCONFIG_FILE"
sed -i "s/progress.indicator.text.color=.*/progress.indicator.text.color=$DEFAULT_PROGRESS_INDICATOR_TEXT_COLOR/" "$KVCONFIG_FILE"

# Обновляем основной файл конфигурации Kvantum
KVANTUM_MAIN_CONFIG="$KVANTUM_CONFIG_DIR/kvantum.kvconfig"
if [ -f "$KVANTUM_MAIN_CONFIG" ]; then
    sed -i "s/theme=.*/theme=$THEME_NAME/" "$KVANTUM_MAIN_CONFIG"
else
    mkdir -p "$KVANTUM_CONFIG_DIR"
    echo "[General]" > "$KVANTUM_MAIN_CONFIG"
    echo "theme=$THEME_NAME" >> "$KVANTUM_MAIN_CONFIG"
fi

# Пытаемся активировать тему через kvantummanager, если он установлен
if command -v kvantummanager &> /dev/null; then
    echo "Активируем тему Kvantum '$THEME_NAME'..."
    kvantummanager --set "$THEME_NAME" 2>/dev/null || echo "Не удалось активировать тему через kvantummanager"
else
    echo "kvantummanager не найден в системе. Установите kvantum для автоматической активации темы."
fi

# Проверяем, была ли тема успешно применена
CURRENT_THEME=$(grep "^theme=" "$KVANTUM_MAIN_CONFIG" | cut -d'=' -f2 2>/dev/null)
if [ "$CURRENT_THEME" = "$THEME_NAME" ]; then
    echo "✓ Тема '$THEME_NAME' успешно установлена как активная."
else
    echo "⚠ Тема '$THEME_NAME' создана, но может не быть активной. Текущая активная тема: $CURRENT_THEME"
    echo "  Для активации темы используйте: kvantummanager --set '$THEME_NAME'"
fi

echo "Тема Kvantum '$THEME_NAME' успешно создана и настроена!"
echo "Для применения изменений перезапустите приложения или сеанс рабочей среды."
echo ""
echo "Для автоматического обновления темы при изменении цветовой схемы noctalia"
echo "добавьте вызов этого скрипта в вашу систему обновления тем."
```

## Использование

1. Сохраните скрипт как `noctalia-kvantum-theme-generator.sh`
2. Сделайте его исполняемым: `chmod +x noctalia-kvantum-theme-generator.sh`
3. Запустите: `./noctalia-kvantum-theme-generator.sh [название_темы]`
   - Если название темы не указано, будет использовано имя `noctalia-dark`
   - Скрипт автоматически извлечет цвета из конфигурационных файлов noctalia
   - Сгенерирует тему Kvantum с этими цветами
   - Установит тему как активную (если установлен kvantummanager)

## Активация темы

При запуске скрипта он автоматически пытается активировать сгенерированную тему с помощью kvantummanager. Если kvantummanager не установлен, тема будет создана и прописана в конфигурации Kvantum, но для её активации потребуется сделать это вручную через настройки системы или с помощью команды:
```bash
kvantummanager --set "название_темы"
```

После попытки активации скрипт проверяет, была ли тема успешно установлена как активная, путем чтения файла конфигурации Kvantum. В случае успеха выводится сообщение "✓ Тема 'название_темы' успешно установлена как активная", в противном случае - предупреждение о том, что тема может не быть активной.

## Интеграция с системой обновления

Для автоматического обновления темы при изменении цветовой схемы noctalia:

1. Добавьте вызов скрипта в систему обновления тем noctalia
2. Или создайте файл наблюдения (watcher) с помощью `inotify` для отслеживания изменений в файлах цветов
3. Или создайте cron-задачу для периодической проверки изменений

### Пример файла наблюдения

```bash
#!/bin/bash
# watch-noctalia-colors.sh

CONFIG_FILES=(
    "$HOME/.config/qt5ct/colors/noctalia.conf"
    "$HOME/.config/qt6ct/colors/noctalia.conf"
    "$HOME/.config/niri/noctalia.kdl"
)

while true; do
    for file in "${CONFIG_FILES[@]}"; do
        if [ -f "$file" ]; then
            inotifywait -q -e modify "$file"
            echo "Обнаружено изменение в $file, обновляем тему Kvantum..."
            /path/to/noctalia-kvantum-theme-generator.sh
        fi
    done
    sleep 1
done
```

## Альтернативные подходы

### 1. Система плагинов

Создать систему плагинов, где при изменении цветовой схемы noctalia автоматически вызываются соответствующие обработчики для разных подсистем (Kvantum, GTK, Qt и т.д.).

### 2. D-Bus события

Использовать D-Bus для отправки событий об изменении темы, на которые могут подписаться разные компоненты системы.

### 3. Система hooks

Создать систему хуков в самой системе noctalia, где можно зарегистрировать обработчики, вызываемые при изменении темы.

## Заключение

Такая автоматизация позволит сохранить согласованность цветовой схемы во всех компонентах системы при изменении темы noctalia, обеспечивая единый визуальный стиль без ручного вмешательства.