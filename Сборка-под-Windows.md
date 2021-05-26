# Шаги
* Шаг 1 - Установка Tesseract OCR
https://tesseract-ocr.github.io/tessdoc/Downloads.html
## 
* Шаг 2 - Установка необходимых python библиотек (PIL, pytesseract, PyQt5)  
Версии: pytesseract 0.3.7, PyQt5 5.12.2, Pillow 8.2.0
pip install pil (https://pypi.org/project/Pillow/)  
pip install pytesseract (https://pypi.org/project/pytesseract/)  
pip install PyQt5 (https://pypi.org/project/PyQt5/)
## 
* Шаг 3 - Установка pyinstaller для сборки исполняемого файла .exe
pip install pyinstaller
## 
* Шаг 4 - Запустить команду для сборки файла .exe в директории проекта
pyinstaller -F main.py

