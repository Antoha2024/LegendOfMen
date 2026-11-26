# 🎮  LegendOfMen

2D-игра на Unity с использованием LeoECS Lite.

## ⚙️  Требования
- Unity **6.4.x** (LTS) или новее
- .NET 6.0+

## 📦  Как собрать проект

1. 📂  Открой папку проекта через Unity Hub:  
   **Unity Hub → Add project from disk → выбери эту папку**
2. ⏳  Дождись завершения импорта ассетов.
3. 🔧  Проверь настройки сборки:  
   \`File → Build Settings\` → выбери платформу **WebGL** → Switch Platform.
4. 🚀  Нажми **Build**, укажи пустую папку для сборки.
5. 🌐  Готовая веб-версия появится в указанной папке — открой \`index.html\`.

## 📁  Структура проекта
- \`Assets/\` — ассеты, скрипты, сцены
- \`ProjectSettings/\` — настройки проекта Unity
- \`Packages/\` — зависимости (LeoECS Community Lite, URP и др.)
- \`.gitignore\` — исключает Library, Temp, Build и прочие временные файлы

## 📄  Лицензия
MIT
